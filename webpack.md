# webpack
## loader
webpack 默认情况下只处理 JavaScript 和 JSON 文件，loader提供了处理其他类型的文件能力; loader将文件**转换为有效的模块**，以供应用程序使用，以及被添加到依赖图中。

## plugin
loader 用于转换某些类型的模块，而插件则可以用于执行范围更广的任务。包括：打包优化，资源管理，注入环境变量。

## 跨域
跨域是浏览器的同源策略导致的
- `http-proxy-middleware`实现跨域转发
- 本地跑个nginx也行

## 优化前端性能
具体可以[参考webpack optimization文档](https://webpack.docschina.org/configuration/optimization/)
- css-minimizer-webpack-plugin 去空格
- terser-webpack-plugin js压缩混淆
- splitChunksPlugin 代码分离、体积控制

## 提高构建速度
- terser 启动多线程
- 合理选用 sourceMap. sourceMap的信息会对构建速度有很大影响. 甚至可以关掉sourceMap, 生产环境不要也行
- tree shaking 相关配置. optimization.usedExports, optimization.sideEffects

其实整那么多花里胡哨的, 还不如直接升级webpack版本来得快(3->4, 4->5, 几乎每次升级都有非常大的提升), 关掉sourceMap也是. 注: 其实不过是前端自己硬造需求, 就没见过谁家项目一天到晚在发布、构建、跑build....

## 其他
- Parcel. 宣称零配置, 实际上不配置根本没法适配国内业务开发/构建环境(动不动就要分出几个环境, 各种变态程度的打包优化拆分). 凉凉, 有事烧纸.
- CRA react专属, 扩展能力较弱, 但小而美, 适合自定义程度较高(内容全靠自己写)、依赖较少的项目
- Snowpack 没用过. ESM
- rollup
- vite ESM, 启动dev迅速, build其实和webpack不相上下, 还是得看最终构建目标
- Turbopack. Vercel 团队宣布开发, Webpack 创建者 Tobias Koppers带头, Rush开发.