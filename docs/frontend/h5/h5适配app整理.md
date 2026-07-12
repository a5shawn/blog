# h5适配app汇总整理

本文记录 H5 页面在 App WebView 中遇到的兼容性问题及解决方案。

---

## clearInterval

### 问题描述

在 App WebView 环境中，`setInterval` / `setTimeout` 的行为与标准浏览器存在差异，主要体现在 App 进入后台时定时器的执行策略不同。

### 具体表现

| 平台            | 行为                                                                                                             |
| --------------- | ---------------------------------------------------------------------------------------------------------------- |
| iOS WKWebView   | App 进入后台后，定时器会被暂停（throttle），回到前台后恢复。暂停期间积压的回调不会补执行，而是在下一个周期继续。 |
| iOS UIWebView   | App 进入后台后定时器继续运行（旧版行为，已废弃）。                                                               |
| Android WebView | 部分厂商 ROM 对后台 WebView 做了进程冻结，定时器可能被完全终止，回到前台后也不会自动恢复。                       |

### 常见坑

**1. 页面切后台后倒计时不准**

```js
// ❌ 不可靠：App 切后台期间定时器被暂停，倒计时会"变慢"
let countdown = 60;
const timer = setInterval(() => {
  countdown--;
  updateUI(countdown);
  if (countdown <= 0) clearInterval(timer);
}, 1000);
```

**2. clearInterval 未能正确清除**

在 WebView 中，页面跳转或返回时，如果未在 `beforeunload` / `pagehide` 中清理定时器，部分 WebView 不会自动回收，导致定时器继续运行。

```js
// ❌ 页面返回后定时器仍在跑
let timer = null
mounted() {
  timer = setInterval(this.pollData, 3000)
}
// 缺少 beforeDestroy / unmounted 中的清理
```

### 推荐方案

**方案一：基于时间戳的倒计时（推荐）**

不依赖定时器回调次数，而是用时间戳做差：

```js
// ✅ 基于时间戳，不受定时器暂停影响
let deadline = Date.now() + 60000; // 60秒后
const timer = setInterval(() => {
  const remain = Math.max(0, deadline - Date.now());
  updateUI(Math.floor(remain / 1000));
  if (remain <= 0) clearInterval(timer);
}, 1000);
```

**方案二：结合 visibilitychange 补偿**

```js
document.addEventListener("visibilitychange", () => {
  if (!document.hidden) {
    // 页面回到前台，重新计算并修正 UI 状态
    correctCountdown();
  }
});
```

**方案三：使用 requestAnimationFrame 替代**

对于不需要精确间隔的场景，用 `requestAnimationFrame` 驱动力度更轻量：

```js
function poll() {
  // 执行业务逻辑...
  requestAnimationFrame(poll); // 页面不可见时会自动暂停
}
requestAnimationFrame(poll);
```

### 清理规范

```js
// ✅ 页面销毁时务必清理
mounted() {
  this.timer = setInterval(...)
},
beforeDestroy() {
  clearInterval(this.timer)
  this.timer = null
}
```

---

## flex gap

### 问题描述

CSS `gap` 属性在 flexbox 布局中的支持较晚，部分旧版 WebView 不兼容。

### 兼容性

| 环境                                 | flex gap 支持     |
| ------------------------------------ | ----------------- |
| iOS Safari ≥ 14.5                    | ✅ 支持           |
| iOS Safari < 14.5                    | ❌ 不支持         |
| Android Chrome ≥ 84                  | ✅ 支持           |
| Android WebView（系统 < Android 10） | ❌ 部分不支持     |
| Android 微信 WebView（X5 内核）      | ⚠️ 部分版本不支持 |

### 问题表现

```css
/* 在不支持的 WebView 中，gap 不生效，子元素之间无间距 */
.list {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}
```

### 兼容方案

**方案一：margin 兜底（推荐）**

```css
.list {
  display: flex;
  flex-wrap: wrap;
  /* 兜底：margin 模拟 gap */
  margin: -6px; /* 抵消最外层间距 */
}
.list > * {
  margin: 6px;
}
/* 支持的浏览器用 gap 覆盖 */
@supports (gap: 12px) {
  .list {
    gap: 12px;
    margin: 0;
  }
  .list > * {
    margin: 0;
  }
}
```

**方案二：使用 CSS Grid 替代**

`gap` 在 Grid 布局中的支持远早于 Flex，iOS Safari 从 10.3 起就支持 Grid 的 `gap`：

```css
.list {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 12px;
}
```

**方案三：PostCSS 自动处理**

使用 `postcss-gap-properties` 插件，构建时自动降级：

```js
// postcss.config.js
module.exports = {
  plugins: [require("postcss-gap-properties")],
};
```

### 实践建议

1. **新项目**：优先用 Grid 布局（兼容性更好），或确认最低支持 iOS 14.5+
2. **旧项目改造**：采用 `@supports` 渐进增强，margin 兜底
3. **微信 H5**：微信 X5 内核版本碎片化严重，建议一律加 margin 兜底
4. **注意**：`gap` 在 Grid 和 Flex 中的表现一致，但兼容性差异很大，不要混淆
