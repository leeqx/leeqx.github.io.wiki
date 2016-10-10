## linux 服务器性能分析
0. 网络连接数
 cat /proc/net/sockstat
0. dmesg  or dmesg -T
0. slabtop 内核内存分配
0. iostat -d 1 10 -x
0. vmstat -n 1 10
0. 当cache、buffer占用大量内存是可以通过调整内核参数释放改内存：  
  $sync   (必须要先执行）  
  $ echo "3" > /proc/sys/vm/drop_caches  (该值默认是0，不释放)  