# UNIX基础知识
操作系统可以定义为一种软件，它控制着计算机硬件资源，提供程序运行环境
# 文件I/O
## 函数lseek
`#include<unistd.h>
off_t lseek(int fd,off_t offset,int whence`
* 若whence是SEEK_SET,则将该文件的偏移量设置为距文件开始处offset个字节
* 若whence是SEEK_CUR,则将该文件的偏移量设置为其当前值加offset,offset可为正或负
* 若whence是SEEK_END,则将该文件的偏移量设置为文件长度加offset,offset可为正或负