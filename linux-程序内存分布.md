# linux 内存模型
```c
【kernel virtual memory                  】
【user stack (向下)                      】
【memory-map/share-memory(向上)          】  
【running heap(向上)                     】
【read/write segment(.data .bss)         】
【read_only segment(.init .text .rodata) 】 
```
 

**说明: **  

已初始化的全局变量存储在.dada数据段;为初始化的全局变量位于.bss为初始化数据段。   
静态全局变量也在.data数据段   
局部变量在栈上，静态局部变量，并不是在调用函数时分配，并不是在函数返回时释放，  
其跟全局变量一样静态分配，在.data数据段，但作用域只在函数中 const 修饰的变量在 
.rodata只读段，只读段与.text在同一个segment。