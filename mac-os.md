# Mac os 相关

## 清除 DNS 缓存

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

### 把 shell 切换到 zsh

```
chsh -s /bin/zsh
```

#### [oh-my-zsh](https://github.com/robbyrussell/oh-my-zsh)

```bash
# .zshrc
ZSH_THEME="AgnosterZak"
```

### 设置 - 安全性与隐私 - 允许安装来自任何来源的应用

```bash
sudo spctl --master-disable
```

### 环境变量

`$ export PATH=/usr/local/bin:$PATH`

## 安装 xcode TOOL

```bash
xcode-select --install
```

## [安装 Homebrew](https://brew.sh/index_zh-cn.html)

```
brew install aria2 git
```

### cask

[app search](https://caskroom.github.io/search)

```
brew install --cask appcleaner xld iina font-menlo-for-powerline maccy stats rectangle android-platform-tools
```

### 更新

在安装 Homwbrew 和 **node.js**之后使用

```zsh
proxy_addr=http://127.0.0.1:1081
echo "export ALL_PROXY="${proxy_addr}
export ALL_PROXY=$proxy_addr

echo "$ run brew update..."
brew update

echo "$ run brew upgrade..."
brew upgrade

echo "$ run brew cleanup..."
brew cleanup

caskapp=`brew list --cask`

for app in $caskapp
do
  echo "$ try upgrae" ${app}
  brew upgrade --cask $app
done

```

### 卸载

--force 是可以去掉的

```bash
brew remove --force $(brew list --formula)

brew remove --cask --force $(brew list)
```

### nginx

```bash
# ***.conf
server {
    listen 8080;
    location / {
        root /Users/wu67/public;
        #try_files $uri $uri/ /index.html;
    }
    #location /api {
    #    proxy_pass http://localhost:3000/api;
    #}
}
```

## golang 环境搭建(vscode)

vscode 自动的 golang 依赖工具大概率会安装失败. 其实最好手动安装依赖, 速度吊打 vscode 自动安装. [参考](https://github.com/Microsoft/vscode-go/wiki/Go-tools-that-the-Go-extension-depends-on)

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
npm config set registry https://registry.npmmirror.com --location=global


# 配置以避免每次安装都要编译等问题
# .npmrc
sass_binary_site=https://npmmirror.com/mirrors/node-sass/
electron_mirror=https://npmmirror.com/mirrors/electron/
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

# 修改最近一次的提交信息
git commit --amend

# 列出commit记录(按筛选条件)
git log --pretty="%C(blue)%h %C(yellow)%ad %C(magenta)%an %C(reset)%s" --author='wu67' --since="2023-03-01" --before="2023-04-01" --no-merges --date=format:'%Y-%m-%d %H:%M:%S'
```

## 检查 sha 值

```bash
# shasum / md5 计算
# ./sha.sh abc.mp3 1
# ./sha.sh abc.mp3 5
# ./sha.sh abc.mp3 256
if [ $2 == 1 ]
then
  shasum -a 1 $1
elif [ $2 == 5 ]
then
  echo -n $1 | md5
elif [ $2 == 64 ]
then
  echo -n $1 | base64
elif [ $2 == 256 ]
then
  shasum -a 256 $1
fi
```

## scss 转译

早期使用。只适用于未使用 webpack+node 打包构建的小野鸡项目

```bash
# 转译整个目录
sass  --watch ./:dist --style compressed --no-source-map
# 转译单个文件
sass ./src/assets/css/a.scss ./src/assets/css/a-dist.css --style compressed --no-source-map --watch
```

## IDEA 系列

### 修改分配的内存

默认的内存分配实在是小

```
-Xms1536m
-Xmx4096m
-XX:reservedCodeCacheSize=1024m
```
