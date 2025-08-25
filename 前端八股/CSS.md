# CSS

#### 盒模型

- 标准盒模型box-sizing: content-box;

  `width/height` **只包含 content 区域**。

  总宽度需要手动加上 `padding + border`。

  **应用场景：**

  - 更加语义化，适合内容尺寸固定，但可接受额外空间的情况。
  - 比如文字内容区域必须固定宽度时。

- 怪异盒模型box-sizing: border-box

  `width/height` **包含 content + padding + border**。

  不用额外计算，总宽度就是写在 CSS 里的数值。

  **应用场景：**

  - 常用于响应式布局，避免计算麻烦。
  - UI 组件开发时常用，因为能保证盒子总尺寸不变。
  - 比如栅格布局（grid system）里设定宽度百分比时。

- JS如何获取盒模型对应的宽和高

  （1）dom.style.width/height只能取到行内样式的宽和高，style 标签中和 link 外链的样式取不到。
  （2）dom.currentStyle.width/height（只有IE兼容）取到的是最终渲染后的宽和高
  （3）window.getComputedStyle(dom).width/height同（2）但是多浏览器支持，IE9 以上支持。
  （4）dom.getBoundingClientRect().width/height也是得到渲染后的宽和高，大多浏览器支持。IE9 以上支持，除此外还可以取到相对于视窗的上下左右的距离。
  （6）dom.offsetWidth/offsetHeight包括高度（宽度）、内边距和边框，不包括外边距。最常用，兼容性最好。

#### 行内元素和块级元素

- 行内元素

  特点：

  - **不会独占一行**，和其他行内元素排在同一行。
  - 只能设置 **左右的 margin 和 padding**，上下 margin 不起作用（padding 上下能起作用，但不影响布局）。
  - 宽高 **由内容决定**，不能随意设置 `width/height`。
  - 一般只能包含 **文本或其他行内元素**，不能直接包含块级元素。

- 块级元素

  特点：

  - **独占一行**，默认会在前后换行。
  - 可以设置 **宽度、高度、margin、padding**。
  - 宽度默认 **撑满父容器**。
  - 可以包含 **行内元素** 和 **块级元素**

- 行内块元素 (inline-block)
  - 表现上和行内元素一样（不换行），
  - 但可以设置宽高和上下 margin/padding。

#### BFC

- 什么是 BFC？

BFC 是 **CSS 中的一种渲染区域**，在这个区域里，元素的布局规则会和外部隔离，不会影响到外部的布局。
 可以理解为：开启了一个“独立小世界”，内部元素按照 BFC 的规则排布，和外部互不干扰。

------

- 触发 BFC 的条件

只要元素满足以下任意条件之一，就会形成 BFC：

- 根元素（`<html>`）
- `float` 的值不为 `none`
- `position` 为 `absolute` 或 `fixed`
- `display` 为 `inline-block`、`table-cell`、`table-caption`、`flex`、`inline-flex`、`grid`、`inline-grid`
- `overflow` 不为 `visible`（如 `hidden`、`auto`、`scroll`）

------

- BFC 的特性（重点）

1. **内部盒子会在垂直方向一个接一个放置**（标准文档流）。
2. **BFC 区域不会和浮动元素重叠**。
3. **计算 BFC 高度时，内部浮动元素也会被计算进去**（解决高度塌陷）。
4. **同一个 BFC 内部，元素的 margin 会发生折叠**；不同 BFC 之间不会。

------
- 应用场景

​	BFC 在实际开发中很有用，主要应用场景有：

 - 清除浮动（解决高度塌陷）

​	父容器没有高度，但子元素都浮动了，导致父容器高度为 0：	

```
.parent {
  overflow: hidden; /* 触发 BFC */
}
```

👉 父元素会把浮动子元素的高度计算进去。

------

- 避免文字被浮动元素覆盖

```
.text {
  overflow: hidden; /* 触发 BFC */
}
```

👉 BFC 会让文字区域避开浮动元素，自动环绕。

------

- 阻止 margin 折叠

```
.div1 {
  margin-bottom: 20px;
}
.div2 {
  margin-top: 30px;
  overflow: hidden; /* 触发 BFC */
}
```

👉 正常情况下 margin 会折叠为 30px，但用 BFC 可以避免折叠，保持 50px 间距。

#### IFC

- 什么是 IFC？

**IFC (Inline Formatting Context, 行内格式化上下文)**
 它是 **W3C CSS 规范**里的一种 **格式化上下文（Formatting Context）**，专门用来处理 **行内级元素**（inline-level boxes，比如 `span`、`a`、文字节点等）的排版规则。

当一个块级元素里 **只包含行内级元素** 时，就会形成一个 **IFC**。

------

- IFC 的特性

1. **行内元素在水平方向上排列**
   - 从左到右（或从右到左，取决于书写模式）依次排列。
   - 水平方向会被 **父元素的 content box** 约束。
   - 一行放不下会自动换行。
2. **垂直方向对齐规则（vertical-align）**
   - 行内元素的对齐方式由 `vertical-align` 决定（默认是基线对齐 baseline）。
   - 常见值：`baseline`、`middle`、`top`、`bottom`。
3. **行盒（line box）**
   - 每一行文字或行内元素会被包裹在一个 **line box（行框）** 里。
   - line box 的高度由该行最高的元素（line-height / font-size 影响）决定。
   - 行内元素的排列和对齐规则都是在 line box 里完成的。
4. **不会触发 margin 折叠**
   - 不像 BFC 里 block-level 元素的垂直 margin 会折叠，IFC 里 margin 不会发生折叠。

------
- IFC 的典型应用场景

1. **文字和图标混排**
   - 如 `文字 + 小图标` 在同一行中垂直对齐。
2. **按钮里文字居中**
   - 通过 `line-height` 让文字在按钮高度里垂直居中。
3. **文字环绕图片**
   - 图片是行内块（inline-block）时，会和文字一起在 IFC 中排版，形成环绕效果。

#### position

## 1. `position` 的取值

### （1）`static`（默认值）

- 默认定位方式，元素按照 **普通文档流** 排列。
- `top / right / bottom / left / z-index` 无效。

```
.box {
  position: static; /* 默认值 */
}
```

------

### （2）`relative`（相对定位）

- 相对于 **自己原本的位置** 进行偏移。
- **仍保留原本占用的空间**。
- 常用于给子元素建立参考系。

```
.box {
  position: relative;
  top: 20px; /* 往下移 20px */
  left: 10px;
}
```

------

### （3）`absolute`（绝对定位）

- 相对于 **最近的已定位祖先元素**（非 `static`）进行定位。
- 如果没有已定位祖先，则相对于 `<html>`（视口）。
- **不保留原本的空间**，脱离文档流。

```
.parent {
  position: relative; /* 作为定位参考 */
}
.child {
  position: absolute;
  top: 10px;
  left: 10px;
}
```

------

### （4）`fixed`（固定定位）

- 相对于 **浏览器视口** 进行定位，不随页面滚动而变化。
- 常用于导航栏、悬浮按钮。

```
.nav {
  position: fixed;
  top: 0;
  left: 0;
}
```

------

### （5）`sticky`（粘性定位）

- 介于 `relative` 和 `fixed` 之间。
- **在一定范围内表现为 relative，当滚动到设定位置时表现为 fixed**。
- 常用于表头、吸顶效果。

```
.header {
  position: sticky;
  top: 0; /* 滚动到顶部时固定 */
}
```

#### 选择器

# 1. **CSS 选择器分类**

### 🔹（1）基础选择器

- **通配符选择器**：`* {}` → 选择所有元素
- **元素选择器**：`div {}` → 选择某种标签
- **类选择器**：`.box {}` → 选择 class="box" 的元素
- **ID 选择器**：`#id {}` → 选择 id="id" 的元素

------

### 🔹（2）组合选择器

- **并集选择器**：`div, p {}` → 同时选择 div 和 p
- **交集选择器**：`div.box {}` → 同时满足 div 且 class="box"

------

### 🔹（3）关系选择器

- **后代选择器**：`div p {}` → div 里的所有 p
- **子选择器**：`div > p {}` → div 的直接子元素 p
- **相邻兄弟选择器**：`div + p {}` → 紧跟在 div 后的 p
- **通用兄弟选择器**：`div ~ p {}` → div 后所有同级的 p

------

### 🔹（4）属性选择器

- `[type] {}` → 含有 type 属性的元素
- `[type="text"] {}` → type=text 的元素
- `[class^="icon"] {}` → class 以 "icon" 开头
- `[class$="btn"] {}` → class 以 "btn" 结尾
- `[class*="box"] {}` → class 中包含 "box"

------

### 🔹（5）伪类选择器

- 动态伪类：`:hover`、`:active`、`:focus`
- 结构伪类：`:first-child`、`:last-child`、`:nth-child(n)`
- 否定伪类：`:not(.class)`

------

### 🔹（6）伪元素选择器

- `::before`、`::after`
- `::first-letter`、`::first-line`

------

# 2. **CSS 权重（specificity）计算规则**

权重主要用来决定**当多个规则作用在同一元素上时，哪条规则优先生效**。

### 🔹 权重分值

- **内联样式**：1000
- **ID 选择器**：100
- **类 / 属性 / 伪类选择器**：10
- **元素 / 伪元素选择器**：1
- **通配符（\*）、继承、浏览器默认样式**：0

------

### 🔹 计算方式

把选择器分成四类，按顺序比较：

```
内联样式 > ID > 类/属性/伪类 > 元素/伪元素
```

📌 示例：

```
div { color: blue; }         /* 权重 1 */
.box { color: green; }       /* 权重 10 */
#id { color: red; }          /* 权重 100 */
style="color: purple"        /* 权重 1000 */
```

同一个元素上，最终生效的是 `紫色 (inline style)`。

------

# 3. **注意事项**

1. **继承的样式没有权重**（几乎等于 0），会被任何直接声明覆盖。
2. **`!important` 会提高优先级**，但不改变权重数值，始终优先于普通声明。
3. 如果 **权重相同**，遵循 **就近原则**：写在 CSS 文件里**后面**的会覆盖前面的。
4. **通配符 (\*)、继承、浏览器默认样式** 权重最低。