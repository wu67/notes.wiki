## JavaScript 基础
### JavaScript的实现
- **ECMAScript**为核心
- **文档对象模型**把整个页面映射为一个多层节点结构，提供访问和操作网页内容的接口
- **浏览器对象模型**提供与浏览器交互的方法和接口;例如history
```html
<a href="javascript:history.go(-1);">返回</a>
```

### 类型
#### 原始类型（primitive type），又称“基本类型”
- null
- undefined
- boolean
- number
- string
- symbol(ES6新增)

特征为：
- 在内存中占据**固定**大小，被保存在**栈**内存中
- 可以用typeof判断是哪种类型
- 复制原始(基本)类型时，实际上创建了一个该值的副本

#### 对象类型（object type）
- 保存在**堆**内存之中
- 可以用instanceof判断是哪种类型
- 复制对象时，实际上复制了一个指针（引用），指向同一个对象；因为包含 对象(引用)类型的 那个变量，包含的实际上是指向该对象的指针

除了5种原始类型之外的都是对象类型（引用类型），如：
- Object
- Array
- Function
- Date
- RegExp
- Error
- 包装对象（最好不要使用）
  + Boolean
  + Number
  + String 

### undefined - undeclared - null
- undefined 、void 0、void 1 之间没有实质区别（void 是一个运算符，它不改变它后面的表达式的结果，void 运算仅返回 undefined)
- undefined 是值的一种，指**从未赋过值**
- undeclared 表示**变量还没被声明过**(没被 let | const | var 过)
- `typeof 两者`都会返回 "undefined"，**但直接访问** undeclared 的变量会抛出错误 ReferenceError: ****is not defined
- `null`指曾经赋过值，**但目前没有值**

###### 如果直接访问object内未声明的键值, 得到的应该是 undefined
直接访问该键的属性例如length, 则会抛出错误`Uncaught TypeError: Cannot read property 'length' of undefined`

```js
// debug.js
const DEBUG = true;
```
```js
// 如果DEBUG变量未声明会报错
// Uncaught ReferenceError: DEBUG is not defined
if (DEBUG) {
    console.log('error');
}

// 正确用法; 当 DEBUG 值为 true 时生效
if (typeof DEBUG !== "undefined") {
    console.log('debugging is staring');
}
```

### NaN
NaN 意指“不是一个数字”，或者理解为“无效数值”“失败数值”“坏数值”。

很少直接使用到 NaN。通常都是在计算失败时，作为 Math 的某个方法的返回值出现的（例如：Math.sqrt(-1)）或者尝试将一个字符串解析成数字但失败了的时候（例如：parseInt("blabla")）
```js
// 它是**唯一一个非自反**的值
NaN == NaN  // false
NaN === NaN  // false
NaN !== NaN  //true
NaN != NaN  //true

// 从 ES 6 开始，可以用 Number.isNaN() 来判断是不是 NaN
var a = 2 / "foo",
    b = "foo";

Number.isNaN(a);  // true
Number.isNaN(b);  // false
```
### EPSILON
表示 1 和 大于1的最小值 的差值。
它的值接近于 `2.2204460492503130808472633361816E-16`，或者说是`2的-52次方`
```js
let x = 0.2,
    y = 0.3,
    z = 0.1
equal = (Math.abs(x - y + z) < Number.EPSILON)
```

### Infinity 无穷 
```js
var a = 1 / 0;  // Infinity
var b = -1 / 0;  // -Infinity
```
- 计算结果一旦溢出为无穷数，就**再也无法**得到有穷数了
- Infinity / Infinity 是一个未定义操作，结果为 NaN

### 函数
- JavaScript没有重载（函数同名而参数列表不同）
  + 通过检查传入的参数 类型/数量 并作出不同反应，可以模仿重载
- 传入函数的参数
  + JavaScript所有函数的参数都是**按值传递**的
  + 参数只提供便利，并非必须，可以传递任意数量的参数
  + 在函数内部可以通过arguments对象访问参数；arguments与数组类似，但**不是**数组
- 函数对象的 length 属性是其声明的 参数的个数
- 函数应始终有返回值，或者永远不返回值；时有时无则会给调试带来麻烦 
- 关于函数
  + 每个函数都是function类型的实例，函数名为指向函数对象的**指针**，不会与某个函数绑定
  + 函数内有2个对象 arguments 和 this
  + 每个函数都有两个非继承而来的方法：apply() 和 call()，它们的强大之处在于，**扩充作用域**，使对象与方法之间无耦合
 
## 其他
- JavaScript**不允许**直接访问内存中的位置；操作对象时，实际上是在操作**对象的引用**
- 解除引用；**全局对象**一旦数据不再有用，最好将其值设置为null，以便释放其引用
- 垃圾回收
  - 标记清除 主流方式，2012年后主流浏览器均采用
    - > 这个算法假定设置一个叫做根（root）的对象（在Javascript里，根是全局对象）。定期的，垃圾回收器将从根开始，找所有从根开始引用的对象，然后找这些对象引用的对象……从根开始，垃圾回收器将找到所有可以获得的对象和所有不能获得的对象。
    - > 弊端：那些无法从根对象查询到的对象都将被清除。
    - 不过实际上这个弊端应该影响不大，起码我没写过这种代码
  - 引用计数 该方式中，循环引用不会被回收
    - 弊端：循环引用
- 一个页面中的**事件处理程序**不应过多，建立在事件冒泡机制之上的**事件委托技术**能有效控制其数量
- 建议在浏览器卸载页面**前移除**所有事件处理程序

#### 防抖 节流
防抖: 连续的事件触发，只执行一次回调, 反复触发则重新计时
节流: 连续的事件触发, 但间隔一段时间只执行一次

#### AJAX
在不重新加载整个网页的情况下, 向服务器发异步请求，获得数据后通过操作DOM更新页面

## 上拉加载 下拉刷新
iscroll、better-scroll、pulltorefresh.js

## 事件模型
* 原始事件模型（DOM0级）
* 标准事件模型（DOM2级）
* IE事件模型（基本不用

#### 原始事件模型
* 绑定速度快
    *  DOM0级事件具有很好的跨浏览器优势，会以最快的速度绑定，但由于绑定速度太快，可能页面还未完全加载出来，以至于事件可能无法正常运行
* 只支持冒泡，不支持捕获
* 同一个类型的事件只能绑定一次, 后覆盖前
```js
btn.onclick = func
btn.onclick = null // 删除事件绑定
```

#### 标准事件模型
`addEventListener(type, listener, useCapture)`

一次事件共有三个过程:
* 事件捕获阶段：事件从document一直向下传播到目标元素, 依次检查经过的节点是否绑定了事件监听函数，如果有则执行
* 事件处理阶段：事件到达目标元素, 触发目标元素的监听函数
* 事件冒泡阶段：事件从目标元素冒泡到document, 依次检查经过的节点是否绑定了事件监听函数，如果有则执行

优点: 
- 允许为一个事件添加多个监听器
- 可以选择捕获或者冒泡监听, 相比于 onXYZ 属性绑定来说更精细
- 它对任何事件都有效，而不仅仅是 HTML 或 SVG 元素

注意: 不要用匿名函数作为事件响应函数, 会导致无法解除监听

## JS 浮点数精度
JS中采用IEEE754标准, Number类型为64位的双精度浮点数:
* 符号位S：第 1 位是正负数符号位（sign），0代表正数，1代表负数
* 指数位E：中间的 11 位存储指数（exponent），2^11 -1 = 2047, 所以[0, 1022]表示负数, [1024, 2047]表示正数, 1023为中位数
* 尾数位M：最后的 52 位是尾数（mantissa），超出的部分自动进一舍零 **IEEE754规定，在计算机内部保存有效数字时，默认第一位总是1，所以舍去，只保留后面的部分**. 比如保存1.01，只存01，等读取的时候再把第一位1加上去, 所以52位有效数字实际可以存储53位

**另,有限的存储空间用来存储可能是无限小数的数,理论上是不可能保证完全精确的,而且无限小数我也不会算,例如0.1**
**公式**: `value = (-1)^S * 2^(E - 1023) * (1 + M)`
如: 4.5, 转二进制为100.1, 符号位0, 指数位E1025, 尾数位M001
3.5, 转二进制 11.1, 符号位0, 指数位E 1024, 尾数位11


JS存储浮点数需要先把十进制数转换为二进制的科学记数法的形式，因为存储时有位数限制（64位），并且某些十进制的浮点数在转换为二进制数时会出现无限循环，会造成二进制的舍入操作(0舍1入)，当再转换为十进制时就造成了计算误差

**JS的最大安全整数是(2^53)-1,最小是 -((2^53) - 1)**

常见的问题场景: 浮点数运算, 超大数值的运算/表示
处理方法:
* 三方库 Math.js BigDecimal.js等等 (一步到位. 但是将数字转为字符串重新实现计算逻辑, 性能较纯数字运算要差)
* 小数转换为整数再运算, 而后再转回小数 (明确运算场景才适合使用)
* toPrecision() 以指定的精度返回该数值对象的字符串表示
* 与Number.EPSILON进行对比(判断相等时使用)

## 函数式编程
- 代码简洁, 有利于单元测试, 没有副作用
- 性能比声明式编程稍差

无状态, 或者少状态, 返回新值, 它应该是一种思想, 在合适的场景用于更好的组织代码, 而不是无脑推崇, 数组的非变异方法就是比较好的例子, 例如forEach, map, reduce.


## 继承与对象
- 构造函数模式用于自定义实例属性
- 原型模式用于定义方法和共享的属性
而组合两者使用的**组合继承**，避免了原型链和借用构造函数的缺陷，并融合了他们的优点，是最常用的继承模式。
如 寄生组合式继承, 通过借用构造函数来继承属性，通过原型链的混成形式来继承方法
```js
function clonePrototype(Super,Suber){
   var prototype = Object.create(Super.prototype);
   prototype.constructor = Suber;
   Suber.prototype = prototype;
}

function Super(name){
  this.name = name
  this.like = ['sing','dance','rap','basketball']
}
Super.prototype.sayName=function(){
   console.log(this.name)
}

function Suber(name,age){
   Super.call(this,name)      //  继承属性
   this.age=age
}
clonePrototype(Super,Suber);
Suber.prototype.sayAge=function(){
  console.log(this.age)
}

var sub1 = new Suber('sss',45);
console.log(sub1.name);
sub1.sayName();
sub1.sayAge();

```

## 错误（error）
### 致命与非致命错误

|致命|非致命|
|:--------:|---------|
|错误影响了用户的主要操作|不影响用户的主要操作|
|导致应用无法继续运行|可以恢复|
|导致其他的连带错误|只影响页面中部分区域|
||重复相同操作可以将其消除的错误|

### 如何对待错误
- 只捕获已知该如何处理的错误
  - 捕获错误的目的是为了避免浏览器对错误的默认处理
  - 抛出错误的目的是为了提供**关于引发错误的**详细信息
 
### 需要关注的错误
1. 类型转换错误
使用**全等**而不是**相等**
1. 数据类型错误
typeof检测**基本类型**，而 instanceof检测**引用类型**(对象)
1. 通信错误
如AJAX，所有请求的**参数**应该用encodeURIComponent()进行编码后再追加到URL末尾

## 对象
### new 关键字
1. 创建一个空的简单 JavaScript 对象（即 {}）；
2. 为步骤 1 新创建的对象添加属性`__proto__`，将该属性链接至构造函数的原型对象；
3. 将步骤 1 新创建的对象作为 this 的上下文；
4. 如果该函数没有返回对象，则返回 this。

### 复制一个对象 Duplicating Objects

- 对于一个JSON安全（可以被序列化为JSON字符串并且可以根据该字符串解析出一个结构和值完全一样）的对象来说，可以：
  ```javascript
  // 此方法需要保证对象是JSON安全的，因此只适用于部分情况
  let newObj = JSON.parse( JSON.stringify( someObj ) );
  ```
- ES2015定义了Object.assign()来进行浅复制(对象只复制引用)

   `Object.assign(..)` 就是使用 `=` 操作符来赋值，所 以源对象属性的一些特性(比如 writable)不会被复制到目标对象。

### 属性描述符
1. writable
  
   为假，则无法修改值。严格模式报错
1. enumerable
   
   如果设置成 false，这个属性就不会出现在枚举中，虽然仍然可以正常访问它。相对地，设置成 true 就会让它出现在枚举中。
1. configurable
  
   为真，就可以使用 defineProperty(..) 方法来修改属性描述符。
   - 把 configurable 修改成 false 是单向操作，无法撤销!
   - 即便属性是 configurable:false，我们还是可以 把 writable 的状态由 true 改为 false，但是无法由 false 改为 true。

### 存在性
- in 
    ```js
    var myObject = {
    	a: 2
    }
    
    ("a" in myObject)				// true
    ("b" in myObject)				// false
    ```
    in 操作符检查的是某个属性名是否存在。`4 in [2, 4, 6]`的结果并不是你期待的True，因为`[2, 4, 6]`这个数组中包含的属性名是`0、1、2`，没有`4`。
- hasOwnProperty
    - 所有的普通对象都可以通过对于 Object.prototype 的委托来访问 hasOwnProperty(..)， 例如myObject.hasOwnProperty(a)
    - 但是，通过`Object.create(null)`来创建的对象调用会失败，可以`Object.prototype.hasOwnProperty.call(myObject,"a")`
    

### 遍历 迭代
如果定义了迭代行为，对象将是可迭代的，比如在for...of中循环的一些值。

#### 内置可迭代性
String，Array，TypedArray，Map 和 Set 都内置可迭代性，因为它们的原型对象都有一个 Symbol.iterator 方法。而其他类型（如Object）没有。

#### 用于数组的 map forEach filter reduce every some
- map forEach filter 都会遍历，但map调用后会有一个返回值(array)，forEach不会有返回值(console.log它会得到undefined)，filter会返回一个符合条件的数组
- `reduce`会让数组的 前项和后项 做某种运算，并计算最终值
- every(..) 会一直运行直到回调函数返回 false(或者“假”值)，some(..) 会一直运行直到回调函数返回 true(或者 “真”值)。some则只需其中一项符合条件。就是 与 或

#### for...of 与 for...in
- `for...in` 语句以原始插入顺序迭代对象的可枚举属性。即 会遍历从原型链上继承来的属性
- `for...of` 语句遍历可迭代对象定义要迭代的数据。它会寻找内置或者自定义的`@@iterator`对象并调用它的`next()`方法来遍历数据值。

###### 除非要遍历属性数量未知的对象，否则应该避免用`for...in`。例如数组，就应该避免用`for...in`
另外，对于用户定义的对象来说，结合`for..of`循环和自定义迭代器可以组成非常强大的对象操作工具。
```js
Object.prototype.objCustom = function() {}
Array.prototype.arrCustom = function() {}

let iterable = [3, 5, 7]
iterable.foo = 'hello'
iterable.push(666)

for (let i in iterable) {
  console.log(i) // 0, 1, 2, "foo", "arrCustom", "objCustom"
}

for (let i in iterable) {
  // hasOwnProperty() 返回一个布尔值，指示对象是否具有指定的属性作为自身（不继承）属性。
  if (iterable.hasOwnProperty(i)) {
    console.log(i) // 0, 1, 2, "foo"
  }
}

for (let i of iterable) {
  console.log(i) // 3, 5, 7
}

let randoms = {
	[Symbol.iterator]: function() {
		return {
			next: function() {
				return { value: Math.random() }
			}
		}
	}
}

let randoms_pool = [];
for (let n of randoms) {
	randoms_pool.push( n );

	// don't proceed unbounded! 防止无限运行
	if (randoms_pool.length === 100) break;
}
```

## ES6 数组
* Array.from() 将两类对象转为真正的数组：类数组对象(如nodeList)和可遍历（iterable）的对象（包括 ES6 新增的数据结构 Set 和 Map）
* Array.of()用于将一组值，转换为数组
```js
let a = Array.from('hello') // ['h', 'e', 'l', 'l', 'o']
```
* fill 填充 new Array(3).fill(7)
* keys()，values(),entries() 分别为遍历键名、遍历键的值，遍历对键值对
* flat() 扁平化, 非变异. [1, 2, [3, 4]].flat()

## ES6 对象
* Object.is() 严格判断两个值是否相等，与严格比较运算符（===）的行为基本一致，不同之处只有两个：一是+0不等于-0，二是NaN等于自身
* Object.assign() 浅复制
* Object.getOwnPropertyDescriptors()
* Object.setPrototypeOf()，Object.getPrototypeOf()
* Object.keys()，Object.values()，Object.entries()
* Object.fromEntries()

## Map 字典 & Set 集合
map类似对象, set类似数组, 用来存储唯一值
### Map
- Map对象保存键值对. 任何值(对象或者原始值) 都可以作为一个键或一个值.
- 键的比较是基于 "SameValueZero" 算法：NaN 是与 NaN 相等的（虽然 NaN !== NaN）, 剩下所有其它的值是根据`===`运算符的结果判断是否相等
- Map中的键值对是有序的, 即按插入的顺序遍历
- Map在涉及频繁增删键值对的场景下会比Obj有些性能优势
- Map与Array不同, length属性的值为0, size属性才能拿到map对象的成员数量

### Set 

## symbol
symbol 类型的值在属性赋值语句中被用作标识符，该属性（像这个 symbol 一样）是匿名的；且不可枚举。
- 因不可枚举，它不会在 “for( ... in ...)” 中作为成员出现，
- 因匿名的，不会出现在 “Object.getOwnPropertyNames()” 的返回数组里。
- 该属性可以通过创建时的原始 symbol 值访问到，或遍历 “Object.getOwnPropertySymbols()” 返回的数组


## ...
### 扩展语法 spread syntax
```js
// 复制数组
let a = [2, 3]
let b = [...a, 1, 0]
console.log(b) // 2,3,1,0

let arr1 = [0, 1, 2]
let arr2 = [3, 4, 5]
arr1 = [...arr1, ...arr2]

let arr1 = [0, 1, 2]
let arr2 = [3, 4, 5]
// Prepend all items from arr2 onto arr1
Array.prototype.unshift.apply(arr1, arr2) // arr1 is now [3, 4, 5, 0, 1, 2]
```
```js
// 将类数组对象转换为数组
let nodeList = document.querySelectorAll('div')
let array = [...nodeList]
```
对 object使用时，该对象必须时可遍历的
```js
// 伪数组对象
let iterableObj = {0: 'a', 1: 'b', length: 2, [Symbol.iterator]: Array.prototype[Symbol.iterator]}
console.log([...iterableObj]) // ["a", "b"]

// 浅复制、合并object
let obj1 = { foo: 'bar', x: 42 }
let obj2 = { foo: 'baz', y: 13 }

let clonedObj = { ...obj1 }
// Object { foo: "bar", x: 42 }

let mergedObj = { ...obj1, ...obj2 }
// Object { foo: "baz", x: 42, y: 13 }

let obj = {'key1': 'value1'}
let array = [...obj] // TypeError: obj is not iterable
```

### 剩余操作符 the rest operator
> 它的样子看起来和展开操作符一样，但是它是用于解构数组和对象。
在某种程度上，剩余元素和展开元素相反，展开元素会“展开”数组变成多个元素，剩余元素会收集多个元素和“压缩”成一个单一的元素。

**使用这种用法时，该元素必须是最后一个元素**
```js
let [a, ...b] = [1, 2, 3];
console.log(a); // 1
console.log(b); // [2, 3]

let [a, ...b,] = [1, 2, 3]
// SyntaxError: rest element may not have a trailing comma
```
```js
function fun1(...theArgs) {
  alert(theArgs.length)
}
 
fun1()  // 弹出 "0", 因为theArgs没有元素
fun1(5) // 弹出 "1", 因为theArgs只有一个元素
fun1(5, 6, 7) // 弹出 "3", 因为theArgs有三个元素

function multiply(multiplier, ...theArgs) {
  return theArgs.map(function (element) {
    return multiplier * element;
  })
}

let arr = multiply(2, 1, 2, 3)
console.log(arr)  // [2, 4, 6]
```
与arguments不同(arguments是类数组，并非真正的数组)，'剩余参数'可以使用任意的数组方法
```js
function sortRestArgs(...theArgs) {
  let sortedArgs = theArgs.sort()
  return sortedArgs
}
 
alert(sortRestArgs(5,3,7,1)) // 弹出 1,3,5,7
 
function sortArguments() {
  let sortedArgs = arguments.sort()
  return sortedArgs // 不会执行到这里
}
 
alert(sortArguments(5,3,7,1)) // 抛出TypeError异常:arguments.sort is not a function
```

## 作用域与闭包
JavaScript采用的是词法作用域(又叫静态作用域，变量被创建时就确定了，而非执行阶段确定的)，函数的作用域基于函数创建的位置
而引用《JavaScript权威指南》的回答就是：

    > JavaScript 函数的执行用到了作用域链，
    这个作用域链是在函数定义的时候创建的。
一般可以分成:
* 全局作用域
* 函数作用域
* 局部作用域

### 匿名函数
匿名函数书写起来简单快捷，但也存在缺点

- 在栈追踪中不会显示出有意义的函数名，使调试困难
- 省略了对代码 可读性/可理解性 很重要的函数名
- 没有函数名，引用自身时只能使用*已经过时*的 arguments.callee，这种方法不应该再被使用了，所以应该尽量使用具名函数，避免使用匿名函数

### 声明提前
- 函数声明和变量声明都会提升到作用域顶部，但是函数比变量**优先**；在后的函数声明还会覆盖前面的
- 没事就别作死。先声明再调用
  - 使用了eslint的，默认情况下这种写法会弹警告甚至错误，以至于项目根本跑不起来
```js
foo(); // 1

var foo;

function foo() {
    console.log( 1 );
}

foo = function() {
    console.log( 2 );
};
```
```js
// 在后声明者覆盖前者
foo(); // 3

function foo() {
    console.log( 1 );
}

var foo = function() {
    console.log( 2 );
};

function foo() {
    console.log( 3 );
}
```

在块内部声明的函数，会被提升到作用域顶部，例如

```js
foo(); // "b"

var a = true;
if (a) {
   function foo() { console.log( "a" ); }
}
else {
   function foo() { console.log( "b" ); }
}
```
- 因此，**尽可能避免**在块内声明函数

### IIFE 立即执行函数表达式

```js
// 最好使用具名函数的IIFE，例如

var a = 2;
(function IIFE(){
    var a = 3;
    console.log( a ); // 3
})();

console.log( a ); // 2


// 也可以将它当做函数来调用，可以传参数进去
var a = 2;

(function IIFE( global ){
    var a = 3;
    console.log( a ); // 3
    console.log( global.a ); // 2
})( window );

console.log( a ); // 2


// 甚至可以这样
var a = 2;
(function IIFE( def ){
    def( window );
})(function def( global ){
    var a = 3;
    console.log( a ); // 3
    console.log( global.a ); // 2
});
```

### 闭包 与 块作用域 与 循环
- ES5之前，只有全局作用域（全局变量）和函数作用域（局部变量），要实现块作用域，只能用IIFE；直到ES6(ES2015)中的 let 关键字出现.
- 闭包可以说是根据作用域书写代码是产生的自然结果

事实上，如果将函数作为值传递，闭包便应运而生了，比如如下面第3个例子将函数作为返回值
由于闭包会使得函数中的变量都被保存在内存中，内存消耗很大，所以不能滥用闭包

```js
// let出现之前，要用IIFE将每次迭代的作用域封起来
for (var i=1; i<=5; i++) {
    (function(){
        var j = i;
        setTimeout( function timer(){
            console.log( j );
        }, j*1000 );
    })();
}
// 或者这样
for (var i=1; i<=5; i++) {
    (function(j){
        setTimeout( function timer(){
            console.log( j );
        }, j*1000 );
    })( i );
}
// 又或者这样
for (var i=1; i<=5; i++) {
    setTimeout((function(x){
        return function(){
            console.log(x);
        };
    })(i),i*1000);
}
    
// 有了块级作用域 let 之后，可以这样
for (let i=1; i<=5; i++) {
    let j = i // yay, block-scope for closure!
    setTimeout( function timer(){
        console.log( j )
    }, j*1000 )
}

// 甚至
for (let i=1; i<=5; i++) {
    setTimeout( function timer(){
        console.log( i )
    }, i*1000 )
}
```

## 关键字 this
### 全局环境下

this指代全局对象，即window对象

### 在函数内部

#### 直接调用
直接调用，this指代 全局对象window；

在**严格模式**下，this的值为 undefined ；**但是**它也能设置成任意值

```js
function f1(){  return this;}
function f2(){  "use strict";  return this;}
console.log(f1() === window); // true
console.log(f2() === undefined); // true
```

#### 对象方法中的this
- 函数作为对象里的方法时，它的 this 是调用该函数的对象
- 原型链中的this

 如果该方法存在于一个对象的原型链上，那么this指向的是调用这个方法的对象，就像是这个方法存在于这个对象上一样

- getter 和 setter中的this

 作为getter或setter函数都会绑定 this 到 被设置属性或得到属性的 那个对象。

```js
let o = {prop: 37};
function independent() {
  return this.prop;
  }
  
o.f = independent;

console.log(o.f()); // logs 37

// 并且，this 的绑定只受 最靠近 的成员引用的影响
o.b = {
  g: independent,
  prop: 42
};
console.log(o.b.g()); // logs 42
```

```js
// 原型链中的this

let o = {
  f : function(){ 
    return this.a + this.b; 
  }
};

let p = Object.create(o);
p.a = 1;
p.b = 4;
console.log(p.f()); // 5
```

```js
// getter setter中的this
function modulus(){
  return Math.sqrt(this.re * this.re + this.im * this.im)
  }
let o = {
  re: 1,
  im: -1,
  get phase(){
    return Math.atan2(this.im, this.re);
  }
}
Object.defineProperty(o, 'modulus', {
  get: modulus,
  enumerable:true,
  configurable:true
  })
console.log(o.phase, o.modulus) // logs -0.78 1.4142
```

#### 构造函数中的this

- 当一个函数被作为一个构造函数来使用（使用new关键字），它的this与即将被创建的新对象绑定
- 如果手动设置返回其他的对象，是可以覆盖this的行为的；

  要注意的是，如果手动设置的返回值不是一个对象，则将返回this

```js
function C(){
  this.a = 37;
  }
let o = new C();
console.log(o.a); // logs 37

function C2(){
    this.a = 37;
    return {a:38};// 覆盖this的行为，即取消 与this绑定的 默认对象
    }
    o = new C2();
    console.log(o.a); // logs 38
```

#### call / apply / bind中的 this
- 如果传递的 this 值不是一个对象，JS 将会尝试使用内部 ToObject 操作将其转换为对象;

  例如，将原始值 7 或 'foo'作为this传递进去，会被通过new Number(7)被转换为对象，或者被通过new String('foo') 转化为对象

##### call apply bind
三者的作用都是用来改变函数的this的指向, **第一个参数**都是this要指向的对象，也就是想指定的作用域(上下文).

call分别接受若干个参数; apply第二个参数为数组/类数组; bind与call一致, 但返回一个函数, 需要手动执行`func.bind(obj, arg1)()`
```js
// 也可以这么用
const target = [1, 2]
Array.prototype.push.call(target, 3, 4)
console.log(target) // [ 1, 2, 3, 4 ]
Array.prototype.push.bind(target, 5, 6)()
console.log(target) // [ 1, 2, 3, 4, 5, 6 ]
Array.prototype.push.apply(target, [7, 8, 9])
console.log(target) // [ 1, 2, 3, 4, 5, 6, 7, 8, 9 ]
```
- [【bind用法】](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Function/bind)
- [【apply用法】](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Function/apply)
- [【call用法】](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Function/call)
  


###### 注意，如果将 null / undefined 传给call或apply或bind，此时this指代全局对象window(非严格模式)，或者是 null/ undefined本身(严格模式)

```js
function add(c, d){
  return this.a + this.b + c + d;
  }
let o = {a:1, b:3};
add.call(o, 5, 7); // 1 + 3 + 5 + 7 = 16
add.apply(o, [10, 20]); // 1 + 3 + 10 + 20 = 34

// bind
function f(){
  return this.a;
}

let g = f.bind({a:"azerty"});
console.log(g()); // azerty

let o = {a:37, f:f, g:g};
console.log(o.f(), o.g()); // 37, azerty

// 注意 attention
function bar() {
    console.log(Object.prototype.toString.call(this));
    console.log(this instanceof Object);
}
bar.call(7); // [object Number]
```

#### DOM 事件处理中的this
总是指向event.currentTarget，即绑定该事件的元素；随事件冒泡而改变。而event.target则不会变，它是直接触发事件的元素

```js
// 被调用时，将关联的元素变成蓝色
function bluify(e){
  console.log(this === e.currentTarget); // 总是 true

  // 当 currentTarget 和 target 是同一个对象是为 true
  console.log(this === e.target);        
  this.style.backgroundColor = '#A5D9F3';
}

// 获取文档中的所有元素的列表
let elements = document.getElementsByTagName('*');

// 将bluify作为元素的点击监听函数，当元素被点击时，就会变成蓝色
for(let i=0 ; i<elements.length; i++){
  elements[i].addEventListener('click', bluify, false);
}
```

#### 箭头函数中的 this
- 会捕获 其外层(可以是函数或者全局)作用域的 this 值，作为自己的 this 值；该this值根据外围函数被调用的方式决定，直接调用的话(在全局代码中)，this 便是全局对象 window
- 并且，如果用了闭包, 一旦捕获this，就再也**不会**被修改

```js
function foo(){
    // 返回一个箭头函数
    return (a)=> {
        // this 继承自 foo()
        console.log(this.a);
    }
}
let obj1 = {
    a:2
}
let obj2 = {
    a:3
}

let bar = foo.call(obj1)
let bar2 = foo.call(obj2) // 结果为2
```

```js
let obj = { 
  bar : function() {
        let x = ( () => this )
        return x
    }
}
         
let fn = obj.bar()
console.log(fn() === obj) // true

// 调用箭头函数后，this指向window，因为它从 bar 继承了this
let fn2 = obj.bar
console.log(fn2()() == window) // true
```

## 异步
### Promise
只能resolve(决议)出一个值/状态，即从`进行中pending`到`履行fulfilled`或`拒绝rejected`

#### Promise.resolve()
它可以接受任何thenable,将其解封为非thenable值。用它来过滤以获得可信任性毫无坏处。
```js
// 不够好的写法
foo(42)
.then( function(v) {
  console.log( v )
} )

// 这样写
Promise.resolve( foo( 42 ) )
.then( function(v) {
  console.log( v )
} )
```
#### 永远也不要依赖不同Promise间的回调次序和调度
```js
let p = (function() {
      return new Promise((resolve, reject) => {
        // 如果传递给resolve 的是一个真正的Promise或者thenable，这个值会被 递归展开 ，并且要构造的Promise会采用其最终决议值/状态
        resolve('success')
      })
    })()
    // 12a3cb 互换两端代码的位置则为 a12cb3
    p.then(function() {
      p.then(function() {
        console.log('3')
      })
      console.log('1')
    })
    p.then(function() {
      console.log('2')
    })
    .catch(error => {
      // 应该要有错误处理
        alert(error)
    })

    p.then(function() {
      p.then(function() {
        console.log('C')
      })
      console.log('A')
    }).then(function() {
      console.log('B')
    })
```
```js
// 输出ab而不是ba。
let p3 = new Promise(function(resolve, reject) {
      resolve('B')
    })
let p1 = new Promise(function(resolve, reject) {
      resolve(p3)
    })
let p2 = new Promise(function(resolve, reject) {
      resolve('A')
    })
p1.then(function(v) {
      console.log(v)
    })
p2.then(function(v) {
      console.log(v)
    })
```

```js
        // 23541
        setTimeout(function () {
            console.log(1)
        }, 0)
        let a = new Promise(function (resolve) {
            console.log(2)
            for (var i = 0; i < 100; i++) {
                if (i == 99 && resolve) {
                    resolve()
                }
            }
            console.log(3)
        }).then(function () {
            console.log(4)
        })
        console.log(5)
```
### async/await
事实上就是Generator 函数的语法糖
```js
// 2112
function getResult(value, time){
    return new Promise((resolve)=>{
        setTimeout(()=>{
            console.log(value);
            resolve();
        }, time);
    });
}
(async () => {
    const a = getResult(1, 300);
    const b = getResult(2, 200);
    await a;
    await b;
})();
(async () => {
    await getResult(1, 300);
    await getResult(2, 200);
})();
```

### 事件循环 Event Loop
JavaScript引擎负责解析，执行JavaScript代码，但它并不能单独运行，通常都得有一个宿主环境，如浏览器或Node服务器，前文说到的单线程是指在这些宿主环境创建单一线程，提供一种机制，调用JavaScript引擎完成多个JavaScript代码块的调度，执行（是的，JavaScript代码都是按块执行的），这种机制就称为事件循环

###### 这里的事件与DOM事件不要混淆，可以说这里的事件包括DOM事件，所有异步操作都是一个事件，诸如ajax请求就可以看作一个request请求事件

### 几个概念
- 任务很好理解，JavaScript代码执行就是在完成任务，所谓任务就是一个函数或一个代码块
    + 同步任务是连续的，阻塞的
    + 异步任务则是不连续，非阻塞的, 当我们谈及执行异步任务时，通常指执行其回调函数
- 执行栈(execution context stack)，也可以叫执行上下文栈：JavaScript执行栈，顾名思义，是由执行上下文组成，当函数调用时，创建并插入一个执行上下文，通常称为执行栈帧（frame），存储着函数参数和局部变量，当该函数执行结束时，弹出该执行栈帧
    + 由于所有的代码都是在全局上下文执行，所以执行栈顶总是全局上下文就很容易理解，直到所有代码执行完毕，全局上下文退出执行栈，栈清空了；即全局上下文是第一个入栈，最后一个出栈 
- 任务队列(task queue)，也叫消息队列(message queue)：存储待处理消息及对应的回调函数或事件处理程序. `Event Loop`会**优先处理**微任务队列, 然后再处理宏任务队列
    + 微任务(micro task), 例如Promise.then 和 MutaionObserver
    + 宏任务(macro task), 例如setInterval/setTimeout

## 高性能JavaScript
### 组织脚本
HTTP请求会带来额外性能开销，减少页面中外链脚本文件的数量能改善性能
### 无阻塞脚本
先加载loder.js文件，再紧跟着在第二个script标签里使用该文件里的初始化方法加载其余代码
#### 延迟 defer属性
带defer属性的脚本意指该脚本不会改变DOM，因此代码能安全低延迟执行。下载过程中不会阻塞浏览器其他进程。直到DOM加载完成(onload事件触发)之前都不糊被执行
#### 动态元素脚本
即新建script标签，声明type&src属性并将节点插入文档中。此方法不会阻塞页面其他进程，可以放到head标签内。
#### XHR脚本注入
因同源策略限制，文件无法从CDN下载，因此大型web应用不会采用此法。

### 数据存取
#### 标识符解析
若某跨作用域的值在函数中被引用了一次以上，最好把它存到局部变量里。例如DOM节点。
#### 改变作用域链
- with会改变作用域链，因此最好不用with
- try-catch中的catch也会影响作用于链，因此尽量少用。如果经常会触发catch，那么证明代码有问题，应及早修复。不少书籍推荐仅捕获知道如何处理的错误，就是这个原因。不知道该如何处理的错误应抛出，而非捕获。
- eval也应少用。动态作用域。
- 嵌套的成员对象会明显影响性能。即.操作符和方括号操作符，越少越好。属性和方法在原型链中的位置越深，访问它的速度越慢。

### DOM编程
#### HTML集合
集合是包含了DOM节点引用的类数组对象，例如document.getElementById()的返回值。
对于集合，如果需要多次访问，应用一个局部变量缓存此成员，并在循环的外部记录下其length

#### 重排何时发生
- 增删可见的DOM元素
- 元素位置改变
- 元素尺寸改变
- 内容改变。例:文本改变或者图片被另一张不同尺寸的图片替代
- 浏览器窗口尺寸改变
- 页面渲染器初始化
- 获取布局信息的操作也会触发重排，例如：clientTop scrollTop offsetLeft 等等

#### 为尽量减少重排，应降低DOM操作次数
步骤为：

1. 使元素脱离文档流
1. 对其应用多重修改
1. 将其带回文档流

##### 使DOM节点脱离文档流的方法
- 隐藏元素，应用修改，重新显示
- 在文档流外生成节点，并处理完其内容，最后将其插入文档流
- 将原始元素复制到一个脱离文档流的节点中形成副本，修改其副本，最后用副本替换原节点

推荐第2种方法

### 条件语句
1. 当判断条件较少时，`if-else`更易读，条件多时考虑`switch`
1. 事实证明，大多数情况下，`switch`比`if-else`速度快
1. 优化`if-else`，把最可能出现的条件放在前面(性能优先)，或者错误先行(阅读性优先)
1. 查找表。--> 完全抛弃条件判断语句，把这个过程变成数组项查询或者对象成员查询

### 递归与迭代
浏览器的调用栈大小限制了递归算法在js中的应用。栈溢出会导致其他代码中断运行。如果遇到栈溢出，可以将方法改为迭代算法，或者使用`Memoizatino`避免重复计算。

### 尾调用优化 TCO tail call optimization
```js
function foo(x) {
  return x;
}

function bar(y) {
  return foo( y + 1 );	// tail call
}

function baz() {
  return 1 + bar( 40 );	// not tail call
}
```
尾调用优化是ES6要求的一种优化方法。它允许一个函数在结尾处调用另一个函数来执行而不需要额外资源。这意味着，对递归算法来说，引擎不再需要限制栈深度。

### web workers

## 对于jquery, 不应过度依赖`$`标识符
```js
(function($){
    // 在此书写jq代码
})(jQuery);
```

## web 攻击
#### XSS (Cross Site Scripting) 跨站脚本攻击
对用户的输入内容进行转义

#### CSRF（Cross-site request forgery）跨站请求伪造
* 阻止不明域名的访问
    * 同源检测. HTTP 请求头的 origin 和 referer
    * Samesite Cookie. cookie 有个SameSite属性, 可以标记cookie在发送何种请求时被携带
* 提交时要求附加本域才能获取的信息
    * CSRF Token. 在前端发起的请求中携带token用于识别正常请求
    * 双重Cookie验证. 本站发起请求时, 在请求内容中带上cookie, 服务端段判断如果没有该cookie则判定请求来自恶意网站
#### SQL注入攻击.
过滤和转义特殊字符


