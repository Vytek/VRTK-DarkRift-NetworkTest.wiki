I have VPS on Digital Ocean and I would like to create a DarkRiftServer instance.

DarkRiftServer.exe (Free and Pro version) has an interactive console GUI with input and stdout. This create some problem in linux server (without X Windows Server) where you can only start service or daemon. If you are in Windows you can start DarkRiftServer.exe and it is child of Explorer window process or CMD.exe windows process. 
So DarkRift remains as Service/Daemon. In Linux server is different, if you start DarkRiftServer.exe using Mono (refer to Mono docs for installing: http://www.mono-project.com/docs/getting-started/install/linux/):

`mono --server <absolute path>/DarkRiftServer.exe`

the server start, but it is child of bash and ssh. When you logout ssh and bash will be killed and DarkRiftServer.exe too. So you had to create a Service/Daemon! But how?

Reading this page I modify the script to start DarkRiftServer.exe

http://blog.chudinov.net/demonisation-of-a-net-mono-application-on-linux/

The Daemon is working, but CPU goes to 100%. So there is a problem!
See the different CPU usage in the images.

![](http://imgur.com/a/X5Ovu)

![](http://imgur.com/a/yzsqK)

So I create an Upstart script to solve the problem:

``

***


These is my actual configuration:

Mono Version:
Mono JIT compiler version 4.8.0 (Stable 4.8.0.520/8f6d0f6 Wed Mar 15 16:18:35 UTC 2017)
Copyright (C) 2002-2014 Novell, Inc, Xamarin Inc and Contributors. www.mono-project.com
        TLS:           __thread
        SIGSEGV:       altstack
        Notifications: epoll
        Architecture:  amd64
        Disabled:      none
        Misc:          softdebug
        LLVM:          supported, not enabled.
        GC:            sgen

Linux server: 
Linux 3.13.0-57-generic #95-Ubuntu SMP Fri Jun 19 09:28:15 UTC 2015 x86_64 x86_64 x86_64 GNU/Linux
***
