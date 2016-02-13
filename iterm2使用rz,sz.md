折腾 – 在mac上使用rz,sz命令
时间 2015-07-28 20:24:41  青梅煮酒
原文  http://www.jnecw.com/p/1666
主题 MacOS
最近折腾mac上传文件到vps，需要安装lrzsz，踩了两个坑，记下来。

首先mac自带的终端是不支持lrzsz的，需要下载安装iterm2，下载地址：

http://www.iterm2.cn/download

安装lrzsz

安装好了以后再安装lrzsz，但是brew似乎地址有误，用brew -install lrzsz一直安装不上，手动下载

https://ohse.de/uwe/software/lrzsz.html

zip包之后放到brew的缓存目录下：/Library/Caches/Homebrew/

添加trigger

lrszs命令安装成功之后就是要创建两个脚本到/usr/local/bin目录，脚本地址：

https://github.com/mmastrac/iterm2-zmodem

最后修改iterm2的配置：

SHELL
Regular expression: \*\*B0100
    Action: Run Silent Coprocess
    Parameters: /usr/local/bin/iterm2-send-zmodem.sh
 
    Regular expression: \*\*B00000000000000
    Action: Run Silent Coprocess
    Parameters: /usr/local/bin/iterm2-recv-zmodem.sh