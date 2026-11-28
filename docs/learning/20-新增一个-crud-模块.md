---
title: "20 · 新增一个 CRUD 模块"
order: 20
difficulty: 中级
prerequisites: ["13", "17"]
estimated_minutes: 40
exam_passed: false
exam_score: null
exam_date: null
tags: [go, crud, 实战, 路由]
---

# 20 · 新增一个 CRUD 模块

> 上一篇：[19 · 并发与生命周期](19-并发与生命周期.md) ｜ 下一篇：[21 · 跨表业务与事务](21-跨表业务与事务.md)

## 这一节要解决什么

前面都是读代码，这一节开始写。目标：加一个 `blog_article` 表的完整 CRUD，能在 UI 里看到菜单、能调通接口。全程只写三个文件 + 一个迁移，**不写 Api 和 Service**。

## 目标清单

```
app/blog/
├── models/article.go
├── service/dto/article.go
└── router/article.go

cmd/migrate/migration/version/XXXXXXXXXXXXX_blog_article.go   # 建表 + 菜单授权
cmd/api/blog.go                                              # 注册路由（若 app/blog 是新目录）
```

## 第一步：建迁移

```bash
go run main.go migrate -c config/settings.yml -g
```

生成的骨架放 `version/`，文件名前 13 位是毫秒时间戳。修改函数体：

```go
func init() {
	_, fileName, _, _ := runtime.Caller(0)
	migration.Migrate.SetVersion(migration.GetFilename(fileName), _1786800000000BlogArticle)
}

func _1786800000000BlogArticle(db *gorm.DB, version string) error {
	return db.Transaction(func(tx *gorm.DB) error {
		if err := tx.Migrator().AutoMigrate(new(models.Article)); err != nil {
			return err
		}
		return tx.Create(&common.Migration{Version: version}).Error
	})
}
```

注意 `models.Article` 是**第 2 步要创建的类型**，所以顺序上先写 model 更顺。

## 第二步：Model

`app/blog/models/article.go`：

```go
package models

import (
	"go-admin/common/models"
)

type Article struct {
	models.Model

	Title   string `json:"title" gorm:"size:128;comment:标题"`
	Slug    string `json:"slug" gorm:"size:128;index;comment:短链"`
	Content string `json:"content" gorm:"type:text;comment:正文"`
	Status  int    `json:"status" gorm:"comment:状态"`
	models.ControlBy
	models.ModelTime
}

func (Article) TableName() string { return "blog_article" }

func (e *Article) GetId() interface{} { return e.Id }
```

四个检查点：

- `TableName()` 显式返回表名。
- `GetId()` 返回主键。
- 内嵌 `models.ControlBy`（提供 `SetCreateBy`/`SetUpdateBy`）。
- 内嵌 `models.ModelTime`（软删 + 时间戳）。

少了任何一个，第 3 步的泛型约束会导致**编译失败**——这正是泛型设计的好处。

## 第三步：DTO

`app/blog/service/dto/article.go`：

```go
package dto

import (
	"go-admin/app/blog/models"
	"go-admin/common/dto"
	common "go-admin/common/models"
)

// 列表查询
type ArticleSearch struct {
	dto.Pagination `search:"-"`
	Title  string `form:"title" search:"type:icontains;column:title;table:blog_article"`
	Slug   string `form:"slug" search:"type:exact;column:slug;table:blog_article"`
	Status int    `form:"status" search:"type:exact;column:status;table:blog_article"`
}

func (m *ArticleSearch) GetNeedSearch() interface{} { return *m }

// 新增/修改
type ArticleControl struct {
	models.Model
	Title   string `json:"title" validate:"required" label:"标题"`
	Slug    string `json:"slug" validate:"required" label:"短链"`
	Content string `json:"content"`
	Status  int    `json:"status"`
}

func (s *ArticleControl) ToModel() (*models.Article, error) {
	return &models.Article{
		Model:   common.Model{Id: s.Id},
		Title:   s.Title,
		Slug:    s.Slug,
		Content: s.Content,
		Status:  s.Status,
	}, nil
}

// 详情/删除
type ArticleById struct {
	dto.ObjectById
}
```

检查点：

- 搜索字段的 `column` 是**数据库列名**，不是 Go 字段名。
- `table` 必填，否则联表时列名有歧义。
- `ToModel` 里显式带 `Id`，否则更新会 `WHERE id = 0`（第 18 节的测试就是防这个）。
- `validate:"required"` 让缺失字段返回 422。

## 第四步：Router

`app/blog/router/article.go`：

```go
package router

import (
	"github.com/gin-gonic/gin"
	jwt "github.com/go-admin-team/go-admin-core/v2/jwtauth"
	"go-admin/app/blog/models"
	"go-admin/app/blog/service/dto"
	"go-admin/common/actions"
	"go-admin/common/middleware"
)

func init() {
	routerCheckRole = append(routerCheckRole, registerArticleRouter)
}

func registerArticleRouter(v1 *gin.RouterGroup, authMiddleware *jwt.GinJWTMiddleware) {
	r := v1.Group("/blog-article").
		Use(authMiddleware.MiddlewareFunc()).
		Use(middleware.AuthCheckRole()).
		Use(actions.PermissionAction())
	{
		r.GET("", actions.Index[models.Article, dto.ArticleSearch]())
		r.GET("/:id", actions.View[models.Article, dto.ArticleById]())
		r.POST("", actions.Create[models.Article, dto.ArticleControl]())
		r.PUT("/:id", actions.Update[models.Article, dto.ArticleControl]())
		r.DELETE("", actions.Delete[models.Article, dto.ArticleById]())
	}
}
```

还需要一个 `app/blog/router/router.go`（照抄 `app/demo/router/router.go`）。它只做三件事：

```go
var (
	routerNoCheckRole = make([]func(*gin.RouterGroup), 0)
	routerCheckRole   = make([]func(v1 *gin.RouterGroup, authMiddleware *jwt.GinJWTMiddleware), 0)
)

// InitRouter 无参数：引擎从 sdk.Runtime 取，JWT 中间件用全局共享实例
func InitRouter() {
	var r *gin.Engine
	h := sdk.Runtime.GetEngine()
	if h == nil {
		h = gin.New()
		sdk.Runtime.SetEngine(h)
	}
	r = h.(*gin.Engine)

	authMiddleware := common.GetAuthMiddleware()   // 启动时 InitMiddleware 建好的实例
	InitBusinessRouter(r, authMiddleware)
}
```

`InitBusinessRouter` 再分别遍历两个切片，把 `/api/v1` 组传给每个注册函数。

注意 `InitRouter` **不接收参数**：引擎和 JWT 中间件都来自全局运行时，这样每个模块的 `InitRouter` 签名一致，才能被放进 `AppRouters` 切片统一调用。

> 捷径：`go run main.go app -n blog` 会生成整个骨架，**包括 `cmd/api/blog.go`**，省掉下面第五步。

## 第五步：注册到启动流程

**这一步最容易漏。** 新建了 `app/blog` 这个包，必须有人 import 它，否则它的 `init()` 不执行（第 10 节）。

在 `cmd/api/` 下新建 `blog.go`：

```go
package api

import "go-admin/app/blog/router"

func init() {
	AppRouters = append(AppRouters, router.InitRouter)
}
```

`init()` 会在包被 import 时自动执行，`AppRouters` 在 `runStartupHooks()` 里被消费。

**验证是否漏了**：启动日志里如果没看到你的路由，或访问返回 404，先查这里。

## 第六步：菜单与权限种子数据

只有表不行，UI 里看不到菜单，接口也会 403。需要在同一个迁移里补齐：

| 表 | 写什么 |
|---|---|
| `sys_api` | `/api/v1/blog-article` 的 GET/POST/PUT/DELETE |
| `sys_menu` | 菜单项：名称、路径、component、`v-permisaction` 标识、`sort` |
| `sys_menu_api_rule` | 菜单与接口的关联 |
| `casbin_rule` | 给 admin 角色授权 |

照抄 `1786700001000_demo_menu.go` 的结构（幂等 upsert）。三个坑：

- `sort` 不要超过 127（MySQL tinyint）。
- 菜单 ID 不要与已有模块冲突。
- 菜单名要与前端组件的 `name` 一致，否则 keep-alive 缓存失效。

## 第七步：验证

```bash
# 1. 迁移
go run -tags sqlite3 . migrate -c config/settings.sqlite.yml

# 2. 启动
go run -tags sqlite3 . server -c config/settings.sqlite.yml

# 3. 登录拿 token，再调接口
curl -X POST http://127.0.0.1:8000/api/v1/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"123456"}'

curl "http://127.0.0.1:8000/api/v1/blog-article?pageIndex=1&pageSize=10" \
  -H "Authorization: Bearer <token>"
```

逐项确认：

| 检查 | 期望 |
|---|---|
| 启动无报错 | 没有 `not support other engine`、没有路由注册 ERROR |
| GET 列表 | 200，`data.list` 是数组 |
| POST 新增 | 200，`data.id` 有值 |
| 无 token 访问 | 401 |
| 无权限角色访问 | 403 |
| 数据权限 | 只看到自己 created 的数据（`enabledp: true` 时） |

## 常见失败对照表

| 现象 | 原因 |
|---|---|
| 404 | 忘了 `cmd/api/blog.go` 里的 import + `AppRouters` 追加 |
| 编译失败 | Model 缺 `TableName`/`GetId`/`ControlBy`，或 DTO 缺方法 |
| 422 | `validate` 不通过，或 `form` tag 与前端字段名不一致 |
| 403 | `sys_api`/`casbin_rule` 没配 |
| 列表查不到数据 | 数据权限 fail-closed，路由组漏了 `PermissionAction()` |
| 更新报"记录不存在" | `ToModel` 没带 `Id` |
| 菜单不显示 | `sys_menu` 没写，或 `sort`/`parent_id` 配错 |

## 小结

- 单表 CRUD 只需：迁移 + model + dto + router + 注册 + 菜单种子。
- 泛型约束会在编译期抓住 90% 的配置错误。
- **新包必须被 import**，否则 `init()` 不执行。
- 菜单四张表要配齐，否则 UI 不显示或 403。
- 验证顺序：迁移 → 启动 → 列表 → 新增 → 权限。

## 必考题

1. 为什么单表 CRUD 不需要写 Api 和 Service？
2. 新模块路由 404，最可能漏了哪一步？
3. `ArticleSearch` 的 `search` tag 里 `column` 写 Go 字段名会怎样？
4. 更新接口报"记录不存在"，但数据明明存在，最可能是什么原因？
5. 不配 `casbin_rule` 会看到什么现象？
6. 为什么迁移里 `sort` 不能写 200？

<details>
<summary>参考答案（请先作答，再展开）</summary>

1. 通用 Action 已覆盖参数绑定、数据权限、操作人注入、分页与错误响应，只需提供模型和 DTO 的类型参数，框架就能组装出完整 handler。
2. 新建的 `app/blog/router` 包没有被 import，`init()` 没执行，`routerCheckRole` 里没有注册函数；需要在 `cmd/api/blog.go` 里 import 并追加 `AppRouters`。
3. `column` 必须是数据库列名。写 Go 字段名（如 `Title`）会生成 `WHERE Title LIKE ...`，列不存在导致 SQL 报错，或大小写敏感时匹配失败。
4. `ArticleControl.ToModel()` 没把 `Id` 带到模型里，更新时 `WHERE id = 0` 匹配不到行，返回 RowsAffected=0，被当作记录不存在。
5. 接口返回 403（无权限），前端即使显示菜单也调不通。
6. MySQL 的 `sort` 是 tinyint，上限 127；写 200 会被数据库拒绝，迁移中断，`checksilent` 的 `menu-sort-overflow` 也会报 ERROR。

</details>
