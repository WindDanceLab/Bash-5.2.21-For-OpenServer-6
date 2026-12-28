# Bash-5.2.21-For-OpenServer-6

Bash-5.2.21-For-OpenServer-6
<img width="640" height="480" alt="image" src="https://github.com/user-attachments/assets/29a5630d-b6a6-4bb6-9e5a-03ba3157b64a" />


这是一个运行于 Xinuos OpenServer 6 / Xinuos OpenServer 6 Definitive 以及 Xinuos UnixWare 7D 系统上的 bash 5.2.21 , 系统自带的 bash 是 4.3.30 的版本，在测试中文环境的时候，
发现有多字节字符识别的严重 BUG，通过仔细分析，BUG 产生的根源在于 OpenServer 6 上面的 libc 遵循的标准比较老旧，宽字符处理函数存在缺陷，因此造成了系统自带的 bash 4.3.30 在处理多
字节的输入流时，部分的多字节字符流不会作为一个整体被处理，导致出现输入响应的返回信息是乱码。

本次提供的 Bash 5.2.21 是在先重写了宽字符处理函数后，链接的我自己写的宽字符处理函数库，才解决了这个问题的。

具体效果见图。

我没有做成安装文件，你可以直接在系统根目录下解压解包，也可以直接用提供的 bash ，单独覆盖系统的 bash 文件，并设置其权限为 0755 .

