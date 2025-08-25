# HTML

## 1. **HTML 基础结构**

标准 HTML5 文档骨架：

```
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>文档标题</title>
</head>
<body>
  页面内容
</body>
</html>
```

### 关键点：

- **`<!DOCTYPE html>`**：声明文档类型，避免进入 **怪异模式（quirks mode）**。
- **`<html lang="zh-CN">`**：告诉浏览器页面语言，有助于 **SEO** 和 **屏幕阅读器**。
- **`<meta charset="UTF-8">`**：指定字符编码，避免乱码。
- **`<meta name="viewport">`**：移动端适配，控制缩放和布局。
- **`<title>`**：网页标题，对 SEO 影响巨大。

------

## 2. **语义化标签**

HTML5 引入语义化标签，用于替代大量无语义的 `div`。

### 常见语义标签：

- **文档结构**：
  - `<header>`：头部内容（logo、导航）。
  - `<footer>`：底部（版权、备案）。
  - `<nav>`：导航栏。
  - `<section>`：独立的区块（新闻版块、评论区）。
  - `<article>`：独立的文章（博客、新闻正文）。
  - `<aside>`：侧栏（广告、相关链接）。
  - `<main>`：页面主体（一个页面只允许一个）。
- **文本语义**：
  - `<strong>`：强调（语气强烈，比 `<b>` 更有语义）。
  - `<em>`：弱强调（比 `<i>` 更有语义）。
  - `<mark>`：高亮。
  - `<abbr>`：缩写。
  - `<time>`：时间。

### 优点：

1. **结构清晰**：开发者可快速理解。
2. **SEO 友好**：搜索引擎能更好地解析。
3. **可访问性**：屏幕阅读器能更好地朗读。

📌 **面试常问**：语义化的好处是什么？

------

## 3. **常见标签属性**

### （1）`alt`

- 用于 `<img>`，在图片无法加载时显示。
- 对 SEO 极其重要，搜索引擎通过它理解图片内容。

```
<img src="cat.png" alt="一只橘猫">
```

### （2）`title`

- 鼠标悬停时显示提示信息。

```
<p title="提示信息">文本</p>
```

### （3）`srcset`

- 响应式图片，让浏览器根据设备选择合适图片。

```
<img src="small.jpg"
     srcset="large.jpg 2x, medium.jpg 1.5x"
     alt="风景">
```

### （4）`defer` 和 `async`

- 用于 `<script>` 脚本加载：

```
<script src="app.js" defer></script>
<script src="app.js" async></script>
```

- `defer`：**脚本延迟到 DOM 解析完成后执行**，顺序执行。
- `async`：**脚本下载完成立即执行**，顺序不一定。

📌 **面试常问**：`defer` 和 `async` 区别？

------

## 4. **表单元素及属性**

### 常见元素：

- `<input>`：文本框、单选框、复选框、文件上传等。
- `<textarea>`：多行输入。
- `<select><option>`：下拉菜单。
- `<button>`：按钮。

### 常见属性：

- `name`：表单数据的字段名，提交时以 `name=value` 形式传递。
- `value`：默认值。
- `checked`：复选/单选框默认选中。
- `required`：必填。
- `disabled`：禁用。
- `placeholder`：提示文本。

📌 **面试常问**：为什么表单需要 `name`？
 👉 因为提交时后台只接收 `name=value`。

------

## 5. **SEO 相关**

搜索引擎优化（SEO）和 HTML 密切相关。

### **meta 标签**

```
<meta name="description" content="网站描述，50-160字符">
<meta name="keywords" content="前端,HTML,SEO">
```

- `description`：搜索结果摘要内容。
- `keywords`：现代搜索引擎几乎不用，但面试可提。

### **标题层级**

- 页面应有且仅有一个 `<h1>`。
- `<h2> ~ <h6>` 用于分级标题。

### **结构化数据**

搜索引擎更容易理解页面：

```
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "前端八股文总结",
  "author": "张三",
  "datePublished": "2023-01-01"
}
</script>
```

### **SEO 最佳实践**

- 使用语义化标签。
- 给图片加 `alt`。
- 正确使用标题 `<h1>`、`<h2>`。
- 控制页面层级（避免太深）。
- URL 简洁有语义。

------

## 6. **浏览器渲染机制**

从 **HTML 到屏幕渲染** 的过程：

1. **解析 HTML** → 生成 **DOM 树**。
2. **解析 CSS** → 生成 **CSSOM 树**。
3. **DOM + CSSOM** → 合成 **Render Tree（渲染树）**。
4. **Layout（回流）** → 计算每个节点的大小和位置。
5. **Paint（重绘）** → 绘制像素。
6. **Composite（合成）** → GPU 加速合成图层。

### **回流（Reflow）**

- 当页面布局/几何属性变化时发生（如宽高、位置变化）。
- 代价高，会影响子元素和父元素。

### **重绘（Repaint）**

- 当元素样式改变（颜色、背景），不影响布局时触发。

### **优化建议**

- 避免频繁操作 DOM（使用 DocumentFragment 或一次性修改 class）。
- 使用 `transform` 代替 `top/left` 移动元素。
- 合理使用 `will-change` 提前让浏览器优化。

📌 **面试常问**：什么情况下触发回流？如何优化？