# 为什么需要 `setup`？

## 一句话切入

> `setup` 是 Vue 3 引入 Composition API 的**入口函数**，它的本质作用是解决 Vue 2 Options API 在**逻辑组织**和**逻辑复用**两方面的瓶颈。

## 1. 逻辑组织：从「选项切片」到「功能聚合」

### Vue 2 Options API 的问题

一个组件如果有多个功能模块（比如搜索 + 排序 + 分页），它们的代码被迫按 `data` / `methods` / `computed` / `watch` 分散在各个选项块里。300 行的组件可能要上下跳跃几十次才能读完一个功能的完整逻辑。

```js
// Options API — 一个搜索功能散布在四个区域
export default {
  data() {
    return { query: '', results: [], loading: false }
  },
  computed: {
    hasResults() {
      return this.results.length > 0
    },
  },
  watch: {
    query() {
      this.debouncedSearch()
    },
  },
  methods: {
    async search() {
      /* ... */
    },
    debouncedSearch: _.debounce(function () {
      /* ... */
    }, 300),
  },
}
```

### Vue 3 `setup` 的解决

你可以按**功能**组织代码，而不是按**选项类型**。同一个功能的响应式状态、计算属性、方法、侦听器写在一起，内聚性更强，阅读体验接近普通的 JavaScript 函数。

```js
// Composition API — 搜索功能自包含
setup() {
  const query = ref('')
  const results = ref([])
  const loading = ref(false)
  const hasResults = computed(() => results.value.length > 0)

  watch(query, debounce(() => { /* ... */ }, 300))

  async function search() {
    loading.value = true
    results.value = await fetch(`/api/search?q=${query.value}`)
    loading.value = false
  }

  return { query, results, loading, hasResults, search }
}
```

> 当组件超过 200 行时这个优势会越来越明显。你不用 `setup` 也能写，但代码会随着复杂度增长而变得越来越难以维护。

## 2. 逻辑复用：从「命名空间冲突」到「纯函数组合」

### Vue 2 mixins 的痛点

- **命名冲突**：两个 mixin 都定义了 `data()` 里的同名属性
- **来源不清晰**：这个 `results` 是哪个 mixin 注入的？
- **无法传参**：mixin 的选项是静态的，无法像函数一样动态传参

### Vue 3 composables 的解决

`setup` 让你可以直接调用函数来复用逻辑——就是普通的 JavaScript 函数，没有隐式注入，没有命名冲突：

```js
// useSearch.ts — 可复用、可测试、可传参
export function useSearch(initialQuery = '') {
  const query = ref(initialQuery)
  const results = ref([])
  const loading = ref(false)

  async function search() {
    loading.value = true
    results.value = await fetchSearch(query.value)
    loading.value = false
  }

  return { query, results, loading, search }
}
```

```js
// 在任意组件中使用
setup() {
  const { query, results, loading, search } = useSearch('default')

  // 还可以组合其他 composable
  const { user } = useAuth()
  const { pagination } = usePagination()

  return { query, results, loading, search, user, pagination }
}
```

这是 `setup` 最有说服力的场景：**composables 只是函数**，可以嵌套、传参、条件调用、甚至可以在组件外部使用。

> 对比 React hooks 和 Vue composables 的差异——Vue 的 composable 不依赖调用顺序、不需要 `useEffect` 的依赖数组，因为 Proxy 驱动的响应系统天然是声明式的。

## 3. 类型推断的飞跃

Vue 2 的 Options API 对 TypeScript 的支持基本上是"反向工程"——通过 `this` 的上下文推断类型，非常脆弱。

`setup` 让 Vue 3 可以基于 `ref<T>()` 和 `reactive<T>()` 的返回值做精确的类型推断，`this` 不再参与类型推导：

```ts
// Vue 2 — 需要各种修饰
const vm = new Vue({
  data: { count: 0 as number },
  methods: {
    increment() {
      this.count++ // this 的类型推断很脆弱
    },
  },
})
```

```ts
// Vue 3 — 类型天然精确
setup() {
  const count = ref(0) // Ref<number>
  const user = reactive({ name: 'Alice' }) // { name: string }
  function increment() {
    count.value++
  }
  return { count, user, increment }
}
```

> `setup` 让 Vue 3 的 TS 支持做到了"一等公民"级别，不需要额外的装饰器或类组件库。

## 4. 函数作用域隔离

`setup` 内部没有 `this`，所有变量都是闭包内的局部变量。这意味着：

- **没有隐式共享状态**：所有响应式数据都显式声明和返回
- **Tree-shaking 更友好**：没用到的导出可以被摇掉
- **更容易做单元测试**：可以独立测试 composable 函数

## 面试回答节奏

1. **直接回应**：「`setup` 是 Composition API 的入口，主要为了解决两个问题：逻辑组织和逻辑复用。」
2. **展开逻辑组织**：举一个 Options API 碎片化的例子 → setup 如何聚合
3. **展开逻辑复用**：mixins 的痛点 → composables 的优雅
4. **顺带提 TS 和 tree-shaking**（加分项，但不是核心）
5. **收尾**：「所以本质上是 Vue 为了适应**中大型应用**的复杂度而引入的。小项目用 Options API 没问题，但一旦逻辑需要跨组件复用或组件自身变复杂，setup + composable 的模式优势就很明显了。」

## 面试官可能追问的延伸问题

### `setup()` 和 `<script setup>` 有什么区别？

`<script setup>` 是编译时语法糖——少一层 `return`、性能更优、写起来更像标准 JS。

```vue
<script setup>
const count = ref(0) // 自动暴露到模板，无需 return
</script>
```

### Options API 会废弃吗？

不会。Vue 团队明确表示会继续支持。Options API 适合简单组件，Composition API 适合复杂场景，两者可以共存。

### 你在项目中是如何组织 composables 的？

按领域拆分（`useAuth`、`useSearch`、`usePagination`），每个 composable 独立文件，返回值用纯对象 / 解构。
