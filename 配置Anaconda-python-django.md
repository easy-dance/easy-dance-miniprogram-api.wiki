# 配置Anaconda+python+django

对于初学者来说建议使用anaconda进行python的安装以及python相关模块的管理，能完美解决在一台机器上同时存在不同版本的python2和python3等问题，并且卸载时也超级方便。（不过它会绑定下载spyder IDE、jupyter notebook等应用程序，如果用不到的话可能会觉得有点烦人0 0）

## Anaconda的安装和简单使用

下载anaconda（选择自己系统相对应的anaconda版本，建议选择python3.7，因为python2从2.7版本后将停止开发）
<https://www.anaconda.com/distribution/>

具体的安装过程和简单使用可以参考这个教程：
<https://www.cnblogs.com/amanda-x/p/7739467.html>

*P.S. 使用conda来下载相关的库时，速度会比较慢，过去常常采用修改其包管理镜像为国内源的方法（比如清华tuna镜像、中科大镜像等等），后来貌似国内一些高校镜像源不支持anaconda的源了…如果大家能翻墙下的话也许速度会快一些。*

## 在Anaconda下管理环境以及安装django
下载好后，我们可以进入anaconda prompt下使用它。这时，在base的环境下自带有python3.7了，我们可以在base下安装Django（也可以新建一个env来安装）。

用然后我们可以用

>conda install -c anaconda django 

的命令来安装django，这是一个基于python的web框架，我们估计会用到。

检验django是否安装好，可以在anaconda prompt进入python，并输入

> import django  
> django.get_version()

如果运行后能看到版本号，就说明安装成功了