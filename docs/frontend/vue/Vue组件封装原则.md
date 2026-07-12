# Vue 组件封装原则

面试官问"组件怎么封装的"，背后考察的是：**你有没有封装意识，能不能设计出可维护、可复用的组件边界**。

## 核心原则

> 组件封装的核心原则是：**对外暴露接口，对内隐藏实现**。Vue 组件通过 **Props + Events + Slots** 三驾马车来定义对外契约。

---

## 一、Props —— 定义输入

组件通过 Props 声明它需要什么数据，这是最基础的封装边界。

### 要点

- **细粒度优先**：尽量声明具体的字段，而不是传一个完整对象（避免内部对数据结构的强依赖）
- **类型校验 + 默认值**：在 props 定义中声明 `type`、`required`、`default`、`validator`
- **单向数据流**：组件内部绝不直接修改 props

```js
// ❌ 不好：传整个对象，内部依赖不确定
props: {
  user: Object
}

// ✅ 好：只声明需要的字段，组件职责清晰
props: {
  userId: { type: String, required: true },
  userName: { type: String, default: '' },
  avatarUrl: { type: String, default: '/default-avatar.png' }
}
```

### 面试可用的例子

```js
// 通用 Table 组件的 props 设计 —— 只声明它需要知道的
props: {
  columns: { type: Array, required: true },   // [{ key, title, width }]
  data: { type: Array, required: true },       // 行数据
  loading: { type: Boolean, default: false },
  pagination: { type: Object, default: () => ({ page: 1, pageSize: 20 }) }
}
```

---

## 二、Events —— 定义输出

组件通过 emit 通知父组件发生了什么事，而不是直接操作父组件的状态。

### 要点

- **只通知，不决策**：组件只做"发生了什么"，怎么做由父组件决定
- **命名有语义**：`update:xxx` 配合 `v-model`，`close` / `select` / `submit` 等
- **不要用 `this.$parent` / `$children`**：那是撕开封装边界的行为

```js
// ✅ 好：只通知，不决策
emit("select", selectedItem);

// ❌ 不好：组件自己做决策，破坏了可复用性
const result = await callSomeApi(item);
if (result.success) {
  emit("update-list");
}
```

### `v-model` 的演进

Vue 3 支持多个 `v-model`，可以精确控制双向绑定：

```vue
<template>
  <SearchBox v-model:keyword="keyword" v-model:category="category" />
</template>
```

---

## 三、Slots —— 扩展性

Slots 是组件封装中最容易被忽视的。好的组件在需要灵活渲染的地方留出插槽。

### 三种插槽的用途

| 类型           | 场景                                       |
| -------------- | ------------------------------------------ |
| **默认插槽**   | 组件主体内容可替换                         |
| **具名插槽**   | 头部、尾部、空态、加载态等特定区域可自定义 |
| **作用域插槽** | 把组件内部数据暴露出去，让父组件定制渲染   |

```vue
<!-- <List> 组件不知道每项怎么展示，交给父组件 -->
<List :items="items">
  <template #item="{ item }">
    <MyCard :data="item" />
  </template>
  <template #empty>
    <EmptyState text="暂无数据" />
  </template>
</List>
```

> 面试话术：**"作用域插槽是 Vue 组件扩展性最强的武器——组件可以把选择权完全交出去，自己只负责结构和行为。"**

---

## 四、封装粒度 —— 组件该多大

分层设计是封装的基础：

```
原子组件 (Button / Input / Tag)
  → 纯 UI 元素，不感知业务
分子组件 (SearchBar / Table / Form)
  → 组合原子，有简单的交互逻辑
页面组件 (UserListPage / OrderDetail)
  → 包含数据请求、路由、状态管理，通常不再复用
```

> 面试话术：**"如果一个组件里有超过 3 个不相关的功能，说明该拆了。如果一个组件不知道怎么命名，说明职责不清。"**

### 判断什么时候该拆

- 组件有多个 if/else 分支渲染不同的 UI → 说明可能有多个变体，考虑拆分子组件
- 组件内部有多个不相关的 `watch` 或 `computed` → 考虑用 composable 抽离
- 一个模板超过 200 行 → 先抽子组件，再抽 composable

---

## 五、Composition API 对封装的提升

Vue 3 的 composable 可以把组件内的逻辑抽成独立函数，组件本身只做胶水工作：

```vue
<script setup>
// 组件只负责"组装"——把数据和渲染粘起来
const { data, loading, error, refresh } = useFetch("/api/list");
const { visible, toggle } = useToggle();
</script>
```

组件不再是一个巨大的"什么都能做"的单元，而是**多个独立逻辑单元的组装点**。

---

## 六、值得注意的反面模式

| 反面模式           | 问题                                     | 改进                                    |
| ------------------ | ---------------------------------------- | --------------------------------------- |
| **prop 透传多层**  | A → B → C → D，改一个 prop 要动 4 个文件 | `provide / inject` 或 `v-bind="$attrs"` |
| **组件内部发请求** | 通用组件耦合数据源，无法复用到不同页面   | 数据由父组件传入或通过 composable 注入  |
| **组件做太多事**   | 列表 + 表单 + 弹窗全在一个文件里         | 按职责拆分，每个组件只做一件事          |

---

## 面试回答节奏

1. **点题**：「组件封装就是定义好对外接口，内部怎么实现外部不关心。Vue 的工具是 props / events / slots。」
2. **展开 props**：类型校验、单向数据流、细粒度优于整对象
3. **展开 events**：只通知不决策、emit 命名规范
4. **展开 slots**：灵活性来源，作用域插槽是最强扩展点
5. **收尾**：「总的来说，好的封装 = 清晰的职责边界 + 稳定的外部接口 + 可扩展的内部插槽。封装不是让组件变小，而是让组件的依赖关系可预期。」

---

## 延伸问题

### 父组件怎么访问子组件内部方法？

用 `defineExpose` / `ref` 主动暴露，而不是依赖 `$children`。

```vue
<script setup>
function doSomething() {
  /* ... */
}
defineExpose({ doSomething });
</script>
```

### `v-bind="$attrs"` 有什么用？

把父组件传递的非 prop 属性（class、style、事件监听）透传到子组件内指定的元素上，适合"包装"原生元素的高阶组件。

### 封装和复用是一回事吗？

不是。封装关注的是**边界**——组件内外部的契约。复用是封装带来的结果之一，但一个封装良好的组件也可以是一次性的（比如页面组件），只要它的职责清晰、依赖关系可预期。
