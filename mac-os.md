# Mac os 相关
## 清除DNS缓存
```bash 
dscacheutil -flushcache
```
## 语言
苹果的中文翻译太蛋疼了, 系统语言还是用英文顺眼. 但是应用语言又想用中文

```bash
# 获取包名
mdls -name kMDItemCFBundleIdentifier /Applications/QQ.app
# echo kMDItemCFBundleIdentifier = "com.tencent.qq"

# 更改界面语言
defaults write com.tencent.qq AppleLanguages '("zh-Hans")'
```

## shell
### 把shell切换到zsh
```
chsh -s /bin/zsh
```

#### [oh-my-zsh](https://github.com/robbyrussell/oh-my-zsh)
主题设置
```bash
# .zshrc
ZSH_THEME="ys"
```

### 设置 - 安全性与隐私 - 允许安装来自任何来源的应用
```bash
sudo spctl --master-disable
```

### 环境变量
写法`$ export PATH=/usr/local/bin:$PATH`，改完不会立即生效，需重启终端，或者`$ source ~/.zshrc`


## 安装CLI TOOL
```bash
xcode-select --install
```
## [安装Homebrew](https://brew.sh/index_zh-cn.html)
```
brew install aria2 git
```
### ffmpeg
[https://gist.github.com/Piasy/b5dfd5c048eb69d1b91719988c0325d8#gistcomment-2571754](https://gist.github.com/Piasy/b5dfd5c048eb69d1b91719988c0325d8#gistcomment-2571754)

### cask
[app search](https://caskroom.github.io/search)
```
brew cask install appcleaner postman spectacle keka xld cyberduck iterm2 qbittorrent nginx
```

### 更新
在安装Homwbrew 和 **node.js**之后使用
```bash
echo "$ brew update..."
brew update

echo "$ brew upgrade..."
brew upgrade

echo "$ brew cleanup..."
brew cleanup

echo "$ npm upgrade -g"
npm upgrade -g

caskapp=`brew cask list`

for app in $caskapp
do
  echo "$ try upgrae" ${app}
  brew cask upgrade $app
done
```

## golang 环境搭建(vscode)
vscode自动的golang依赖工具大概率会安装失败. 其实最好手动安装依赖, 速度吊打vscode自动安装. [参考](https://github.com/Microsoft/vscode-go/wiki/Go-tools-that-the-Go-extension-depends-on)
```bash
cd $gopath/src
mkdir golang.org/x/
cd golang.org/x/
git clone https://github.com/golang/lint.git
git clone https://github.com/golang/tools.git
git clone https://github.com/golang/net.git
go install golang.org/x/lint/golint
go install golang.org/x/tools/cmd/guru
go install golang.org/x/tools/cmd/gorename
go get -u github.com/go-delve/delve/cmd/dlv
go get -u -v github.com/ramya-rao-a/go-outline
go get -u -v github.com/acroca/go-symbols
go get -u -v github.com/uudashr/gopkgs/cmd/gopkgs
```
```bash
# 使用language server的时候以下是非必要的. 但LS看起来好麻烦, 干脆直接用这些
go get -u -v github.com/mdempsky/gocode
# 直接安装goreturns会莫名卡死, clone再install则一路平安
git clone https://github.com/sqs/goreturns.git
go install github.com/sqs/goreturns
# gogetdoc 与 (godef、godoc) 二者选一
go get -u github.com/zmb3/gogetdoc
go get -u github.com/rogpeppe/godef
go install golang.org/x/tools/cmd/godoc
```

## node
更换淘宝源
```bash
npm config set registry https://registry.npm.taobao.org --global
npm config set disturl https://npm.taobao.org/dist --global

yarn config set registry https://registry.npm.taobao.org --global
yarn config set disturl https://npm.taobao.org/dist --global

# 配置以避免每次安装都要编译等问题
# .npmrc
sass_binary_site=https://npm.taobao.org/mirrors/node-sass/
phantomjs_cdnurl=https://npm.taobao.org/mirrors/phantomjs/
electron_mirror=https://npm.taobao.org/mirrors/electron/


# 配置后可通过下面方式来验证是否成功
npm config get registry
# 或
npm info express
```

### node 全局依赖
pug和vue脚手架
```bash
yarn global add @vue/cli pug-cli
npm i -g @vue/cli pug-cli
```

## key
```
ssh-keygen -t rsa -C "wk7113@gmail.com"
```

## Git 
### 配置
```
// 全局用户及邮箱
git config --global user.name "abcd"
git config --global user.email "abcd@gmail.com"

// 也可以切到项目目录下添加单项目用户
git config user.name "abcd"
git config user.email "abcd@gmail.com"

# .gitignore_global
.DS_Store
Desktop.ini
.idea
.Spotlight-V100
.Trashes
node_modules
dist/
```
### 一些命令
```
# 回退错误的提交，注意参数的差异
git reset --hard <commit_id>

# 已经推送到远程分支的，可以用此命令取消上一次的推送
git push origin HEAD --force
```

## 检查sha值
- MD5
  ```bash
  md5 files.iso
  ```

- SHA-1
  ```bash
  shasum -a 1 file.iso
  ```

- SHA-256
  ```bash
  shasum -a 256 file.iso
  ```

## gem 安装 scss
早期使用。只适用于未使用webpack+node打包构建的小野鸡项目
```
# 依赖于ruby
gem install scss
gem install sass
```
### 简单的scss转译可以直接cli跑sass/scss监视命令, 但需指定最终dist文件夹
```bash
#  sourcemap 用于浏览器调试, 不需要可以关掉
# 一般会使用这种方式的项目一般都不大, 文件不多, 所以不需缓存. 尤其是给安卓/iOS写app用的样式
sass  --watch ./:dist --style compressed --sourcemap=none --no-cache
```

## IDEA 系列
### 修改分配的内存
默认的内存分配实在是小
```
-Xms1536m
-Xmx4096m
-XX:reservedCodeCacheSize=1024m
```


