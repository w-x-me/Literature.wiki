# 基本规则

tager....:prerequisites...

command
...
编译环境：Linux ubtun,建立makefile文件，执行make命令
![image](https://user-images.githubusercontent.com/26129689/154839024-2dcbc6e5-f768-4ee7-bcf0-8d813e96af3a.png)

"-"加在command的前面，表示默写文件出问题，后面的事情继续
例如结合include使用，-include

"$@"表示目标的集合

VPATH指定搜索目录
例如VPATH=src:../header

## wildcard
通配符函数，使用方法$(wildcard *.c),获取工作目录下所有的.c文件 

## inherit-product
inherit-product函数除了会执行通过起参数传入的Makefile文件之外，还会额外做3件事：
1、继承通过参数传入的Makefilw文件中所有变量
2、在。INHERITS_FROM变量中记录下这些继承关系
3、在 ALL_PRODUCTS变量中标识出当前操作的Makefile文件已经被访问过了（以免重复访问）