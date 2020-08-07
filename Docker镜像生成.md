这里以在Win 10操作系统上，构建Mars实时物联数据库Docker镜像为例。
# Docker 环境安装
* 操作系统环境准备可以参考微软官方[Install Docker Desktop on Windows](https://docs.docker.com/docker-for-windows/install/)
* 从Docker官方网址上下载Windows版的[Docker Desktop](https://download.docker.com/win/stable/Docker%20Desktop%20Installer.exe)

# 生成、测试Mars docker镜像
* 将解决方案mars 根目录下的Docker目录中的文件拷贝到[Output](https://github.com/cdy816/mars/wiki/编译生成)目录中。
* 通过控制台(cmd)进入到Output目录。
* 执行DockerBuild.bat文件。