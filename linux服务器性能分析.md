## linux 服务器性能分析
0. 网络连接数
 cat /proc/net/sockstat
0. dmesg  or dmesg -T
0. slabtop 内核内存分配
0. iostat -d 1 10 -x
0. vmstat -n 1 10