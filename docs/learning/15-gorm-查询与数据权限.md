---
title: "15 · GORM 查询与数据权限"
order: 15
difficulty: 中级
prerequisites: ["13", "14"]
estimated_minutes: 40
exam_passed: false
exam_score: null
exam_date: null
tags: [go, gorm, 数据权限, sql]
---

# 15 · GORM 查询与数据权限

> 上一篇：[14 · 路由、中间件与权限链](14-路由-中间件与权限.md) ｜ 下一篇：[16 · 配置、命令行与服务启动](16-配置-命令行与服务启动.md)

## 这一节要解决什么

Service 层怎么写查询？为什么每个列表都要带 `actions.Permission`？漏了会怎样？这一节把 GORM 的常用写法和数据权限的机制一次讲透。

## 基础 CRUD

```go
// 查一条
err := e.Orm.First(&data, id).Error
if errors.Is(err, gorm.ErrRecordNotFound) { /* 404 */ }

// 查多条
err := e.Orm.Where("status = ?", 1).Find(&list).Error

// 新增
err := e.Orm.Create(&data).Error

// 更新
err := e.Orm.Model(&data).Where("id = ?", id).Updates(&patch).Error
```

要点：

- **`First` 查不到返回 `gorm.ErrRecordNotFound`**，要用 `errors.Is` 判断，不要比较字符串。
- **`Find` 查不到是空切片 + nil 错误**，不是错误。
- **`Updates` 传 struct 会忽略零值**（0、""、false）；要更新成零值必须用 `map` 或 `Select`。
- 软删除：模型含 `DeletedAt` 时，`Delete` 只写 `deleted_at`；查询自动加 `deleted_at IS NULL`。想看已删除数据用 `Unscoped()`。

## 判断"真的改了"

```go
res := e.Orm.Model(&data).Where("id = ?", id).Updates(&patch)
if res.Error != nil {
	return res.Error
}
if res.RowsAffected == 0 {
	return errors.New("记录不存在")
}
```

`RowsAffected == 0` 说明没有行被改到——可能是 ID 不存在，也可能是值没变化（MySQL 默认不更新未变更的行）。删除同理。

## Scopes：可组合的查询片段

go-admin 的查询风格是 `Scopes` 串联：

```go
err := e.Orm.Model(&data).Scopes(
	cDto.MakeCondition(c.GetNeedSearch()),      // WHERE
	cDto.Paginate(c.GetPageSize(), c.GetPageIndex()), // LIMIT/OFFSET
	actions.Permission(data.TableName(), p),    // 数据权限
).Find(list).Limit(-1).Offset(-1).Count(count).Error
```

`Scopes` 接收 `func(*gorm.DB) *gorm.DB`，每个 scope 只关心自己的条件，组合起来才完整。好处是：

- 复用：分页、条件、权限各写一次。
- 顺序可控：后写的会覆盖前面的同名条件。
- 可测试：每个 scope 可以单独测。

## 数据权限：五档可见范围

`docs/architecture.md` 定义了五档：

| 值 | 含义 |
|---|---|
| 1 | 全部数据 |
| 2 | 本角色部门数据 |
| 3 | 本部门数据 |
| 4 | 本部门及子部门数据 |
| 5 | 仅本人数据 |

过滤依据是行上的 `create_by`。总开关是 `settings.yml` 的：

```yaml
application:
  enabledp: false   # 数据权限功能开关
```

关闭时 `actions.Permission` 直接返回原查询，不加条件。

## 权限是怎么跑到 SQL 里的

分三步：

```
① 中间件 PermissionAction()   查库得到当前用户的 DataPermission，放进 gin.Context
② 查询时 actions.Permission(tableName, p)  根据 p 生成 WHERE 条件
③ GORM 执行，SQL 里多出 create_by / dept_id 条件
```

代码里：

```go
p := GetPermissionFromContext(c)     // ② 取
actions.Permission(data.TableName(), p)  // ③ 用
```

### 最容易犯的错：漏写 Permission

**漏了它不会报错，不会打日志，行为悄悄变得不对**——接口能返回数据，只是返回了越权数据。这是 `AGENTS.md` 特别标注的问题，`checksilent` 里也有一条 `datascope-route-unguarded` 在守。

所以记住：**列表和详情，必须带 `actions.Permission`**。新增/修改/删除也应该先校验目标行是否可见，写法见 `actions.Update`/`Delete` 的实现。

### fail-closed 行为

`PermissionAction()` 从上下文取不到权限时，会走 **fail-closed** 分支：给查询塞进 `1 = 0`，即"什么都查不到"。

这是有意的：拿不到权限信息时，宁可查不到，也不能全放行。但这意味着——

> 如果路由组上没挂 `PermissionAction()`，接口会对确实存在的行返回"查不到"，而且**只在 `enabledp: true` 的部署上出现**。

`checksilent` 的 `datascope-route-unguarded` 检查就是抓这个：handler 读了调用方的数据权限，而注册它的路由组没装提供权限的中间件。

## 连接池：不要忽略

`settings.yml` 的注释写得很实在：

```yaml
maxIdleConns: 20     # 默认只有 2
maxOpenConns: 100    # 单实例上限，多实例要乘以实例数
connMaxLifeTime: 3600
```

不配置时 Go 默认 `MaxIdleConns = 2`，高并发下几乎每个请求都要新建 TCP 连接、用完立即关闭，本机端口很快耗尽，表现为 `can't assign requested address`，**不是变慢，是不可用**。

另外 `connMaxLifeTime` 应小于数据库的 `wait_timeout`（MySQL 默认 28800），否则会复用到已被服务端关闭的连接。

## 原生 SQL 什么时候用

复杂统计、联表聚合时，GORM 的链式写法会难以维护，此时用 `Raw`：

```go
e.Orm.Raw("SELECT dept_id, COUNT(*) FROM sys_user GROUP BY dept_id").Scan(&rows)
```

**注意**：`Raw` 里的 `?` 占位符照样要有，不要用字符串拼接传用户输入，否则就是 SQL 注入。

## 事务（预告）

跨表操作必须在一个事务里：

```go
err := e.Orm.Transaction(func(tx *gorm.DB) error {
	// 用 tx 而不是 e.Orm 继续操作
	return nil
})
```

返回非 nil 会自动回滚。第 21 节详细讲，这里先记住"事务内一律用 `tx`"。

## 小结

- `First` 用 `errors.Is` 判 `ErrRecordNotFound`；`Find` 空结果不是错误。
- `Updates` 传 struct 忽略零值；用 `RowsAffected` 判断是否真的改到。
- `Scopes` 组合 WHERE/分页/权限，是仓库的统一风格。
- 数据权限五档，靠 `create_by` 过滤，开关 `application.enabledp`。
- 列表/详情必须带 `actions.Permission`；漏了静默失效，fail-closed 时查不到数据。
- 连接池参数不配会成为可用性事故。

## 必考题

1. `First` 和 `Find` 在"没有数据"时分别返回什么？
2. 用 `Updates` 想把 `status` 从 1 改成 0，为什么可能失败？怎么改？
3. 数据权限的五档分别是哪五种？过滤依据是哪个字段？
4. 为什么漏写 `actions.Permission` 比报错更危险？
5. `enabledp: true` 时，某接口对存在的记录返回"查不到"，最可能的原因是什么？
6. 不配置连接池会发生什么？为什么？

<details>
<summary>参考答案（请先作答，再展开）</summary>

1. `First` 返回 `gorm.ErrRecordNotFound`；`Find` 返回空切片和 nil 错误。
2. struct 更新会忽略零值字段，`0` 被视为"未设置"。改为 `map[string]interface{}{"status": 0}` 或用 `Select("status")` 指定字段。
3. 1 全部；2 本角色部门；3 本部门；4 本部门及子部门；5 仅本人。依据行上的 `create_by`。
4. 它不报错、不打日志，接口照常返回 200，但把越权数据交给了调用方——问题只在审计或事故时才暴露，排查成本极高。
5. 路由组上没挂 `actions.PermissionAction()`，handler 取不到权限，走 fail-closed 塞了 `1 = 0`。
6. `MaxIdleConns` 默认只有 2，高并发下每个请求都新建 TCP 连接并立即关闭，本机端口耗尽，报 `can't assign requested address`，请求大面积失败。

</details>
