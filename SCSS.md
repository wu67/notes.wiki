#### 嵌套 即为子选择器
```scss
.content {
    color: #000;
    h1 {
        font-size: 32px;
    }
 }
// 相当于下面这个
.content {
    color: #000;
}
.content h1 {
    font-size: 32px;
}
```

#### &父选择器
```scss
.content {
    color: #000;
    &:hover {
        font-size: 32px;
    }
    & .main{
        font-size: 16px;
    }
}
// 相当于下面这个
.content {
    color: #000;
}
.content:hover {
    font-size: 32px;
}
.main .content {
    font-size: 16px;
}
```
*注意 `&` 后面有没有空格的区别*
```scss
.flex {
  display: flex;
  align-content: flex-start;
  align-items: center;
  &.column {
    // 无空格编译后为 .flex.column
    // 即连个类应用在同一个元素上方生效
    flex-direction: column;
  }
}
```

#### @import 
```scss
// 假设有 _reset.scss ，应如下引用，后缀可省略，默认为scss；
// 该文件内容会被整合进使用了@import语句的文件
// 下划线开头的不会被单独编译成一个文件
@import "reset";
```

#### $为变量，@mixin为复用，@include可引用@mixin的内容，#{}为插值，@each
```scss
$box-width: 100px;
$prefixes: -webkit-, -moz-, -ms-, "";
@mixin prefix($name, $value) {
 @each $pre in $prefixes {
   #{$pre}#{$name}: $value;
 }
}
// @include引用@mixin的内容
.button {
    @include prefix(border-radius, 1em);
}

// 相当于
.button {
    -webkit-border-radius:1em;
    -moz-border-radius:1em;
    -ms-border-radius:1em;
    border-radius:1em;
}
```

#### @extend继承
不能直接调用@mixin指令，只能调用class或者id名

```scss
.error { border: 1px #f00; background-color: #fdd; }
.seriousError { 
    @extend .error; 
    border-width: 3px; 
}
// 相当于
.error, .seriousError { border: 1px #f00; background-color: #fdd; }
.seriousError { border-width: 3px; }

```

#### @function
```scss
@function percentage($target, $context) {
    @return ($target / $context) * 100%;
}

.sidebar {
    width: percentage(450px, 768px);
}
```

#### @for
```scss
.item {
    position: absolute;
    right: 0;
    @for $i from 1 through 3 {
        &.item-#{$i} {
            top: 30px * $i;
        }
    }
}
```

#### @if, @else if, @else
```scss
.main {
    @if $base-color == red {
        font-size: 16px;
    } @else if $base-color == blue {
        font-size: 18px;
    } @else {
        font-size: 20px;
    }
}
```

#### @while
```scss
$i: 1;

.item {
    position: absolute;
    right: 0;
    @while $i <= 3 {
        &.item-#{$i} {
            top: 30px * $i;
        }
        $i: $i + 1;
    }
}
```

#### 数学运算和一些方法
```scss
+
–
*
/ (有時候需要加上括號或其他運算子避免被當成一般語法)
%
round($number)
ceil($number)
floor($number)
abs($number)
percentage($number)
min($list)
max($list)
```
[其他内置方法参见](http://sass-lang.com/documentation/Sass/Script/Functions.html)

#### 颜色
```scss
rgba(#111111, 0.8);
可以用 hex 取代 rgba
lighten($color, 20%); // 調亮
darken($color, 20%); // 調暗
saturate($color, 20%); // 升飽和
desaturate($color, 20%); // 降飽和
mix($color1, $color2, 30%); // 混合比例
grayscale($color); // 灰階
invert($color); // 反轉
complement($color); // 補色
```

#### @media 媒体查询
语法和css的一样，不过可以写进@mixin里

``感觉下面的例子很鸡肋，有待研究``

```scss
// 可以这样写
@mixin response-to($query) {
    @media (min-width: $query) {
        @content
    }
}

.btn {
    @include response-to(780px) {
        //......
    }
}

// 也可以这样写
@mixin response-to($media) {
    @if $media == tablet {
        @media (min-width: 700px) {
            @content
        }
    }
}

.btn {
    @include response-to(tablet) {
        //......
    }
}
```
