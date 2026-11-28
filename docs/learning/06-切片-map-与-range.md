---
title: "06 · 切片、map 与 range"
order: 6
difficulty: 初级
prerequisites: ["05"]
estimated_minutes: 25
exam_passed: false
exam_score: null
exam_date: null
tags: [go, slice, map, range]
---

# 06 · 切片、map 与 range

> 上一篇：[05 · 函数与作用域](05-函数与作用域.md) ｜ 下一篇：[07 · 结构体、方法与标签](07-结构体与标签.md)

## 这一节要解决什么

Go 没有 `ArrayList`、没有 `HashMap` 语法糖。日常开发用的就是切片（slice）和映射（map）。这一节讲清它们的坑，尤其是"切片是引用语义"这件事。

## 数组 vs 切片

数组长度是类型的一部分，`[3]int` 和 `[4]int` 是不同类型，平时很少直接用。**日常用的是切片**：

```go
var list []models.SysPost          // nil 切片，可以直接 append
list := make([]models.SysPost, 0)  // 空切片，len=0
list := []int{1, 2, 3}             // 字面量
```

仓库里的写法：

```go
var routers = sdk.Runtime.GetRouter()
mp := make(map[string]interface{})
```

和：

```go
list := make([]models.SysPost, 0)
```

**为什么要 `make([]T, 0)` 而不是 `var list []T`？** 两者都能 `append`，但 `make` 出来的非 nil，序列化成 JSON 时是 `[]` 而不是 `null`。接口返回列表时这点很重要。

## 切片的三要素

切片是对底层数组的**视图**，包含三部分：指针、长度 `len`、容量 `cap`。

```go
s := make([]int, 3, 5)  // len=3, cap=5
s = append(s, 4)        // 还有容量，原地写
s = append(s, 5, 6)     // 容量不够，重新分配并复制
```

关键结论：

- `append` 可能返回**新的底层数组**，所以必须写 `s = append(s, x)`。
- 切片之间共享底层数组，改一个可能影响另一个（除非发生了扩容复制）。
- 复制切片要用 `copy(dst, src)`，`dst = src` 只是复制了视图。

```go
a := []int{1, 2, 3}
b := a[:2]      // b 与 a 共享数组
b[0] = 99       // a[0] 也变成 99
```

## map

```go
m := make(map[string]bool)
m["/api/v1/health"] = true

v, ok := m[key]   // 两值写法：值 + 是否存在
```

**读取不存在的 key 不会报错**，返回零值。所以判断存在性必须用 `v, ok :=`。

**map 不能并发写**，并发读写会直接 panic（运行时检测）。需要并发时用 `sync.RWMutex` 或 `sync.Map`。

**遍历顺序是随机的**，不要依赖顺序。

仓库例子 `cmd/api/server.go`：

```go
var probePaths = map[string]bool{
	otherrouter.APIPrefix + otherrouter.HealthPath: true,
}
...
if probePaths[c.FullPath()] { ... }
```

这里只判断存在，不关心值，`bool` 只是占位。

## range

```go
for i, v := range list { }     // 索引, 值
for i := range list { }        // 只要索引
for _, v := range list { }     // 只要值
for k, v := range m { }        // key, value
for k := range m { }           // 只要 key
```

**三个常见坑：**

1. `v` 是副本。`for _, v := range list { v.Name = "x" }` 改不到原数据，要用 `list[i].Name`。
2. `range` 遍历期间对切片的 `append` 行为不确定，避免边遍历边改长度。
3. 遍历 map 顺序随机。

## 切片常用操作

```go
len(s)                 // 长度
cap(s)                 // 容量
append(s, x)           // 追加
copy(dst, src)         // 复制
s[1:3]                 // 左闭右开
```

**删除元素**没有内置函数，惯用写法：

```go
s = append(s[:i], s[i+1:]...)
```

## 字符串也是"字节切片"

```go
s := "你好"
len(s)        // 6（UTF-8 字节数，不是字符数）
[]rune(s)     // 按字符拆分
```

需要按"字"处理中文时先转 `[]rune`。

## 小结

- 日常用切片，不用数组；`make([]T, 0)` 保证 JSON 序列化为 `[]`。
- 切片是视图，`append` 必须重新赋值；切片间可能共享底层数组。
- map 读不存在的 key 返回零值，用 `v, ok :=` 判断存在；map 不能并发写、顺序随机。
- `range` 的 value 是副本；字符串长度是字节数。

## 必考题

1. `var s []int` 和 `s := make([]int, 0)` 有什么区别？在接口返回 JSON 时表现如何？
2. 下面代码输出什么？为什么？
   ```go
   a := []int{1, 2, 3, 4, 5}
   b := a[1:3]
   b[0] = 100
   fmt.Println(a)
   ```
3. 如何判断 map 里是否存在 key `"admin"`？
4. 为什么 `for _, v := range list { v.Status = "1" }` 修改不到原切片？正确写法是什么？
5. 为什么 map 遍历顺序每次可能不同？这对业务代码意味着什么？

<details>
<summary>参考答案（请先作答，再展开）</summary>

1. `var s []int` 是 nil 切片，JSON 序列化为 `null`；`make([]int, 0)` 是长度 0 的非 nil 切片，序列化为 `[]`。列表接口通常希望后者。
2. 输出 `[1 100 3 4 5]`。`b` 与 `a` 共享底层数组，`b[0]` 就是 `a[1]`。
3. ```go
   if v, ok := m["admin"]; ok { _ = v }
   ```
4. `range` 返回的 `v` 是元素副本，改副本不影响原元素。应使用索引：`for i := range list { list[i].Status = "1" }`。
5. Go 故意随机化 map 遍历顺序，防止程序依赖顺序。业务代码不能假设顺序，需要顺序时先对 key 排序。

</details>
