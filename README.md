# mentohust

## 一个便捷的跨平台的校园网认证客户端(only for 锐捷)

- How to use?
  - ```git clone https://github.com/MTFTau-5/rj-login.git && cd mentohust```
  - 安装所需的 `autoconf automake gettext`<br>(下面将以`macOS`系统与`brew`包管理器为例)
  - `brew install autoconf automake gettext`
  - `chmod +x make.sh && ./make.sh`
  - `mentohust` 按提示开始

- 已经支持M1系列的处理器
--------------------------------------------------------------------------------
已经打包为deb文件，使用方法：
  - ```sudo apt install <deb文件地址>```
  - ```sudo mentohust```
  - ```sudo mentohust -h```或者直接运行程序 ```sudo mentohust```
后期可能会加入GUI界面
-----------------------------------------------------------------------------------
编译的时候会出现几个主要问题：
- 依赖问题：```sudo apt update               
  sudo apt install \
  autoconf \
  automake \
  gettext \
  gettext-base \
  libgettextpo-dev \
  pkg-config \
  build-essential \
  autopoint 
       ```
- 如果编译过程中出现```configure: error: cannot find required auxiliary files: config.rpath
make: *** 没有指明目标并且找不到 makefile。 停止。
chmod: 无法访问 'mentohust': 没有那个文件或目录
cp: 对 'mentohust' 调用 stat 失败: 没有那个文件或目录```
  输入：```cp /usr/share/gettext/config.rpath ./ ```
       ```make clean
        rm -rf autom4te.cache
        rm -f configure config.rpath
        # 关键一步
          autoreconf -fi```
  然后就可以顺利```./configure ```了
