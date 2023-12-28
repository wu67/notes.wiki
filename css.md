## CSS权重及优先级(执行顺序)
1. 开发者比浏览者(浏览器设置)优先
   通过浏览器扩展实现的则不一定, 扩展可能是在尾部追加样式, 导致后来者先生效
3. !important
4. 内联 (1000)
5. id选择器 (100)
6. 类/伪类/属性 选择器 (10)
7. 元素/伪元素 选择器 (1)
8. 通配符 (0)
9. 继承的样式

> 好吧, 上面是翻书总结出来的. 但是书上并没有讲到 **关系选择器**, 然后大部分csdn、简书等抄袭文章就清一色抄袭这个套路了hhh

```html
<!--假设有html如下-->
<body class="body-class">
<div class="box">
   <div class="content">content</div>
</div>
</body>
```
```scss
// red
.box .content { color: red; }
.box > .content { color: red; }
.box > div { color: red; }
.content { color: black; }
```
```scss
// black
.box * { color: red; }
.content { color: black; }

// red
.content { color: black; }
.box * { color: red; }
```
```scss
// black
.box .content { color: red; }
.box > .content { color: black; }
```
```scss
// red 此处‘关系’不同
.box .content { color: red; }
body > .content { color: black; }
```
```scss
// red
.box .content { color: red; }
.box div { color: black; }
```
```scss
// black
.box .content { color: red; }
.body-class > .content { color: black; }
```

### 所以`关系选择器`权重比`类名选择器`大

### 尽量使用id和类名选择器，其次标签(属性)、结构、最后伪类伪元素
- 几个伪类选择器的定义顺序
  - a:link 初始
  - a:visited 已访问
  - a:hover 悬停
  - a:focus 光标
  - a:active 活动

## 单位
* px：绝对单位，页面按精确像素展示
* em：相对单位，基准点为父节点字体的大小，如果自身定义了font-size按自身来计算，整个页面内1em不是一个固定的值
* rem：相对单位，可理解为root em, 相对根节点html的字体大小来计算
* vh、vw：主要用于页面视口大小布局，在页面布局上更加方便简单

## 隐藏元素

|                        | display: none | visibility: hidden | opacity: 0 |
| :--------------------- | :------------ | :----------------- | ---------- |
| 页面中                 | 不存在        | 存在               | 存在       |
| 重排                   | 会            | 不会               | 不会       |
| 重绘                   | 会            | 会                 | 不一定     |
| 自身绑定事件 | 不触发        | 不触发   | 可触发 |
| transition    | 不支持    | 支持       | 支持       |
| 子元素可复原    | 不能    | 能         | 不能       |
| 可否触发事件 | 能            | 能     | 不能       |

## 文本
### 文本换行
应该同时使用
```css
overflow: hidden;
word-wrap: break-word;
```
### 单行文本省略
```scss
.ellipsis {
    overflow: hidden;
    white-space: nowrap;
    text-overflow: ellipsis;
}
```
### 多行文本省略号
```css
.mul-line-ellipsis {
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 3;
  overflow: hidden;
}
```
### font
- @font-face font-family

  font-family属性**严格区分大小写**
- 几个字体族名
  - serif 衬线
  - sans-serif 非衬线
  - cursive 仿手写
  - fantasy
  - monospace 等宽
 
```scss
// 苹方 冬青简 微软雅黑 思源 文泉驿 
font-family: "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", "Source Han Sans", "Wenquanyi Micro Hei",  sans-serif;

// 自定义
@font-face {
  font-family: '${name}';
  src: url(''),
  url(''),
  local('');
}

.font-type {
  // important 根据情况可选
  font-family: '${name}', sans-serif !important;
}
```

## 颜色
- 十六进制
- rgb 和 rgba (支持透明度)
  rgb(255, 255, 255) , rgba(255, 255, 255, 1)
- 16种基本颜色和150中扩展颜色
  white，……
- hsl 和 hsla 
  hue（色调）、saturation（饱和度）、lightness（亮度），表示颜色柱面坐标表示法

### background-color: transparent
表示透明的背景；可以在不希望元素有背景颜色、同时又不希望用户对浏览器的颜色设置影响到设计时使用

## 媒体查询
尽量将媒体查询的规则靠近与他们相关的规则，不要将他们一起放到一个独立的样式文件中，或者丢在文档的最底部，这样做只会更容易被忘记

1. 在link元素中的media属性使用媒体查询
1. 在import 语句中

 ```css
@import url(style.css) ${query}
 ```
 
1. 在外部样式表中

 ```css
@media ${query} {
    body { ......;}
    ......
}
 ```

## 布局 
### box-sizing
**默认值**为content-box

```css
box-sizing: content-box | border-box | inherit;
```
- content-box : width | height = content 即宽高属性仅控制页面元素的内容宽高，**不包括**内边距和边框
- border-box ：width | height = content + padding + border 

### 布局方式(实际上flex默秒全)
- 流体布局
  扩展浏览器窗口时，页面内容会扩展以适应页面
- 凝胶布局
  内容宽度不变，外边距随浏览器窗口扩展或收缩；通常把内容放到中央
  - 优点： 与冻结布局相同，不过通常更美观
- 表格显示布局
  若要建立多栏布局，且内容栏均匀，表格显示是一个很好的策略
- ~~冻结布局~~（小米官网的部分页面就是这样，如果把电脑屏幕竖起来，你就别想切换部分页面了）
  内容宽度不变，不随浏览器窗口扩展或收缩
  - 优点： 可以对设计提供更多控制
  - 缺点： 不能有效利用浏览器宽度

**position**

- static 静态（默认）正常流
- absolute 绝对 相对于 static 定位以外的第一个父元素进行定位，可以用z-index属性进行分层
- relative 相对 元素会先正常流入页面，然后偏移，即相对自己原位置偏移
- fixed 固定 相对浏览器窗口定位，不随页面滚动（ios上有各种毛病）

使用绝对、相对、固定定位时，属性top right bottom left可用于指定元素位置

### 居中
- flex布局

  泛用性较强
  ```scss
  .wrap {
    display: flex;
    align-items: center; // 侧轴对齐方式
    justify-content: center; // 主轴对齐方式
  }
  ```
#### 水平
- 行内元素
  ```scss
  .item { text-align: center; }
  ```
- 块元素（宽度确定）
  ```scss
  .item { margin: 0 auto; }
  ```
- 块元素（宽度不确定）
  ```scss
  .wrap {
    position: relative;
  }
  .item {
    position: absolute;
    left: 50%; // 先让item的左边定位到wrap的center
    transform: translateX(-50%); // 再让item向左移 自身的50%距离
  }
  ```
#### 垂直
- 高度确定
  ```scss
  $height: 100px;
  .item {
    position: absolute;
    top: 50%;
    height: $height;
    margin-top: -($height / 2);
  }
  ```
- 高度不确定
  ```scss
  .item {
    // 跟水平居中异曲同工
    position: absolute;
    top: 50%;
    transform: translateY(-50%);
  }
  ```
  还可以利用vertical-align属性，过于麻烦，还是flex实际一点
  
### 一些注意的地方
#### 外边距的折叠
在正常的页面流中，上下相邻的块元素的外边距(两者边框之间的距离)会折叠为较大的一方的大小

#### clear
clear 属性会设置块元素的左侧/右侧不允许出现浮动元素，设置后，该块元素会向下移动，直至浮动元素不会覆盖其上

```css
footer {
  clear: left;
  clear: right;
  clear: both;
}
```

### BFC (block formatting context)
>A block formatting context contains everything inside of the element creating it that is not also inside a descendant element that creates a new block formatting context.

#### BFC的最显著的效果就是建立一个隔离的空间，断绝空间内外元素间相互的作用
处于BFC内部的元素与外部的元素相互隔离，使内外元素的定位不会相互影响. 清除浮动、margin塌陷

* 根元素(`<html>`)
* overflow 值不为 visible 的块元素
* 浮动元素（元素的 float 不是 none）
* 绝对定位元素（元素的 position 为 absolute 或 fixed）
* 弹性元素（display为 flex 或 inline-flex元素的直接子元素）
* 网格元素（display为 grid 或 inline-grid 元素的直接子元素）
* 行内块元素（元素的 display 为 inline-block）
* 表格单元格（元素的 display为 table-cell，HTML表格单元格默认为该值）
* 表格标题（元素的 display 为 table-caption，HTML表格标题默认为该值）
* 匿名表格单元格元素（元素的 display为 table、table-row、 table-row-group、table-header-group、table-footer-group（分别是HTML table、row、tbody、thead、tfoot的默认属性）或 inline-table）
* display 值为 flow-root 的元素
* contain 值为 layout、content或 paint 的元素
* 多列容器（元素的 column-count 或 column-width 不为 auto，包括 column-count 为 1）
* column-span 为 all 的元素始终会创建一个新的BFC，即使该元素没有包裹在一个多列容器中（标准变更，Chrome bug）

#### flex 与 flex: 1 1 auto;
3个属性分别为 flex-grow | flex-shrink | flex-basis
双值时首值、3值时前两值 必为无单位数值, 单值根据值类型判断为grow / basis
```html
<div class="contain">
        <div class="a">a</div>
        <div class="b">b</div>
        <div class="c">c</div>
    </div>
```
```scss
.contain {
            width: 400px;
            display: flex;
        }
        .a {
            width: 100px;
            flex: 1 1 auto;
        }
        .b {
            width: 150px;
            flex: 3 3 auto;
        }
        .c {
            width: 100px;
            flex: 1 1 auto;
        }
```
grow总值>1时: 剩余空间 * 单个权值 / 总权值. 即a: 50 * 1 / (1+3+1) = 110px.
grow总值<1时(单个值为小数) 总权值当做1来计算, 算式同上

shrik 总值>1时:
总权重 1 * 100 + 3 * 150 + 1 * 100 = 650
收缩后值为: css设定长度 - (溢出长度 * shrik设置值 * css设定长度 / 总权值)

shrik 总值<1时:
权重计算方式同上, 但溢出长度的计算有所不同: 原溢出长度 * (shrik总值) / 1
收缩后的值计算方式同上