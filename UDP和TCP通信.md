**[Python]中的网络通信讲解**  
https://blog.csdn.net/sinat_36645384/article/details/79128137  
``import socket   `
`port = 8081  `
`s = socket.socket(socket.AF_INET,socket.SOCK_DGRAM)   `
`#从给定的端口，从任何发送者，接收UDP数据报   `
`s.bind(("",port))   `
`print 'waiting on port:',port   `
`while True:   `
  `data,addr = s.recvfrom(1024)   `
  `#接收一个数据报(最大到1024字节)   `
  `print 'reciveed:',data,"from",addr ` ` 

**[C++]简单的udp通信**  
客户端和服务器端的程序
https://www.cnblogs.com/lyggqm/p/6546925.html  
主要函数介绍sendto，recvfrom
https://blog.csdn.net/jirryzhang/article/details/53562789