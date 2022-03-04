# 基本规则

tager....:prerequisites...

command
...
编译环境：Linux ubtun,建立makefile文件，执行make命令
![image](https://user-images.githubusercontent.com/26129689/154839024-2dcbc6e5-f768-4ee7-bcf0-8d813e96af3a.png)

"-"加在command的前面，表示指令异常，后面指令继续处理
例如结合include使用，-include
"?="没被定义过，就在此处定义
Foo ?=Bar

"$@"表示目标的集合

VPATH指定搜索目录（只寻找依赖文件和目标文件）
例如VPATH=src:../header

"-I"指定其他路径，查找对应目录下的.mk文件

# command
cc -M main.c       打印main.c依赖的头文件
@echo xxxxx    打印xxx信息
# 函数
## wildcard
通配符函数，使用方法$(wildcard *.c),获取工作目录下所有的.c文件 

## inherit-product
inherit-product函数除了会执行通过起参数传入的Makefile文件之外，还会额外做3件事：
1、继承通过参数传入的Makefilw文件中所有变量
2、在。INHERITS_FROM变量中记录下这些继承关系
3、在 ALL_PRODUCTS变量中标识出当前操作的Makefile文件已经被访问过了（以免重复访问）

## subst
字串替换函数，例如：$(subst 1,2,12312),将12312中1全部替换为2，及返回2322

## patsubst
模式字符串替换函数，例如：$(patsubst %.c,%.o,x.c.c bar.c),返回x.c.o bar.o,
类似var=x.c.c bar.c
$(var:%.c=%.o)
## findstring
查找字符串函数$(findstring \<find\>,\<in\>)，在\<in\>中寻找\<find\>,如果找到，就返回\<find\>,未找到返回空
## filter
过滤函数$(filter \<pattern\>,\<text\>)，以\<pattern\>模式过滤\<text\>字符中的单词，保留符合模式\<pattern\>的单词

## filte
返过滤函数$(filter \<pattern\>,\<text\>)，以\<pattern\>模式过滤\<text\>字符串中的单词，去除符合模式\<pattern\>的单词，可以有多个模式

## sort
排序函数$(sort \<list\>)，同时户去掉重复的单词，排序按照首字母排序

## word
取单词函数$(word \<n\>,\<text\>),取字符串\<text\>中第\<n\>个单词

## wordlist
取单词串函数$(wordlist \<s\>,\<e\>,\<text\>),从字符串\<text\>中取\<s\>到\<e\>的单词字串

## words
统计单词个数$(words \<text\>),统计<text>中字符串中的单词个数

## firstword
取字符串中第一个单词函数$(firstword \<text\>)
# 文件名操作函数
## dir
取目录函数$(dir \<name....\>),从\<name\>中取出目录部分
## notdir
取文件函数$(notdir \<name\>),从\<name\>中取出文件名
## suffix
取后缀函数$(suffix \<names\>),从\<name\>中文件名的后缀
## basename
取前缀函数$(basename \<names\>,从\<names\>中取文件名的前缀
## addsuffix
加后缀函数$(addsufix \<suffix\>,\<names..\>),把\<suffix\>加到\<names\>每个单词的后面
## addprefix
加前缀函数，类似上面
## jion
连接函数$(jion \<list1\>,\<list2\>),将\<list1\>中的单词对应加入到\<list2\>中
## foreach
循环函数(foreach \<var\>,\<list\>,\<text\>)



# 注意点
1、通过命令行定义的变量会被传递，文件中定义的变量不会被传递
# 疑问
疑问1
a_objects :=a.o b.o c.o
1_objects :=1.o 2.o 3.o