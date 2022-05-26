# 第1章 UNIX基础知识
## 1.2 UNIX体系结构
操作系统可以定义为一种软件，它控制着计算机硬件资源，提供程序运行环境
## 1.3 登录
shell 是一个命令行解释，它读取用户输入，然后执行
## 1.4 文件和目录
文件属性是指文件类型（是普通文件还是目录）、大小、所有者、权限以及文件最后的修改时间等。stat和fstat函数返回包含所有文件属性的一个信息结构
# 文件I/O
## 函数lseek
`#include<unistd.h>
off_t lseek(int fd,off_t offset,int whence`
* 若whence是SEEK_SET,则将该文件的偏移量设置为距文件开始处offset个字节
* 若whence是SEEK_CUR,则将该文件的偏移量设置为其当前值加offset,offset可为正或负
* 若whence是SEEK_END,则将该文件的偏移量设置为文件长度加offset,offset可为正或负