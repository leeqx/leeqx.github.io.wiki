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
`
    -c 指定包个数
    -nn显示真实端口、ip
    tcp 只过滤tcp包
`
0. 查看文件的版本位数（32bit 或者 64bit）
`
    $ file 文件名
`
0. 查看可执行文件使用了那些库文件（静态库和动态库）：
`
    $ ldd 文件名
`
0. 查看系统版本位数：
`
    $ cat /proc/version
    或者
    $ uname -a
`
0. 查看系统中使用的端口号
`
    $ netstat -anp
`
0. rsyslog 启动命令
`
    $ /sbin/rsyslogd -i /var/run/syslogd.pid -c 4
    其相应的配置文件/etc/rsyslog.conf
    或者：
    $  /etc/init.d/rsyslog start      # 启用新的 rsyslog
`
0. 激活linux使其生成 core dump 文件：
`
        ulimit -c unlimited
        sysctl -p
`
0. 查看系统默认服务是否打开或者关闭：  
`chkconfig --list`
0. 文件传输  
   0. `scp root@10.48.32.52:/vob/275.1/objs/monitor/mon/nms_monitor ./`  
   0. 采用nc进行传输：  
      在需要接收文件的server:10.10.10.2上执行  
         `nc -l 8888|tar -xvzf - `   
      在发送文件的server上执行：   
        `tar -cvzf - test.txt|nc 10.10.10.2 888` 

0. awk  
    0. NF 分割后字段数目  
    0. 打印所有字段  
       `awk '{print $0}'`
    0.打印每个字段并且每个字段一行：  
      `awk '{for(i=1;i<=NF;i++)print $i;print '\n'}'  `
    0. 以指定的分割符划分(默认的分隔符为空格)  
      `awk -F '/' '{print $0}'  `
    0. awk 统计某个字段 出现的频率
      `awk '{aa[$1]++} END{for(i in a) print i,a[i]}'`
0. set -o vi  
   linux 命令行模式下，ESC 进入vi模式，可对当前命令行进行编辑（快捷键同vi）