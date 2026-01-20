# dinstall - docker-ce 一键安装卸载

```Shell
介绍: 本程序实现 linux 平台 docker-ce 的一键安装卸载
      项目地址 https://github.com/wangrui027/dinstall

用法: ./dinstall [-i|-u] [-f <安装包>] [-d <安装目录>]

模式选项（互斥）：
  -i    安装模式
  -u    卸载模式

参数选项：
  -f    指定 Docker 安装包文件（安装模式时必须）
  -d    指定自定义安装目录（可选，默认: /usr/local/lib/docker）

示例：
  安装 Docker:           ./dinstall -i -f docker-28.5.2.tgz
  自定义目录安装:        ./dinstall -i -f docker-28.5.2.tgz -d /opt/docker
  卸载 Docker:           ./dinstall -u
  卸载自定义目录:        ./dinstall -u -d /opt/docker

安装包下载：
  https://download.docker.com/linux/static/stable/x86_64/
  https://mirror.sjtu.edu.cn/docker-ce/linux/static/stable/x86_64/
```

