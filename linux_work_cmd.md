# linux 开发常用的命令

0. file  链接库文件名  
  查看链接库的版本  
```
    [root@DELL-720-200 ms_ma]# file /lib64/libncurses.so.5.7
    /lib64/libncurses.so.5.7: ELF 64-bit LSB shared object, x86-64, version 1 (SYSV), dynamically linked, stripped
```


0. ldd 可执行文件  
  查看该进程中使用到得所有链接库的文件已经状态  
```
       [root@DELL-720-200 ms_ma]# ldd ms_ma
         linux-gate.so.1 =>  (0x00976000)
         libpthread.so.0 => /lib/libpthread.so.0 (0x007de000)
         libnsl.so.1 => /lib/libnsl.so.1 (0x007b6000)
         librt.so.1 => /lib/librt.so.1 (0x00b00000)
         libncurses.so.5 => not found
         libdl.so.2 => /lib/libdl.so.2 (0x00a8d000)
         libstdc++.so.5 => /usr/lib/libstdc++.so.5 (0x00110000)
         libm.so.6 => /lib/libm.so.6 (0x00bf0000)
         libgcc_s.so.1 => /lib/libgcc_s.so.1 (0x001c9000)
         libc.so.6 => /lib/libc.so.6 (0x00499000)
         /lib/ld-linux.so.2 (0x00477000)
```
0. netstat   -anp   |   grep  portno     查看端口是否被占用  

0. telnet 127.0.0.1 19119  查看端口是否正常

0.以root身份登录抓包: /usr/sbin/tcpdump -s 0 -w filename.cap port 223 tcp -c 100 -nn
```
    -c 指定包个数
    -nn显示真实端口、ip
    tcp 只过滤tcp包
```
---------------------------------------------------------------------------------
0. gdb在某个文件设定断点  
```
(gdb) b test.cpp:2234
```
2234为需要设置断点的行数  
```
（gdb）b test.cpp:snmp_modify_table
```
在test.cpp文件的`snmp_modify_table`函数入口处设置断点  

在类成员函数设置断点：  
```
(gdb) b A::print_log
```
如果不知道类成员可以通过以下方法查看类成员：  
```
（gdb）b A::<tab>
```

gdb查看断点情况：  
```
（gdb）info break
```

取消断点dis + 断点编号  
```
（gdb）dis  1
```

查看类的某个成员：（前面是字母L）  
```
（gdb）l A::print_log   
```
回车继续翻页  


打印当前变量值  
```
（gdb）print 变量名 
```

查看函数调用栈，函数调用情况  
```
(gdb) bt 
```


0. 文件传输
0) scp root@10.48.32.52:/vob/275.1/objs/monitor/mon/nms_monitor ./
0) 采用nc进行传输：
 在需要接收文件的server:10.10.10.2上执行
 nc -l 8888|tar -xvzf -

 在发送文件的server上执行：
 tar -cvzf - test.txt|nc 10.10.10.2 888


