---
title: "11 · 泛型与通用 Action"
order: 11
difficulty: 中级
prerequisites: ["09", "10"]
estimated_minutes: 40
exam_passed: false
exam_score: null
exam_date: null
tags: [go, generics, actions, 泛型]
---

# 11 · 泛型与通用 Action

> 上一篇：[10 · 包初始化与注册模式](10-包初始化与注册模式.md) ｜ 下一篇：[12 · 分层架构与一次请求](12-分层架构与一次请求.md)

## 这一节要解决什么

`app/demo` 只有三个目录，却能提供完整的增删改查。秘密在 `common/actions` 的泛型 Action。这一节讲清泛型语法，以及这份代码为什么"配错了就编译不过"。

## 为什么需要泛型

五个接口做的事完全一样：绑定参数 → 查/写数据库 → 返回统一格式。差别只在**模型类型**和**请求类型**。

没有泛型时，只能用 `interface{}` + 反射 + `Generate()` 复制实例——类型错误要到运行时才炸。仓库注释里写得很清楚：

> the older actions take instances at registration and serve every request from them, so each model and DTO has to implement a Generate that returns a copy ... a list route takes a func() interface{} whose element type nothing checks.

泛型把这件事提前到编译期。

## 语法：类型参数

```go
func Index[T, S any, PT record[T], PS searchReq[S]]() gin.HandlerFunc
```

拆开看：

- `[T, S any, ...]`：类型参数列表，`T`、`S` 是类型的占位符。
- `any` 是 `interface{}` 的别名，表示"任意类型"。
- `PT record[T]`：`PT` 受约束 `record[T]`，不是任意类型。
- 调用时显式实例化：`actions.Index[models.DemoProduct, dto.DemoProductSearch]()`。

## 约束：带类型集和方法的接口

```go
type record[T any] interface {
	*T
	schema.Tabler
	SetCreateBy(int)
	SetUpdateBy(int)
	GetId() any
}
```

这个接口同时表达两件事：

1. **类型集**：`*T` 表示"只接受 `*T` 这个类型"。所以 `PT` 只能是 `*models.DemoProduct`。
2. **方法集**：必须能调用 `TableName()`、`SetCreateBy()`、`SetUpdateBy()`、`GetId()`。

于是函数体里可以这样写：

```go
PT(object).SetCreateBy(user.GetUserId(c))
```

`PT(object)` 是类型转换：把 `*T` 转成约束要求的指针类型，编译器知道它一定成立。

**为什么要写成 `PT record[T]` 而不是直接约束 `T`？** 因为 `SetCreateBy` 等方法定义在指针接收者上。值类型 `T` 的方法集不含指针接收者方法，`*T` 才含。这也解释了第 08 节的方法集规则。

## 五个 Action 一览

| Action | 类型参数 | 作用 |
|---|---|---|
| `Index[T, S]` | 模型 + 列表请求 | 分页查询，带数据权限 |
| `View[T, I]` | 模型 + 主键请求 | 查详情 |
| `ViewAs[T, I, R]` | 模型 + 主键请求 + 响应类型 | 详情返回不同结构 |
| `Create[T, C]` | 模型 + 控制请求 | 新增，注入创建人 |
| `Update[T, C]` | 模型 + 控制请求 | 更新，带权限判断 |
| `Delete[T, I]` | 模型 + 主键请求 | 删除，带权限判断 |

路由处一行一个：

```go
r.GET("", actions.PermissionAction(), actions.Index[models.DemoProduct, dto.DemoProductSearch]())
r.GET("/:id", actions.PermissionAction(), actions.View[models.DemoProduct, dto.DemoProductById]())
r.POST("", actions.Create[models.DemoProduct, dto.DemoProductControl]())
```

## 逐行读 `Index`

```go
func Index[T, S any, PT record[T], PS searchReq[S]]() gin.HandlerFunc {
	return func(c *gin.Context) {
		log := api.GetRequestLogger(c)
		db, ok := genericOrm(c)          // ① 取数据库连接
		if !ok {
			return                        // 取不到时已经写了 500
		}

		var req S
		if err := PS(&req).Bind(c); err != nil {   // ② 绑定请求
			response.Error(c, http.StatusUnprocessableEntity, err, "参数验证失败")
			return
		}

		var object T
		list := make([]T, 0)             // ③ 目标切片
		var count int64
		p := GetPermissionFromContext(c) // ④ 数据权限

		err := db.WithContext(c.Request.Context()).Model(&object).
			Scopes(
				dto.MakeCondition(PS(&req).GetNeedSearch()),          // ⑤ 拼 WHERE
				dto.Paginate(PS(&req).GetPageSize(), PS(&req).GetPageIndex()), // ⑥ 分页
				Permission(PT(&object).TableName(), p),               // ⑦ 权限过滤
			).
			Find(&list).Limit(-1).Offset(-1).
			Count(&count).Error
		// ...
		response.PageOK(c, &list, int(count), PS(&req).GetPageIndex(), PS(&req).GetPageSize(), "查询成功")
	}
}
```

几个值得注意的细节：

- `db.WithContext(c.Request.Context())`：把请求上下文传给数据库，请求取消时查询也能取消。
- `Find(&list).Limit(-1).Offset(-1)`：清掉 `Paginate` 加上的 limit/offset，让 `Count` 统计总数。这是 GORM 的惯用技巧。
- `errors.Is(err, gorm.ErrRecordNotFound)`：空列表不算错误，正常返回。

## 编译期保证

约束就是类型检查。把模型和 DTO 配错：

```go
r.GET("", actions.Index[models.DemoProduct, dto.SysPostPageReq]())
```

如果 `SysPostPageReq` 不满足 `searchReq`，或者模型没有 `TableName`，**编译直接失败**，不用等到运行。这就是泛型在这里最大的价值。

## 通用 Action 的三条改进

代码注释列了三点，值得记住（它们解释了为什么不要再用旧的 `IndexAction`）：

1. 取不到数据库连接时返回 500，旧版记日志后什么都不写，客户端收到的是空 200。
2. 主键按"值"匹配；旧版把 `GetId()` 直接传给 `Where`，字符串会被 GORM 当成 SQL 条件。
3. 没有 `GenerateM`，也就没有它丢错误的问题。

## 什么时候不用通用 Action

只有单表 CRUD 才能直接套。遇到这些情况要自己写 Api 和 Service：

- 跨表事务（下单扣库存）
- 调用外部服务
- 复杂业务校验
- 返回结构需要组装多个模型

写法见 `app/admin/apis/sys_post.go` + `app/admin/service/sys_post.go`，第 12 节讲。

## 小结

- 泛型 = 编译期多态，用类型参数替代 `interface{}` + 反射。
- 约束接口同时限定类型集和方法集；`*T` 用于获得指针方法。
- 五个 Action 覆盖标准 CRUD，路由处显式实例化。
- 类型配错编译不过，是这套设计的核心收益。
- 超出单表 CRUD 时，退回手写 Api + Service。

## 必考题

1. `record[T any]` 里为什么要写 `*T`？删掉会破坏什么？
2. `actions.Index[models.DemoProduct, dto.DemoProductSearch]()` 中两个类型参数分别对应哪些约束？
3. 为什么 `Find(&list).Limit(-1).Offset(-1)` 之后还要 `Count(&count)`？
4. 从 `IndexAction` 换成 `Index`，解决了哪三个具体问题？
5. 什么情况下不应该用通用 Action？举两个本仓库里的实际场景。

<details>
<summary>参考答案（请先作答，再展开）</summary>

1. `*T` 把允许的类型限定为指针，才能获得定义在指针接收者上的方法（`SetCreateBy` 等）。删掉后约束无法表达"指针类型"，`PT(object)` 转换和方法调用都不成立。
2. 第一个 `T` 对应 `models.DemoProduct`，需满足 `record[T]`（`TableName`、`SetCreateBy`、`SetUpdateBy`、`GetId`）；第二个 `S` 对应 `dto.DemoProductSearch`，需满足 `searchReq[S]`（`Bind`、`GetPageIndex`、`GetPageSize`、`GetNeedSearch`）。
3. `Paginate` scope 会给查询加上 limit/offset，如果不清掉，`Count` 只会统计当前页；`Limit(-1).Offset(-1)` 取消分页，让总数统计整张表。
4. ①数据库连接取不到时返回 500 而非空 200；②主键按值匹配，避免字符串被当作 SQL 条件；③不再有 `GenerateM`，也就不会丢它的错误。
5. 跨表事务（如 `example/app-order` 的下单）、需要外部调用或复杂校验的场景；此时应手写 Api 与 Service。

</details>
