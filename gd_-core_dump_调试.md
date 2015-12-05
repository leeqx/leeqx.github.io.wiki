

# program core down  

`约定：$开始的行为shell下的命令`  

0. 在linux中可以中可以通过：  
     `$ gdb   file_name   --core=core.222 ` 
      
 **注意： **   
        这里的`file_name`是一个可执行文件比如：`/usr/local/rss/bin/nms_monitor`
        然后使用`where` 或者`bt`或者`info stack` 或者`backtrace` 即可看到调用堆栈;
        `frame n` 查看具体的那个调用堆栈` up （down）`进行前进或者后退
0. 在其他机器上可以使用
     `$ pstack core.22`
