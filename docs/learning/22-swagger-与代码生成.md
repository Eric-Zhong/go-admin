---
title: "22 · Swagger 与代码生成"
order: 22
difficulty: 中级
prerequisites: ["20"]
estimated_minutes: 30
exam_passed: false
exam_score: null
exam_date: null
tags: [go, swagger, 代码生成, 工具]
---

# 22 · Swagger 与代码生成

> 上一篇：[21 · 跨表业务与事务](21-跨表业务与事务.md) ｜ 下一篇：[23 · 契约包与集成开发](23-契约包与集成开发.md)

## 这一节要解决什么

接口文档怎么写？重复的 CRUD 代码能不能自动生成？这一节讲仓库里的两个生产力工具：swag 注释生成文档、`app -n` 生成模块骨架。

## Swagger：注释即文档

`main.go` 顶部有一行生成指令：

```go
//go:generate swag init --parseDependency --parseDepth=6 --instanceName admin -o ./docs/admin
```

执行：

```bash
go generate ./...
```

它会扫描代码里的注解，输出到 `docs/admin/`：`admin_docs.go`、`admin_swagger.json`、`admin_swagger.yaml`。

## 注解写在 Api 方法上

```go
// @Summary 岗位列表
// @Description 获取岗位分页列表
// @Tags 岗位
// @Param pageIndex query int false "页码"
// @Param pageSize query int false "每页数量"
// @Success 200 {object} response.Response
// @Failure 500 {object} response.Response
// @Router /api/v1/post [get]
// @Security Bearer
func (e SysPost) GetPage(c *gin.Context) {
```

常见注解：

| 注解 | 含义 |
|---|---|
| `@Summary` | 一句话说明 |
| `@Tags` | 分组，文档里按这个归类 |
| `@Param` | 参数：`名字 位置 类型 必填 "说明"` |
| `@Success` / `@Failure` | 响应：状态码 + 结构 |
| `@Router` | 路径 + 方法，**必填**，否则不出现在文档里 |
| `@Security Bearer` | 需要 token |

`@Router` 写错（比如漏了 `/api/v1` 前缀）时，文档里路径和实际接口对不上，调试时非常迷惑。

## 通用 Action 的文档问题

`actions.Index[T, S]()` 是泛型函数，swag **解析不出它的具体类型**。所以：

- 用通用 Action 的路由，Swagger 上往往看不到详细参数。
- 需要完整文档时，要么手写一层薄 Api 方法只做转发，要么在 `docs/` 里手工补充。

这是用通用 Action 换来的代价，属于已知取舍。

## 代码生成：模块骨架

```bash
go run main.go app -n blog
```

它会生成一个完整应用骨架，包含：

```
blog/                    或 app/blog/
├── apis/                脚手架 Api
├── models/
├── router/
├── service/
└── ...
cmd/api/blog.go          自动完成注册
```

这解决的是第 20 节"最容易漏的那一步"——注册文件自动生成。

### 生成器读什么

`config/settings.yml`：

```yaml
gen:
  dbname: dbname                              # 读表结构的库
  frontpath: ../go-admin-ui/src               # 前端代码目录
```

`app/other/apis/tools` 里有完整的生成逻辑：读 `information_schema` 拿到表与列，再套模板。相关测试在 `app/other/apis/tools/*_test.go`。

## 生成器与数据库方言

生成器要跨 MySQL / PostgreSQL / SQL Server 工作，所以代码里有方言判断。测试文件命名能看出来：

```
1786700011000_gen_menu_apis_dialects_test.go
db_tables_test.go
driver_guard_test.go
```

`driver_guard_test.go` 守的是"不支持的类型必须报错而不是静默生成错代码"。这类测试在生成器里特别重要——生成出来的代码错了，错误会扩散到每一个使用它的模块。

## 前端代码

`frontpath` 指向 `go-admin-ui/src`。生成器会为目标表产出：

- 列表页（表格 + 搜索 + 分页）
- 编辑弹窗
- API 调用文件
- 路由与菜单项

生成后仍要人工检查：

| 检查项 | 原因 |
|---|---|
| 字段类型映射 | 数据库 `decimal` 对应前端用什么 |
| 权限标识 | 是否与 `sys_menu` 的 `v-permisaction` 一致 |
| 表单校验 | 生成器不知道业务必填项 |
| 关联字段 | 外键通常要换成下拉选择 |

## 什么时候不用生成器

- 表结构还在频繁变动。
- 需要复杂交互（拖拽排序、富文本、图表）。
- 已有相近模块，改一改更快。

生成器解决的是"从 0 到 1 的重复劳动"，不是"所有页面的最终形态"。

## 小结

- `go generate ./...` 用 swag 注解生成接口文档。
- `@Router` 必须与真实路径一致。
- 泛型 Action 的文档能力有限，是已知取舍。
- `go run main.go app -n <名称>` 生成模块骨架并自动注册。
- 生成器跨方言，`driver_guard` 保证不支持的类型直接报错。
- 前端生成后仍需人工校对类型、权限与校验。

## 必考题

1. `go generate ./...` 做了什么？输出到哪里？
2. 为什么 `@Router` 写错会造成困扰？
3. 用 `actions.Index` 的路由为什么在 Swagger 里参数不详细？
4. `go run main.go app -n blog` 相比手写，省掉了哪一步最容易遗漏的工作？
5. 生成器为什么不支持某些数据库类型时要直接报错，而不是"尽力生成"？

<details>
<summary>参考答案（请先作答，再展开）</summary>

1. 执行 `main.go` 里的 `//go:generate swag init --parseDependency --parseDepth=6 --instanceName admin -o ./docs/admin`，扫描注解生成 `admin_docs.go`、`admin_swagger.json`、`admin_swagger.yaml` 到 `docs/admin/`。
2. 文档路径与实际接口不一致：按文档调用会 404，排查时会误以为路由没注册。
3. `actions.Index[T, S]()` 是泛型函数，swag 无法从调用处推断出具体类型，解析不到参数与响应结构。
4. 省掉新建包后在 `cmd/api/` 里 import 并追加 `AppRouters` 的注册步骤——漏了它路由 404 且没有任何报错。
5. 生成错代码的错误会扩散到每个使用该模块的人，且很难察觉；显式报错让人立刻知道这个类型不支持处理。

</details>
