# Vue & React
## 说说你对vue的理解
#### 核心特性
###### 数据驱动（MVVM)
* Model：模型层,负责处理业务逻辑以及和服务器端进行交互
* View：视图层：负责将数据模型转化为UI展示出来,可以简单的理解为HTML页面
* ViewModel：视图模型层,用来连接Model和View,是Model和View之间的通信桥梁

###### 指令
带有 v- 前缀的特殊属性作用：当表达式的值改变时,将其产生的连带影响,响应式地作用于 DOM
* 条件渲染指令 v-if
* 列表渲染指令v-for
* 属性绑定指令v-bind
* 事件绑定指令v-on
* 双向数据绑定指令v-model

## 为什么说vue是声明式渲染
- 界面能根据初始数据做初始渲染， 不需要手动操作DOM来显示;
- 更新界面时，只需要更新数据， 不用手动操作DOM来更新界面

## vue的响应式原理 - vue的双向数据绑定
#### 响应式原理
- Vue2.x通过Object.defineProperty() 劫持属性的`getter`和`setter`实现的. 访问/赋值的时候会被拦截到, 然后通知相应的依赖更新
- 而Vue3.x是借助Proxy实现的(ES2015实现, vue3 不支持IE)

#### Object.defineProperty vue2
* 检测不到对象属性的添加、删除. 解决: Object.assign、Vue.set/$set
* 数组API方法无法监听到. vue2之所以能处理push pop等7各方法, 是因为对这几个方法进行重写劫持了, 效果不变的情况下, 调用会通触发依赖通知进行更新. 另外通过下标直接赋值的操作在vue2中也无法响应性更新, defineProperty确实有这个能力, 但是vue2中没有处理. 18年7月有issue提问过, 作者的回复是性能开销和体验不成正比.
* 需要对每个属性进行遍历监听,如果嵌套对象,需要深层监听,造成性能问题

#### proxy
* 能规避 Oject.defineProperty的缺陷
* 无法兼容所有浏览器,无法 polyfill
* Proxy 作为新标准，长远来看，JS引擎会继续优化 Proxy，但 getter 和 setter 基本不会再有针对性优化

#### 双向数据绑定
通常指v-model指令, 实际上是个语法糖:
* 文本类型的 `<input>` 和 `<textarea>` 元素会绑定 value 属性 并侦听 input 事件；
* `<input type="checkbox">` 和 `<input type="radio">` 单选框 和 多选框 会绑定 checked 属性 并侦听 change 事件；
* `<select>` 下拉框会绑定 value 属性 并侦听 change 事件。

## v-show和v-if
都可以用来控制元素在页面上的显示/隐藏. 
v-show 控制 css 的 display:none, v-if 操作DOM将元素节点增加/删除

## v-if v-for 优先级
vue 2.* v-for 优先. 导致每循环一次就会去v-if一次，而v-if是通过创建和销毁dom元素来控制元素的显示与隐藏，所以就会不停的去创建和销毁元素节点，性能下降
vue 3.* v-if 优先
早期两个指令用在同一个元素节点, 会导致eslint报错. 当然, 需要对列表过滤是常见业务场景, 可以用computed 计算属性解决

## spa mpa 单页面应用 多页面应用
||单页面应用（SPA）|多页面应用（MPA）|
|---|---|---|
组成|	一个主页面+多个页面片段	|多个主页面
刷新方式|	局部刷新|	整页刷新
url模式	| hash模式|	历史模式
SEO	|差 需以SSR方式改善|	良好
数据传递 | 容易	| 通过url、cookie、localStorage等传递
页面切换	| 速度快 |	切换加载资源,速度慢

## 首屏加载慢 按需加载
- 动态加载路由 `component: () => import('./components/custom.vue')` 这样, 其实默认情况下都是这么写的...
- ui框架按需引入 而不是全量引入
- 图片资源压缩
- GZip 压缩
- SSR 服务端渲染. 但一般不会用来处理首屏问题, 这会增加服务器压力

## 给对象增加属性, 界面不刷新
* 添加少量的新属性,可以 Vue.set() / this.$set
* 添加大量的新属性,可以Object.assign()创建新对象

## 组件 和 插件
个人理解:
- 组件 Component 是项目业务的封装
- 插件 Plugin 是vue的一个能力扩展, 或者说是添加全局范围的工具代码, 例如 对项目关键文案进行国际化

## 组件间通信
- props 事件emit 回调
- ref 调用子组件的实例取属性值
- EventBus
- 祖先传递数据给子孙 $attrs 与 $listeners, provide 与 inject
- vuex
- pinia. 官方推荐, 比Vuex更简洁的 API,更少的规范,Composition-API 组合式API 风格,最重要的是,在与 ts 一起使用时具有可靠的类型推断支持。

个人观点是 父子组件用 props  与 $emit处理, 其他一律 vuex / pinia, 整那么多华丽胡哨的, 给日常维护平添心智负担, 还不如统一放置和处理

## slot 插槽
* 默认插槽
* 具名插槽
* 作用域插槽. 子组件在作用域上绑定属性来将子组件的信息传给父组件使用,这些属性会被挂在父组件v-slot接受的对象上

用于复用组件或者是对功能/界面进行定制

## keep-alive
某些情况下不想让页面重新加载, 可以使用keep-alive缓存页面, 常见的是列表页面.
事实上不用也行, 100个公司有99个都遇不到查列表的性能瓶颈, 属于那种可以但是没必要的操作.

## 修饰符
* .stop：阻止事件冒泡
* .native：绑定原生事件
* .once：事件只执行一次
* .self：将事件绑定在自身身上,相当于阻止事件冒泡
* .prevent：阻止默认事件
* .caption：用于事件捕获
* .once：只触发一次
* .keyCode：监听特定键盘按下
* .right：右键

## 指令
常见的业务场景是 复制 指令, 2.0版本的钩子跟3.0的不同

写过一个 页面滚动时将导航tab置顶的指令, 事实上还是强业务关联的;

只有当所需功能只能通过直接的 DOM 操作来实现时,才应该使用自定义指令。很多时候其实是属于 `可以但没必要`, 其他情况下应该尽可能地使用 v-bind 这样的内置指令来声明式地使用模板,这样更高效,也对服务端渲染更友好。

## computed watch 区别
- wath 没有缓存. 在数据变化时执行异步或开销较大的操作时,应该使用 watch
- computed 有缓存. 需要进行数值计算,并且依赖于其它数据时,应该使用 computed

## computed methods 区别.
- computed 有缓存, method没有
- computed是响应式的, methods并非响应式
- computed不支持异步,当computed内有异步操作时无效,无法监听数据的变化
- computed中的成员可以只定义一个函数作为只读属性,也可以定义get/set变成可读属性,这点是methods的成员做不到的

## filter
过滤器. 不改变原数据, 只是将数据做一个转换用于展示. 

vue 3 版本已废弃掉这个功能, 其实可以用methods替代 或者是 通过计算属性对数据进行处理输出.

官方的解释是: 需要一个自定义语法来 打破 须状插槽(双大括号)内 只是javascript表达式 的假设, 既有学习成本, 也有实现成本.

## mixin
用于提取公用逻辑, 对于减少重复代码和build体积有积极作用. vue 3建议不再使用这个特性, 提出了`组合式函数`这个概念; 跟mixin和react的hook很像

但同时也有着非常糟糕的副作用, 就是追踪和调试困难, 尤其是全局mixin, 会带来额外的心智负担: 业务足够复杂的情况下, 经常会出现 一个变量/函数无法找到对应定义位置、或者是业务组件出现了跟mixin中同名函数 的场景

## Vue template 到 render 的过程
调用parse方法将template转化为ast（抽象语法树, abstract syntax tree）
对静态节点做优化。如果为静态节点，他们生成的DOM永远不会改变，这对运行时模板更新起到了极大的优化作用。
生成渲染函数. 渲染的返回值是VNode，VNode是Vue的虚拟DOM节点，里面有（标签名，子节点，文本等等）

## 虚拟dom
#### 前提
首先要确定, DOM操作会让文档树变化, 导致浏览器的重绘和重排

#### jQuery时代
传统的前端开发, 前端更新页面时, 一些常见的DOM操作约束有:
- 避免在循环中操作DOM
- 把目标元素脱离页面流, 再对其应用多重修改, 最后将其重新插入页面流.
- 短期内可能对同一元素节点反复修改时, 进行节流/定时操作
...
研究如何操作DOM更高效, 很可能到最后就是重新发明了 虚拟DOM

#### 描述
用 JS 对象记录节点名、属性, 模拟真实 DOM 树, 对真实 DOM 进行抽象
diff 算法 — 比较两棵虚拟 DOM 树的差异, 计算最小更新量达成目标
patch 算法 — 将两个虚拟 DOM 对象的差异应用到真正的 DOM 树

虚拟DOM的快, 是基于一个前提条件, 大部分人写出的代码, 并不是以最优的方式操作真实DOM. 
有针对性优化的情况下, 直接操作真实DOM更快, 但是会付出更多的开发成本, 维护起来更费劲
而虚拟DOM使用JS来计算最小更新量, 根据这个结果来进行真实DOM操作, 能把DOM操作消耗的下限拉高, 所以体现出虚拟DOM的快.

#### diff算法采用同级比较。
1. tag 标签不一致直接新节点替换旧节点。
1. tag 标签一样。
先替换属性
对比子元素
  - 新老都有子元素，采用双指针方式进行对比
sameVnode 判断tag和key完全相同为同一节点，进行节点复用
     头和头相等对比
     尾和尾相等对比
     头和尾相等对比
  - sameVnode 的时候传入两个新老子节点patch(oldChild,newChild)
  - 乱序情况 -- 上面的都不符合，先遍历旧子节点数组形成 key值映射的map对象。
    然后根据新子节点数组循环 按照key值和位置关系移动以及新增节点 最后删除多余的旧子节点 如果移动旧节点同样需要patch(oldChild,newChild)
  - 新的有子元素，老的没有子元素。-- 直接将子元素虚拟节点转化成真实节点插入即可。
  - 新的没有子元素，老的有子元素。 -- 直接清空 innerHtml
1. 无 tag 标签 -- 文本节点直接比较内容是否一致


## 如何处理vue项目中的错误
个人认为, 全局错误处理和生命周期处理, 只能处理通用的, 但出错的通常是不会这么‘通用’, 没有太多共同点, 所以还是在各个可能出现错误的业务代码附近进行捕获处理, 例如 promise/async 的catch, 或者try catch.
反问一句, 你们公司在前端应用出错后, 有通过http发送错误信息记录回服务器吗? 没有的话, 想那么多破事干嘛, 处理axios的接口错误和请求数据错误就好了.
#### 接口出错
可以通过axios的拦截器(interceptor)对请求响应进行拦截, 当然需要先和后端约定接口的格式, 通过 业务代号code 进行判断. (区别于http code)

#### errorCaptured 生命周期钩子
errorCaptured是 2.5.0 新增的一个生命钩子函数,当捕获到一个来自子孙组件的错误时被调用

#### 全局设置错误处理
errorHandler指定组件的渲染和观察期间未捕获错误的处理函数。这个处理函数被调用时,可获取错误信息和 Vue 实例
```js
Vue.config.errorHandler = function (err, vm, info) {
  // handle error
  // `info` 是 Vue 特定的错误信息,比如错误所在的生命周期钩子
  // 只在 2.2.0+ 可用, 且各版本的实现程度皆有不同
}
```

#### nextTick
使用场景: 获取 数据更新后的 DOM
vue中变更数据之后, DOM并不是立即更新的, 而是缓存在一个队列中, 在下一个 帧/tick 再执行, 确保每个组件无论发生多少状态改变，都仅执行一次更新(这是官方文档写的)。
实现机制为: 能力检测, 即判断运行环境是否支持微任务, 不支持则使用宏任务, 然后是根据能力检测以不同方式执行回调队列, 类似一个降级回退方案
Vue2.5+ 降级方案（由上至下）：

1. Promise（需要 ES6 兼容）
2. MutationObserver（iOS9.3.3+ 版本存在问题/IE11 不可靠等兼容问题）
3. setImmediate（只有 IE 和 Node.js 支持）
4. setTimeout（至少有 4ms 延迟,兜底方案）

在 Vue3.x 中已经 nextTick 放弃兼容,直接使用 Promise.resolve().then()

#### Vue 中的 computed 和 watch 的区别在哪里
1. watch擅长处理的场景：一个数据影响多个数据
2. computed擅长处理的场景：一个数据受多个数据影响

- 功能上：computed是计算属性,也就是依赖其它的属性计算所得出最后的值。watch是去监听一个值的变化,然后执行相对应的函数
- 使用上：computed中的函数必须要用return返回；watch的回调里面会传入监听属性的新旧值,通过这两个值可以做一些特定的操作,不是必须要用return
- 性能上：computed中的函数所依赖的属性没有发生变化,那么调用当前的函数的时候会从缓存中读取,而watch在每次监听的值发生变化的时候都会执行回调
- 场景上：computed：当一个属性受多个属性影响的时候,例子：购物车商品结算；watch：当一条数据影响多条数据的时候,例子：搜索框

#### vue中为何不能在子组件中直接修改父组件传递进来的props
数据传递是单项数据流, 改了可能会造成数据异常. 具体表现是 改基本数据类型时dev tool 报错, 改引用类型的时候应该不会直接报错, 但会影响到其他用到该prop数据的兄弟组件

## 父子组件的生命周期顺序
- 加载渲染过程：父beforeCreate->父created->父beforeMount->子beforeCreate->子created->子beforeMount->子mounted->父mounted. 到breforeMount为止从父到子, mounted则是从子到父.
- 子组件更新过程：父beforeUpdate->子beforeUpdate->子updated->父updated
- 销毁过程：父beforeDestroy->子beforeDestroy->子destroyed->父destroyed


## css 样式 属性 传递
绑定到子组件上面的样式 或者 class上带的样式, 如果样式属性本身是可继承的, 会被传递到后代组件. 参考CSS的[继承](https://developer.mozilla.org/zh-CN/docs/Web/CSS/inheritance).

## vue router
### `$route  $router` 区别
- $route：当前激活的路由的信息对象。每个对象都是局部的,可以获取当前路由的 path, name, params, query 等属性。
- $router: 全局的 router 实例, 有push()、replace()等方法

### 都有哪些钩子/ 导航守卫
- 全局导航钩子. beforeEach、afterEach、beforeResolve
- 组件内的. beforeRouteEnter、beforeRouteUpdate、beforeRouteLeave
- 路由独享的. 可以在路由配置里面定义.

### 完整的导航解析流程 [link](https://router.vuejs.org/zh/guide/advanced/navigation-guards.html#%E5%AE%8C%E6%95%B4%E7%9A%84%E5%AF%BC%E8%88%AA%E8%A7%A3%E6%9E%90%E6%B5%81%E7%A8%8B)
1. 导航被触发。
1. 在失活的组件里调用 beforeRouteLeave 守卫。
1. 调用全局的 beforeEach 守卫。
1. 在重用的组件里调用 beforeRouteUpdate 守卫(2.2+)。
1. 在路由配置里调用 beforeEnter。
1. 解析异步路由组件。
1. 在被激活的组件里调用 beforeRouteEnter。
1. 调用全局的 beforeResolve 守卫(2.5+)。
1. 导航被确认。
1. 调用全局的 afterEach 钩子。
1. 触发 DOM 更新。
1. 调用 beforeRouteEnter 守卫中传给 next 的回调函数，创建好的组件实例会作为回调函数的参数传入。

### 路由跳转方式
- 声明式（标签跳转）
- 编程式（ js跳转）

## 如果让你实现一个基本的双向数据绑定，那你是什么思路呢？

## 谈谈对vue生命周期的理解?

## 不使用构建环境, 直接用js引入vue
这种情况可能会在页面上闪烁显示`{{}}` ,用于隐藏尚未完成编译的 DOM 模板. 解决方案为v-cloak指令
```html
<div v-cloak>
  {{ message }}
</div>
[v-cloak] {
  display: none;
}
```

## Vue Loader 是一个 webpack 的 loader，它允许你以一种名为单文件组件 (SFCs)的格式编写 Vue 组件：

## vue3 显著提升
#### 体积
Tree shaking 和 按需引入, 让项目的构建体积有明显的减小

#### 性能
性能方面, 也许是有提升了, 但是前端不是核心框架就行了, 除非是全手写样式的项目. element-plus ui框架本身的不成熟, 给我个人的直接反馈就是, 总体比上一代更慢, 甚至出现过打开dev tool 卡死的情况

#### 组合式API Composition API
代码的组织方式有了比较大的变化, 很大程度上缓解了vue2 选项式API在业务量大、新增/修改功能时需要上下跳转的问题.
