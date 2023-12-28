# 一些踩坑与记录
只是一些编程时的随手记录, 部分内容可能沉没在历史长河里了, 无序、甚至是乱序的


## element-ui相邻的同类组, 使用 v-if v-else 来控制显隐, 会被渲染成单个组件(DOM结构), 切换绑定值时, 重新渲染的是内部的内容, 而不是增减一个对应的组件DOM
>https://cn.vuejs.org/v2/guide/conditional.html#v-if-vs-v-show
>v-if 是“真正”的条件渲染，因为它会确保在切换过程中条件块内的事件监听器和子组件适当地被销毁和重建。

常用到的适用组件(仅测了常用的, 包括但不限于): 
- el-button
- el-tag
- i
- el-badge
 
例如:

```html
<!-- **.vue -->
<el-button type="primary"
           v-if="visible"
           @click="onBtnClick">主要按钮</el-button>
<el-button type="success" v-else>成功按钮</el-button>

<!-- 结果 html会被渲染成这样, 控制值变化时, 
只会变化这个button的属性和内部内容, 而不是移除此节点再渲染出另一个button -->
<button data-v-0891332e=""
        type="button"
        class="el-button el-button--success">
<!----><!----><span>成功按钮</span></button>

<button data-v-0891332e=""
        type="button"
        class="el-button el-button--primary">
        <!----><!----><span>主要按钮</span></button>
```

##### 经测试, 部分情况下 (本地npm run dev无法复现, 部署到线上之后才会出现), `button A`上监听的click事件, 点击`button B`也会触发该事件响应方法, 即切换过程中, 事件监听没有被正确销毁
与官方文档的说明不符, 应为bug, 具体触发条件未明确

##### 两种解决思路
1. 需要相邻使用多个相同组件并控制显隐的情况, 使用v-show控制, 而不是v-if v-else (不推荐)
2. 事件响应方法的头部, 对相应的变量做判断处理, 不符则return, 不再继续执行. (虽繁琐, 但一定程度上也提高了程序逻辑的严谨程度)

## vue自定义指令
指令的bind inserted钩子的执行均在页面(使用指令的组件或者其父组件)的mounted之前. 所以依赖DOM操作的逻辑在这两个钩子内最好做一些谨慎的判断或者降级, 再不济也要写异步操作

## webpack中使用全局引入SCSS变量, 而无需每次使用前import
其实全局样式在main.js中引入一次也能用了, 能正常build. 但是开发过程中会报错, 提示无此变量
```js
// vue.config.js CLI3.0以上版本的模版
module.exports = {
  css: {
    sourceMap: true,
    loaderOptions: {
      sass: {
        data: '@import "@/style/globalImport.scss";',
      },
    },
  },
}

// CLI3.0以下需要魔改`src/build/utils.js`的`generateLoaders`方法. 本质上就是配置sass-loader而已
```

## vue事件响应自定义传参
vue有特殊变量`$event`用于传递原始参数

例如在内联语句处理器中访问原始的 DOM 事件, 可以这样写. [参见链接](https://vuejs.org/v2/guide/events.html#Methods-in-Inline-Handlers)

```vue
<button v-on:click="warn('Form cannot be submitted yet.', $event)">
  Submit
</button>
```

```vue
// iView
<Select @on-change="v => { onChange(index, v) }">abcde</Select>
<Select @on-change="onChange(index, $event)">abcde</Select>

```

## SEO
内容、关键字优化,让搜索引擎明白网站是做什么的
在网站上合理设置Robot.txt文件
## index 数字 转换
- 用`String.fromCharCode()`可以返回使用指定的Unicode值序列创建的字符串, 例如把阿拉伯数字转换成字母(问答的答案符号)
- 如果要将数字转换成中文, 可以考虑用[nzh](https://blog.whyoop.com/nzh/docs/#/)

## vuex
使用vuex可以在各组件之间共享数据和状态, 有必要持续存储的话甚至可以写入Local Storage /Cookie
- 能有效减少跟服务器之间的不必要的通信. 其实作用就跟Storage差不多
- 但是有效期只到刷新/关闭页面为止
- 只使用mutation和action来简介更改状态, 同时可以使用getter对数据进行过滤/处理

### namespaced 命名空间
启用之后, 除了`state`之外, `getters` / `actions` / `mutations`都会被加上前缀, map时的目标变为`module名/balabala`
```js
...mapGetters(getter1: 'moduleName/getter1')
...mapMutations('moduleName', ['mutationName', 'more'])
...mapActions('moduleName', { rename: 'actionName' }) // 可根据需要重命名
```
### 一般情况下, mutation进行同步操作, actions内可进行异步操作
在`module.js`内import API, 可以直接在`actions`里调用接口获取数据, commit mutation存储到`state`. 单文件组件内可能需要watch对应的属性进行 取值/操作

### build项目时eslint报错

在 computed、methods 里的 mapState mapMutations 等四个方法调用时，在`build`项目的时候 eslint 会不停报错，但实际上项目也能跑起来，可以考虑在调用之前加了句`// eslint-disable-next-line`

## vue-router 带查询跳转
- 可以直接在`router.beforeEach()`里实现. 多个query需要遍历`from.query`属性, 再追加给`to.query`
- 也可以对router-link或者相应元素控制导航. 可参见vue-router的[编程式导航](https://router.vuejs.org/zh/guide/essentials/navigation.html)

###### 注: 下面这种写法只针对某个特定的query, 让该query能一直被URL携带(只能关闭窗口重新打开无query的页面, 在地址栏手动去除query也没用, 此时会被当作from有query、to无query, 会自动携带该query到to). 如无此需求, 最好在相应页面跳转点击事件的元素/router-link的逻辑里处理携带query问题
```js
const router = new Router()
router.beforeEach((to, from, next) => {
  if (from.query.queryA!=undefined && to.query.queryA==undefined) {
    to.query.queryA = from.query.queryA // 直接改query不会影响URL, 只能用next() 更改即将跳转的URL
    let queryStr = ''
    if (/\?/.test(to.fullPath)) {
      let temp = []
      for (const key in to.query) {
        temp.push(`${key}=${to.query[key]}`)
      }
      temp.push(`from=${from.query.from}`)
      queryStr = temp.join('&')
    } else {
      queryStr = `from=${from.query.from}`
    }
    next(`${to.path}?${queryStr}`) // fullPath为只读属性
  } else {
    next()
  }
})
```

## h5 调起 App

```js
const ua = navigator.userAgent.toLowerCase()

if (/iphone/.test(ua)) {
  if (/micromessenger|qq\//.test(ua)) {
    // 打开应用宝
  } else if (/weibo/.test(ua)) {
    alert('请点击右上角按钮, 在浏览器中打开本页面')
  } else {
    openApp()
  }
} else if (/android/.test(ua)) {
  if (/micromessenger|weibo/.test(ua)) {
    // 打开应用宝
  } else {
    openApp()
  }
} else {
  // 打开应用宝
}
```
```js
function openApp() {
  // scheme url
  window.location.href = 'app://'

  let inter = null
  let status = false
  let count = 0

  inter = window.setInterval(function() {
    count++
    status = document.hidden || document.webkitHidden

    if (status || count > 40) {
      if (!status) {
        // console.log('打开app失败， 打开应用宝')
      }
      clearInterval(inter)
    }
  }, 50)
}
```

## 相同component相同path不同参数(id)时页面不刷新
vue 在$router.push()时，如果 push 前后都匹配到同一个组件(id 不同)，页面不会自动刷新。
官方提供两个思路: 
1. 监视route并做出响应
2. 给给`router-view`绑定一个唯一的`key`

```vue
<router-view :key="uniqueKey" />
// ...
computed() {
  uniqueKey() {
    return this.$route.name ? this.$route.name + Date.now() : this.$route.path + Date.now()
  }
}
```
#### 我觉得可以有第三种方法, 带参跳到的redirect页面, 然后马上跳回目标页

## 相同component不同path
例如文章编辑页面, 也可以用与新建文章, 它们对应的应当是同一个组件
可以在router的`meta`属性里添加响应的值用于判断

## 本地调试代理

用`http-proxy-middleware`配置本地调试代理。

前段时间公司服务器配置做了调整，http 自动跳 https 了，前端项目调试会有跨域等各种毛病。

_如果 api 是 http 的还好，基本不用配，直接写`axios.default.baseURL`就行了_

```js
// changeOrigin 是重点
// https://www.abc.com/def/api/getName.do
// config.js
proxyTable: {
    '/def': {
        target: 'https://www.abc.com/',
        changeOrigin: true
    }
}

// axios

axios.default.baseURL = '/def'

axios.post('getName.do', {})
```

## localStorage cookie

```js
localStorage.getItem('key')
localStorage.setItem('key', value)
localStorage.removedItem('key')
localStorage.clear()
// 可以把object处理一下再存
localStorage.setItem('user', JSON.stringify({ name: 'wu67', theme: 'red' }))
```

相比 localStorage， cookie 的操作就麻烦了一点，前者只有 key value，后者有 name value deadline(Expries) domain path secure 等，并且是拼成字符串赋值的。所以还是写几个函数，每个 cookie 只存一个值比较方便

```js
// 只是勉强能用，未做兼容处理
export default {
  get(name) {
    let cookie = document.cookie.split(';')

    for (let i = 0; i < cookie.length; i++) {
      let temp = cookie[i].trim().split('=')
      if (temp[0] === decodeURIComponent(name)) {
        return temp[1]
      }
    }
    return void 0
  },
  set(name, value, deadline, path, domain, secure) {
    document.cookie = `${encodeURIComponent(name)}=${encodeURIComponent(value)};path=${path || ''};expires=${deadline ||
      'Fri, 31 Dec 9999 23:59:59 GMT'};domain=${domain || ''}${secure ? ';secure' : ''}`
  },
  del(name, path, domain) {
    document.cookie = `${encodeURIComponent(name)}=; expires=Thu, 01 Jan 1970 00:00:00 GMT;path=${path ||
      ''};domain=${domain || ''}`
  },
}
```


## select元素样式差异

select 元素在 Mac 平台上的一个坑。如果改动它的边框或背景样式，会导致它无法被渲染为系统通用样式，根据与 Chrome 的对比，应该是浏览器的后备样式生效了。Chrome 的还好，Firefox 的怎一个丑字了得。
**因七牛云不在提供域名, 图片已挂**


## 行末逗号

代码加了尾逗号，在尾部追加代码时不用同时修改两行，git 的记录也会清晰很多

```js
let o = {
  a: 1,
  b: 2,
  c: 3,
}
let a = ['java', 'javascript', 'python', 'ruby']
console.log(JSON.stringify(o)) // {"a":1,"b":2,"c":3}
console.log(JSON.parse(JSON.stringify(o)))
console.log(JSON.stringify(a)) // ["java","javascript","python","ruby"]
console.log(JSON.parse(JSON.stringify(a)))
```
```JavaScript
// .eslintrc.js
'comma-dangle': [
   'error',
   {
     arrays: 'always-multiline',
     objects: 'always-multiline',
     imports: 'always-multiline',
     exports: 'always-multiline',
     functions: 'ignore',
   },
 ],
```

## 滚动监听 点击定位
### scrollTop 取值问题

维护一个点击定位/滚动监听的页面时发现，Safari 跟 Chrome Firefox 的 scrollTop 表现并不一致，总会有一个 document.documentElement.scrollTop / document.body.scrollTop 一直等于 0。

**频繁使用的情况(例如滚动事件的监听), 使用方案2(判断最少). 点击定位时, 使用方案1(方案2未测试html元素是否对可取click event的相应属性)**

#### 解决方案1 根据ua判断进而选取有效属性
chrome的判断有点复杂, 应先取一值, 判断是否为零, 若为零则取另一值. 即使真的为零, 也不过多了一次赋值. 可有效简化移动端chrome和webview表现差异的判断
```JavaScript
if (/Chrome/.test(navigator.userAgent)) {
  // 先取 document.documentElement.scrollTop
  if(document.documentElement.scrollTop==0) {
    // 取 document.body.scrollTop
  }
  // 等同于 document.documentElement.scrollTop > 0 ? document.documentElement.scrollTop : document.body.scrollTop
} else if (/Safari|iPhone/.test(navigator.userAgent)) {
  // 取 document.body.scrollTop
} else {
  // 取 document.documentElement.scrollTop
}
```

#### 解决方案2 取滚动事件的属性
只能用于对应滚动元素的scroll事件,例如html. 点击定位的click事件未试验
```JavaScript
// html 没有 event.target.scroll
if (event.srcElement) { 
  // firefox 没有这个key. 先行是为了让市场占有率最广的Chrome(包括Android Chrome)首先命中
  // 取 event.srcElement.scrollingElement.scrollTop
} else if (event.target.scrollingElement) {
 // firefox chrome 都有
 // 取 event.target.scrollingElement.scrollTop
}
```

### 导航区 激活项 自动滚动居中
```js
const navsWrap // 整个导航块
const curNav // 当前激活项
// 当滚动条存在,即内容宽度(scrollWidth)比可视宽度(clientWidth)大时, 才需要考虑导航块的滚动居中
if (navsWrap.clientWidth < navsWrap.scrollWidth) {
  if (curNav.offsetLeft < (navsWrap.clientWidth - curNav.clientWidth) / 2) {
    // 激活项相对整个导航块的左偏移量 < (导航块可视宽度 - 激活项的宽度)/2 , 
    // 当前激活项 处于 所有项目的偏左侧，滚动置0
    navsWrap.scrollLeft = 0
  } else if ((navsWrap.clientWidth - curNav.clientWidth) / 2 > navsWrap.scrollWidth - curNav.offsetLeft - curNav.clientWidth) {
    // (导航块可视宽度 - 激活项的宽度)/2 > 导航块内容宽度 - 激活项相对整个导航块的左偏移量 - 激活项的宽度
    // 相当于当前激活项位于所有项目的偏右侧
    // 滚动至末尾
    navsWrap.scrollLeft = navsWrap.scrollWidth - navsWrap.clientWidth
  } else {
    // 尝试让当前激活项滚动居中
    navsWrap.scrollLeft = curNav.offsetLeft - (navsWrap.clientWidth - curNav.clientWidth) / 2
  }
}
```

## vue.config的 assetsPublicPath baseUrl

资源路径没正确配置会导致部署项目后 css 和 js 等静态资源一直 404，。根据server配置有所不同

```
#/config/index.js
assetsPublicPath: /demoName/
```
###### 新模版改成了baseUrl
```js
# /vue.config.js
module.exports ={
  baseUrl: process.env.NODE_ENV === 'proudction' ? '/projectFolderName/' : '/'
}
```

### scroll 异常 ios QQBrower

在 IOS UIWebViews 中, 视图的滚动过程中 scroll 事件不会被触发；在滚动结束后，scroll 才会触发。顺便一提，QQ浏览器的 scroll 事件也是如此

###### 参见 Bootstrap issue #16202. Safari 和 WebKitWebViews 不受此 bug 影响。

## 微信页面二次分享

图片会变空白，描述会变成页面链接。解决办法：引入微信的 JS-SDK。[js-sdk文档](https://mp.weixin.qq.com/wiki?t=resource/res_main&id=mp1421141115)

```html
 <!--index.html-->
<script src="//res.wx.qq.com/open/js/jweixin-1.2.0.js"></script>
```

```js
// webpack.base.conf.js
externals: {
  wx: 'wx'
}
```

在页面加载完成后触发。

```js
// App.vue
import wx from 'wx'
init() {
  if (!navigator.userAgent.includes('MicroMessenger')) {
    return false
  }
  // 公众号标识、签名、时间戳、随机串可以由后端处理统一返回，前端仅控制jsApiList
  this.$getSignature().then(data => {
    wx.config(Object.assign(data.signature, {
      jsApiList: [
        'onMenuShareTimeline',
        'onMenuShareAppMessage',
        'onMenuShareQQ',
        'onMenuShareWeibo',
        'onMenuShareQZone'
      ]
    }))
  }).catch(error => {
      this.$log(error)
  })
  return true
},
controlShare(title, desc, imgUrl, link) {
      if (this.init()) {
        const share = { title, desc, imgUrl, link }
        wx.ready(() => {
          wx.onMenuShareTimeline(share)
          wx.onMenuShareAppMessage(share)
          wx.onMenuShareQQ(share)
          wx.onMenuShareWeibo(share)
          wx.onMenuShareQZone(share)
        })
      }
    }
```

## 过渡效果

利用 vue 的`transtion`制作简单的过渡效果。[更多用法可参考 vue 官方文档](https://cn.vuejs.org/v2/guide/transitions.html)

```html
<transtion name="trans"><div>...</div></transtion>
```

```scss
.trans-enter-active,
.trans-leave-active {
  transition: all 0.15s ease;
}
.trans-enter,
.trans-leave-to {
  height: 0 !important;
}
.trans-leave,
.trans-enter-to {
  height: 2rem !important;
}
```
过渡效果可以只定义 `*-enter-active` 和 `*-leave-active` 实现, 如下例

### 记忆力游戏 
#### 实现思路
> 说起记忆力游戏, 最初还是在Nokia黑白屏老人机上玩的, 翻牌配对消除, 8 * 8 难度以上简直童年噩梦

要点:
- 定义一个长度为2的数组作为 栈/队, js的数组不是定死长度的, 所以要监听长度, 为2时应及时出队shift
- 点击卡片时, 检查对应的index是否已在栈中, 若index不在栈中(indexOf), 在的话就删除该index, 在JavaScript中可以用splice, 不在的话再检查是否栈满, 栈满则队头shift, 然后入栈push

#### 动态效果
让目标绕Y轴旋转180度即可. 复杂点可以加上一定的X、Y轴平移效果
```scss
@keyframes rock {
  0% {
    transform: rotate3d(0, 1, 0, -180deg) translate(0);
    opacity: 0;
  }
  50% {
    transform: rotate3d(0, 1, 0, -90deg) translate(40px, -2px);
  }
  100% {
    transform: rotate3d(0, 1, 0, 0deg) translate(0);
    opacity: 1;
  }
}
.card-enter-active {
  animation: rock .3s ease-in;
}
.card-leave-active {
  // 离开的动画可以直接用reverse反转
  animation: rock .3s reverse ease-out;
}
```

## 先声明再调用

* 那些会用到 template 里的变量，最好提前在 data 里声明
* 慎用箭头函数，特别是`created: () => console.log(this.a)` 或 `vm.$watch('a', newValue => this.myMethod())`这样的. 
  跟声明周期钩子的this指向有关 [相关文档](https://cn.vuejs.org/v2/api/#%E9%80%89%E9%A1%B9-%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F%E9%92%A9%E5%AD%90)

不然一堆错误会教你做人

> Uncaught TypeError: Cannot read property of undefined

```json
data: {
  key1: null,
  key2: "",
  // key3 直接不存在
}
```

* 后端返回数据过于奔放也会报这种错, 取值之前务必判定该key是否存在并判断值是否有效

  像上面这种json, 返回的值不一定存在, 也有可能是空值, 甚至是null...