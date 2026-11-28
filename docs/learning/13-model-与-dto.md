---
title: "13 · 模型与 DTO"
order: 13
difficulty: 初级
prerequisites: ["07", "12"]
estimated_minutes: 30
exam_passed: false
exam_score: null
exam_date: null
tags: [go, gorm, dto, 参数绑定]
---

# 13 · 模型与 DTO

> 上一篇：[12 · 分层架构与一次请求](12-分层架构与一次请求.md) ｜ 下一篇：[14 · 路由、中间件与权限链](14-路由-中间件与权限.md)

## 这一节要解决什么

同一个业务对象在系统里有两种形状：**数据库里的样子**（Model）和**接口收发的样子**（DTO）。混用会出安全问题。这一节讲清两者边界。

## Model：表结构

```go
type DemoProduct struct {
	models.Model      // Id、CreatedAt、UpdatedAt、DeletedAt
	Name   string  `json:"name" gorm:"size:128;comment:名称"`
	Code   string  `json:"code" gorm:"size:128;comment:编码"`
	Price  float64 `json:"price" gorm:"comment:价格"`
	Status int     `json:"status" gorm:"comment:状态"`
	Remark string  `json:"remark" gorm:"comment:备注"`
	models.ControlBy  // CreateBy、UpdateBy
	models.ModelTime  // CreatedAt、UpdatedAt、DeletedAt
}

func (DemoProduct) TableName() string { return "demo_product" }

func (e *DemoProduct) GetId() interface{} { return e.Id }
```

三个必写项：

| 项 | 作用 | 漏了会怎样 |
|---|---|---|
| `TableName()` | 显式表名 | GORM 配置了 `SingularTable`，不推导复数，可能查错表 |
| `GetId()` | 通用 Action 取主键 | 泛型约束不满足，编译不过 |
| 内嵌 `ControlBy` | 提供 `SetCreateBy`/`SetUpdateBy` | 同上，编译不过 |

注意 `models.Model` 来自 `common/models`，它是 **contract 包的类型别名**：

```go
type Model = contractmodels.Model
```

用别名而不是 `type Model contractmodels.Model`，是为了完整继承方法集。`AGENTS.md` 有硬规定，`checksilent` 会检查。

### GORM 标签速查

| 标签 | 含义 |
|---|---|
| `size:128` | varchar(128) |
| `comment:名称` | 数据库列注释 |
| `primaryKey` | 主键 |
| `autoIncrement` | 自增 |
| `index` | 建索引 |

### 主键为什么分 `Id` 和业务主键

`models.Model` 提供 `Id`；有些表（如 `sys_post`）用业务字段作主键：

```go
PostId int `gorm:"primaryKey;autoIncrement" json:"postId"`
```

此时 `GetId()` 返回 `e.PostId`，`TableName()` 仍要显式写。

## DTO：请求与响应

DTO 放在 `app/{模块}/service/dto/`，一个文件放三个：

### 1. 列表/搜索 DTO

```go
type DemoProductSearch struct {
	dto.Pagination `search:"-"`
	Name   string `form:"name" search:"type:icontains;column:name;table:demo_product"`
	Code   string `form:"code" search:"type:exact;column:code;table:demo_product"`
	Status int    `form:"status" search:"type:exact;column:status;table:demo_product"`
}

func (m *DemoProductSearch) GetNeedSearch() interface{} { return *m }
```

- `form:` 决定从 query 里读哪个字段名。
- `search:` 告诉 `MakeCondition` 怎么拼 SQL。
- `dto.Pagination` 提供 `pageIndex`/`pageSize`，标 `search:"-"` 表示不参与条件。
- `GetNeedSearch()` 是约束要求的方法，返回自身给反射解析。

`search` 的 `type` 取值：

| type | SQL 形式 |
|---|---|
| `exact` | `= ?` |
| `iexact` | `LOWER(x) = LOWER(?)` |
| `contains` | `LIKE '%?%'` |
| `icontains` | 不区分大小写的 contains |
| `gt`/`gte`/`lt`/`lte` | 比较 |
| `order` | 作为排序字段 |
| `left` | 联表条件 |

### 2. 新增/修改 DTO

```go
type DemoProductControl struct {
	models.Model
	Name   string  `json:"name" validate:"required" label:"名称"`
	Code   string  `json:"code" validate:"required" label:"编码"`
	Price  float64 `json:"price"`
	Status int     `json:"status"`
	Remark string  `json:"remark"`
}

func (s *DemoProductControl) ToModel() (*models.DemoProduct, error) {
	return &models.DemoProduct{
		Model:  common.Model{Id: s.Id},
		Name:   s.Name,
		// ...
	}, nil
}
```

- `validate:"required"` 由 gin 的 binding 校验，缺失返回 422。
- `ToModel()` 把 DTO 转成 Model。**必须在方法里显式赋值每个字段**——不要图省事整体拷贝，那会把不该被客户端改的字段（如 `CreateBy`）带进来。

### 3. 详情/删除 DTO

```go
type DemoProductById struct {
	dto.ObjectById
}
```

`dto.ObjectById` 已内嵌 `Id int` 并实现了 `Bind` 和 `GetId`，直接复用。只有需要额外参数（比如带版本号）时才自己写字段。

## 为什么 Model 和 DTO 必须分开

| 风险 | 后果 |
|---|---|
| 用 Model 直接接收请求 | 客户端能改 `createBy`、`deletedAt`、`id`，越权或误删 |
| 用 Model 直接返回 | 泄露内部字段，前端依赖上就再也拆不掉 |
| 用 DTO 但整体拷贝 | 同上，危险字段被带进来 |

DTO 是**边界**：进来时白名单，出去时按需裁剪。列表要返回与模型不同的结构时，用 `ViewAs[Model, ById, Response]()`。

## 命名规范

| 对象 | 规则 | 示例 |
|---|---|---|
| DTO | `{Model}{Action}Req` | `SysPostPageReq` |
| 数据表 | `sys_` 前缀 + 下划线 | `sys_post` |
| API 路径 | `/api/v1/` + kebab-case | `/api/v1/sys-user` |

## 小结

- Model 描述表，必须有 `TableName()`、`GetId()` 和内嵌 `ControlBy`。
- DTO 是接口边界，分搜索、控制、ById 三类。
- `search` tag 驱动 WHERE 生成，`validate` tag 驱动校验。
- 字段要显式搬移，不做整体拷贝。
- Model 与 DTO 混用会造成越权和耦合。

## 必考题

1. 为什么 `TableName()` 必须显式声明？不写会怎样？
2. `search:"type:icontains;column:name;table:demo_product"` 各部分的含义是什么？
3. 用 Model 直接接收 POST 请求体，会带来什么安全问题？
4. `ToModel()` 里为什么逐个字段赋值，而不是 `*m = s` 之类的整体拷贝？
5. `DemoProductById` 只有一行 `dto.ObjectById`，为什么不用写 `Bind` 和 `GetId`？

<details>
<summary>参考答案（请先作答，再展开）</summary>

1. GORM 配置了 `SingularTable: true`，不会自动把结构体名转成复数表名；不显式声明可能推导出与数据库不一致的名字，查询失败或查错表。
2. `type:icontains` 不区分大小写的模糊匹配；`column:name` 对应数据库列 `name`；`table:demo_product` 限定表名，联表时避免歧义。
3. 客户端可以控制不该由它决定的字段，例如 `createBy` 伪造操作人、`id` 覆盖已有记录、`deletedAt` 软删数据，造成越权或数据破坏。
4. 整体拷贝会把 DTO 里本不该生效的字段（尤其权限相关字段）一并带入模型；逐个赋值相当于白名单。
5. 它内嵌了 `dto.ObjectById`，该方法集已被继承，`Bind` 与 `GetId` 直接可用。

</details>
