pip install  selenium
pip show  selenium
#安装python第三方模块

java是否安装cmd>java -version 
java环境变量配置成功cmd>javac
查询域名解析ip cmd>ping
获取本地ip地址cmd>ipconfig
查看电脑配置cmd>systeminfo

打开任务计划程序窗口  Taskschd.msc
服务器清除缓存cmd>iisreset
打开控制面板 cmd>control
用户和组：cmd>lusrmgr.msc 

显示在本地或远程机器上当前运行的进程列表cmd>jtasklist/?


netstat -ano -p tcp | find "3389" >nul 2>nul && echo 3389端口已开启 || echo 3389未开启
#查看某个端口是否开启
DOS下使用 netstat 命令可以查看本机下所开端口。
netstat -a查看开启哪些端口 
netstat -n查看端口的网络连接情况 
netstat -v查看正在进行的工作 
netstat -p tcp/ip查看某协议使用情况 
netstat -s 查看正在使用的所有协议使用情况
netstat -o #端口对应pid
tasklist|findstr "1076"  #查看1076进程
wmic process get name,executablepath,processid|findstr 1076
#1076进程所在路径

telnet IP 端口 #查看连接状态



host 路径 C:\Windows\System32\drivers\etc

打开证书管理：certmgr.msc
打开注册表：regedit
