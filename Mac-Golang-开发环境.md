## 安装Homebrew
Homebrew [官网](https://brew.sh/)
```bash
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

# 安装成功后更新brew

brew update && brew upgrade
```
## 安装golang以及配置

使用homebrew安装golang
```bash
brew install go
```

创建工作目录

```bash
mkdir /path/to/workspace/go
# 创建src, bin, pkg 三个目录分别用来存放，源代码、编译后二进制文件、包目录
cd /path/to/workspace/go && mkdir src bin pkg
```

配置GOROOT和GOPATH

```bash
# 我本人使用zsh所以编辑 ~/.zshrc文件，在文件追加如下环境变量
export GOROOT="/usr/local/Cellar/go/1.8.1/libexec"
export GOPATH=/path/to/workspace/go
export PATH=$PATH:$GOROOT/bin:$GOPATH/bin

```
加载环境变量

```bash
source ~/.zshrc
```
查看Go配置环境
```bash
go env
```

```bash
GOARCH="amd64"
GOBIN=""
GOEXE=""
GOHOSTARCH="amd64"
GOHOSTOS="darwin"
GOOS="darwin"
GOPATH="/Volumes/Data/workspace/golang"
GORACE=""
GOROOT="/usr/local/Cellar/go/1.8.1/libexec"
GOTOOLDIR="/usr/local/Cellar/go/1.8.1/libexec/pkg/tool/darwin_amd64"
GCCGO="gccgo"
CC="clang"
GOGCCFLAGS="-fPIC -m64 -pthread -fno-caret-diagnostics -Qunused-arguments -fmessage-length=0 -fdebug-prefix-map=/var/folders/9k/hm2kjr7j4hb986cnhsv597vw0000gn/T/go-build970481103=/tmp/go-build -gno-record-gcc-switches -fno-common"
CXX="clang++"
CGO_ENABLED="1"
PKG_CONFIG="pkg-config"
CGO_CFLAGS="-g -O2"
CGO_CPPFLAGS=""
CGO_CXXFLAGS="-g -O2"
CGO_FFLAGS="-g -O2"
CGO_LDFLAGS="-g -O2"
```
配置完成~