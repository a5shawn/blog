# 前端权限控制方案

前端权限控制主要分三个层面：**路由权限**、**菜单权限**、**按钮/操作权限**。下面逐层展开讲。

---

## 一、权限模型

一般项目中采用 **RBAC（基于角色的访问控制）** 模型：

```
用户 → 角色 → 权限（路由/菜单/按钮）
```

登录后接口返回用户信息，包含 `roles` 或 `permissions` 数组：

```json
{
  "userId": 1001,
  "username": "zhangsan",
  "roles": ["admin", "editor"],
  "permissions": ["user:add", "user:edit", "article:publish"]
}
```

---

## 二、路由权限控制（核心）

有两种主流方案：

### 方案一：动态路由（推荐）

根据用户角色，从后端或本地过滤出该用户能访问的路由，动态添加。

```js
// router/index.js
// 先定义完整的路由表（全量路由）
const asyncRoutes = [
  {
    path: '/user',
    component: Layout,
    meta: { roles: ['admin'] }, // 只有admin能访问
    children: [{ path: 'list', component: UserList }],
  },
  {
    path: '/article',
    component: Layout,
    meta: { roles: ['admin', 'editor'] },
    children: [{ path: 'publish', component: ArticlePublish }],
  },
]

// 路由守卫中做过滤
router.beforeEach(async (to, from, next) => {
  const token = store.getters.token

  if (token) {
    if (!store.getters.userId) {
      // 获取用户信息和权限
      const { roles, permissions } = await store.dispatch('getUserInfo')
      // 过滤出有权限的路由
      const accessRoutes = filterRoutes(asyncRoutes, roles)
      // 动态添加路由
      accessRoutes.forEach((route) => router.addRoute(route))
      next({ ...to, replace: true })
    } else {
      next()
    }
  } else {
    // 白名单直接放行，否则跳登录
    whiteList.includes(to.path) ? next() : next('/login')
  }
})

// 过滤函数
function filterRoutes(routes, roles) {
  return routes.filter((route) => {
    if (route.meta && route.meta.roles) {
      return route.meta.roles.some((role) => roles.includes(role))
    }
    return true
  })
}
```

**优点**：无权限的路由根本不存在于 `router` 中，直接访问 URL 也 404。
**适用场景**：中大型项目，安全性要求高。

### 方案二：路由拦截（简单场景）

路由表固定，在路由守卫中统一判断：

```js
router.beforeEach((to, from, next) => {
  const { roles } = store.getters
  const requiredRoles = to.meta.roles

  if (requiredRoles && !requiredRoles.some((r) => roles.includes(r))) {
    next('/403') // 跳无权限页
  } else {
    next()
  }
})
```

**优点**：实现简单。
**缺点**：路由表中仍然包含无权限的路由，用户可能通过直接输入 URL 访问到页面（虽然守卫会拦截），安全性稍差。

---

## 三、菜单权限

菜单权限和路由权限基本是**同步生成**的。动态路由过滤完之后，用过滤后的路由表来渲染侧边栏菜单：

```js
// store/modules/permission.js
const state = {
  routes: [], // 最终渲染的菜单数据
}

const mutations = {
  SET_ROUTES(state, routes) {
    state.routes = constantRoutes.concat(routes)
  },
}

// 组件中直接使用
// <sidebar :menus="$store.state.permission.routes" />
```

路由过滤了，菜单自然就过滤了，两者共用一套权限数据。

---

## 四、按钮/操作权限

页面内的按钮权限，用**自定义指令**或**权限组件**控制：

### 自定义指令方式（推荐，简洁）

```js
// directives/permission.js
import store from '@/store'

const permission = {
  mounted(el, binding) {
    const { value } = binding // v-permission="['admin']"
    const permissions = store.getters.permissions

    if (value && value.length > 0) {
      const hasPermission = permissions.some((p) => value.includes(p))
      if (!hasPermission) {
        el.parentNode && el.parentNode.removeChild(el)
      }
    }
  },
}

// 使用
// <el-button v-permission="['user:add']">新增用户</el-button>
```

### 权限组件方式

```jsx
<Authority permission="user:delete">
  <el-button>删除</el-button>
</Authority>
```

**注意**：前端按钮权限只是 UI 层的隐藏，**后端接口一定要做权限校验**，防止绕过前端直接调接口。

---

## 五、接口权限兜底

在响应拦截器中统一处理：

```js
axios.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response.status === 403) {
      Message.error('没有操作权限')
      // 可选：跳回首页或登录页
    }
    if (error.response.status === 401) {
      // token 过期，跳登录
      store.dispatch('logout')
    }
    return Promise.reject(error)
  },
)
```

---

## 六、权限数据存储

```
登录后 → 拿到 token + 用户信息（roles/permissions）
       → 存到 Vuex/Pinia + localStorage（持久化）
       → 路由守卫根据这些信息做判断
```

**Token** 一般存 `localStorage` 或 `cookie`，每次请求带上：

```js
axios.interceptors.request.use((config) => {
  const token = store.getters.token
  if (token) {
    config.headers.Authorization = `Bearer ${token}`
  }
  return config
})
```

---

## 总结

| 层面         | 实现方式                                | 关键点                           |
| ------------ | --------------------------------------- | -------------------------------- |
| **路由权限** | 动态路由（`addRoute`）或路由守卫拦截    | 动态路由更安全，推荐             |
| **菜单权限** | 与路由权限同步，用过滤后的路由渲染菜单  | 和路由共用一套逻辑               |
| **按钮权限** | 自定义指令 `v-permission` 或权限组件    | 只控制 UI 展示，后端必须二次校验 |
| **接口权限** | Axios 拦截器统一处理 401/403            | 作为最后一道防线                 |
| **数据存储** | Token + 权限信息存 Store + localStorage | 页面刷新后恢复状态               |

**核心原则**：前端权限控制本质是**提升用户体验**（不该看到的不展示），真正的安全靠后端接口鉴权。两者配合使用才完整。
