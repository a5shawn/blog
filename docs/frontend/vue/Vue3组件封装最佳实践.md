# Vue3 组件封装最佳实践

在前端业务开发中，我们每天都在写组件。但“写出一个能跑的组件”和“封装一个可维护、可复用的优质组件”之间，往往隔着一道工程化的鸿沟。

很多团队在从 Vue 2 迁移到 Vue 3 后，依然沿用旧的思维模式：滥用 Mixins、Props 定义随意、样式耦合严重。这导致项目后期维护成本激增。本文将基于实际业务场景，总结一套 **“稳、实、易用”** 的 Vue 3 组件封装最佳实践。

## 一、 接口契约：类型即文档

在 Vue 3 + TypeScript 体系下，组件的 Props 和 Emits 就是它的 API 契约。**不要使用运行时声明，务必使用基于类型的声明。**

### ❌ 避免：模糊的运行时声明

```ts
// 这种写法丢失了类型提示，且无法生成准确的组件文档
defineProps({
  title: String,
  config: Object, // 什么是Object？结构是什么？完全黑盒
})
```

### ✅ 推荐：泛型声明 + 默认值分离

```vue
<script setup lang="ts">
interface Props {
  title: string
  count?: number
  status?: 'success' | 'error' | 'loading'
}

// withDefaults 仅在使用 <script setup> 时有效
const props = withDefaults(defineProps<Props>(), {
  count: 0,
  status: 'success',
})
</script>
```

**💡 实战要点：**

- **Emits 也要类型化：** 使用 `defineEmits<{ (e: 'update', val: number): void }>()`，杜绝魔法字符串。
- **拒绝复杂对象 Prop：** 尽量不要把整个 Store 或巨型配置对象作为 Prop 传入。保持 Props 为原始值或简单结构，有利于响应式追踪性能，也让组件更纯粹。
- **善用 `$attrs` 透传：** 对于 Button、Input 等基础 UI 组件，使用 `defineOptions({ inheritAttrs: false })` 配合 `v-bind="$attrs"`，将未定义的属性精准透传给内部 DOM，保留原生 HTML 能力（如 `form`, `tabindex`）。

## 二、 逻辑复用：Composable 替代 Mixin

Vue 3 彻底告别 Mixin。所有可复用的状态逻辑都应封装为 **Composable（组合式函数）**。

### 核心原则

1.  **命名规范：** 必须以 `use` 开头，如 `usePagination`、`useFormValidation`。
2.  **输入输出明确：** 接收 Refs/Reactive 作为参数，返回清晰的响应式状态和方法。
3.  **职责单一：** 一个 Composable 只做一件事。

### 💡 实战示例：双向绑定的简化

表单组件常需处理多个 `v-model`，手动写 computed get/set 极其繁琐。推荐使用 VueUse 的 `useVModel`：

```ts
import { useVModel } from '@vueuse/core'

const props = defineProps<{ name: string; age: number }>()
const emit = defineEmits(['update:name', 'update:age'])

// 一行代码搞定双向绑定，且支持懒加载和深层监听
const nameModel = useVModel(props, 'name', emit)
const ageModel = useVModel(props, 'age', emit)
```

## 三、 扩展性设计：插槽与样式

### 1. 永远提供作用域插槽（Scoped Slots）

即使当前不需要，也建议预留作用域插槽。它为未来扩展提供了数据通道，且完全向下兼容。

```vue
<!-- 暴露内部状态，让外部决定如何渲染 -->
<slot name="item" :data="item" :index="index" :isActive="isActive(index)">
  <span>{{ item.label }}</span> <!-- 默认回退 -->
</slot>
```

### 2. 样式隔离与主题化

- **Scoped 是底线：** 防止全局污染。
- **CSS Variables 做令牌：** 将颜色、间距定义为 CSS 变量，而非硬编码 SCSS 变量。这使得组件可以在**不修改源码、不重新编译**的情况下被外部主题覆盖。
  ```css
  .btn {
    --btn-bg: var(--color-primary, #409eff);
    background: var(--btn-bg);
  }
  ```

## 四、 性能意识：该省则省

封装组件不能只图方便而牺牲性能：

- **大列表必上虚拟滚动：** 数据 >100 条时，不要试图用分页或 `v-show` 掩盖问题。
- **非首屏组件异步加载：** 弹窗、图表等使用 `defineAsyncComponent`。
- **纯展示数据去响应式：** 大型静态 JSON、配置项、第三方库实例，使用 `markRaw()` 包裹，避免 Vue 进行不必要的深度代理。

---

## 📝 总结

| 维度         | ❌ 过时/错误做法          | ✅ Vue 3 最佳实践                   |
| :----------- | :------------------------ | :---------------------------------- |
| **类型定义** | 运行时数组/对象声明       | `defineProps<T>()` + `withDefaults` |
| **逻辑复用** | Mixins / 全局挂载         | Composables (`useXxx`)              |
| **双向绑定** | 单 modelValue + 手动 emit | 多 v-model + `useVModel`            |
| **属性透传** | 逐个声明或忽略            | `inheritAttrs: false` + `$attrs`    |
| **扩展性**   | 仅具名插槽                | 作用域插槽 + CSS 变量               |
| **数据处理** | 全量响应式                | `markRaw` / 虚拟滚动 / 异步加载     |

**核心心法：**

> 封装不是为了炫技写出“万能组件”，而是为了**降低调用方的心智负担**。
> 一个好的组件，其 API 应该像原生 HTML 标签一样直观，内部复杂度对使用者完全透明。在动手封装前，请先问自己：“这个逻辑真的需要抽成组件吗？还是一个简单的 Composable 就够了？”

**少即是多，稳胜于巧。** 希望这份指南能帮助你的团队构建出真正经得起业务考验的 Vue 3 组件库。
