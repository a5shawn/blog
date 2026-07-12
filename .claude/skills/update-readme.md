---
name: update-readme
description: 扫描 docs/ 目录中的所有 md 文件，将缺失的文件链接按照分类追加到 README.md 中
scope: project
---

# Update README Skill

扫描 `docs/` 目录下所有子目录中的 `.md` 文件，将尚未在 `README.md` 中引用的文件按分类追加进去。

## 执行步骤

### 1. 收集所有文档文件

使用 Glob 工具扫描所有 md 文件：

```
Glob pattern: "docs/**/*.md"
```

这会返回类似 `docs/frontend/vue/Vue组件封装原则.md` 的相对路径。

### 2. 读取当前 README.md

读取 `README.md` 的完整内容，提取所有已存在的链接目标路径。

从 README.md 中提取所有 `](./docs/...)` 格式的链接路径，构成已存在文件集合。例如：
- `./docs/frontend/common/前端权限控制方案.md`
- `./docs/frontend/vue/Vue3为什么需要setup.md`

### 3. 计算差异

对比 Glob 结果和 README 中已有的链接，找出**尚未被引用**的文件列表。

### 4. 解析文件路径并分组

对于每个新文件，解析路径结构：

```
docs/<section>/<subsection>/<filename>.md
```

- `<section>` — 一级分类（如 `frontend`、`backend`）
- `<subsection>` — 二级分类（如 `common`、`vue`、`api`）
- `<filename>` — 去掉 `.md` 后缀后作为链接的显示文本

按 `<section>` → `<subsection>` 分组。

### 5. 确定分类标题

**一级标题（##）**—— 优先复用 README 中已存在的同名标题：

- 扫描 README.md 中已有的 `## ` 开头的标题
- 如果 section 目录名对应的标题已存在（如 `## 前端` 对应 `frontend` 目录），则复用
- 如果不存在，则新建标题。常见映射：
  - `frontend` → `## 前端`
  - `backend` → `## 后端`
  - 无法推断时，直接使用目录名的英文首字母大写形式（如 `## Devops`）

**二级标题（###）**—— 同样优先复用已存在的：

- 扫描对应 `##` 区域下已有的 `### ` 标题
- 如果 subsection 目录名对应的标题已存在，则复用
- 如果不存在，则新建。常见映射：
  - `common` → `### Common`
  - `vue` → `### Vue`
  - `h5` → `### H5`
  - `api` → `### Api`
  - 无法推断时，使用目录名的首字母大写形式

**注意：**`h5` 等空目录下如果没有 md 文件，不会出现在 Glob 结果中，自然会被跳过。

### 6. 追加新条目到 README.md

对于每个未引用的文件，在 README.md 的对应位置追加：

```markdown
- [<filename>](./docs/<section>/<subsection>/<filename>.md)
```

**追加规则：**

1. 如果该文件所属的 `##` section 不存在于 README 中 → 在文件末尾追加整个 section 块
2. 如果 section 存在但 `###` subsection 不存在 → 在对应 section 区域末尾追加 subsection 块
3. 如果 section 和 subsection 都存在 → 在该 subsection 区域的末尾追加新的列表项
4. 每个 section 之间保留一个空行分隔

**编辑策略：**
- 使用 Edit 工具进行精确插入，保持已有内容不变
- 如果需要在已有 subsection 中追加条目，找到该 subsection 下最后一个列表项后插入
- 如果需要新建 subsection，找到对应 `##` section 的末尾（下一个 `## ` 之前或文件末尾）插入
- 如果需要新建 section，在文件末尾追加

### 7. 幂等性保证

- 已存在于 README 中的链接**绝不重复添加**
- 同一个文件路径只添加一次
- 如果所有文件都已引用，不做任何修改并告知用户

## 链接格式

```markdown
- [显示名称](./docs/<section>/<subsection>/<filename>.md)
```

- 显示名称：文件名去掉 `.md` 后缀
- 路径：以 `./docs/` 开头的相对路径
- 不使用绝对路径
