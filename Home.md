Welcome to the stack_overflow_poc wiki!

# 1. 无DEP防护时，注入shellcode
## 1.1 gcc 编译example.c
存在溢出的代码见example.c, 使用 gcc -fno-stack-protector -z execstack example.c 编译源码。使用server.py拉起example,打开端口远端监听，执行example。
## 1.2 通过信息返回，判定溢出点
![](https://github.com/yzx-fish/stack_overflow_poc/blob/master/images/1.PNG)

