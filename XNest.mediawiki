**XNest是XPro的核心信息交换中心**
***
代码文件都以xnest_开头, 目前先写到XPro的项目, 以后获取单独提出来作为一个lib application.
***
XNset中有两类角色, xnest和xant, 每一个nest相当于一个聊天室, 每一个ant相当于聊天室里的用户.
***
XNset目前的文件模块为:
**xnest_manager.erl** //xnest管理者, 负责创建和删除xnest
**xnest.erl** //管理者创建的nest, 其为一个gen_server进程
%%--------------------
***
**xant.erl** 这个模块有两种做法.
***
    1.该模块暂时不应该存在, xant的实体应该是websocket具体的实体进程(如xchat_websocket_handler掌管的进程), 该websocket链接应该会调用xnest.erl里提供的外部接口函数, join到xnest里, 所以,此时的websocket进程就同时成为了一个Xant.好处是少了个进程,不好的地方是当websocket异常断开之后, 还需要报文给xnest, xnest进行处理. 同时,不好做断线重连的操作了.
***
    2.xant的实体是websocket链接和xnest进程的Agent, 通过这个Agent来联络websocket和xnest的通讯,这样的好处是把websocket链接从逻辑上隔离开了, websocket只和用户有关系, websocket出现异常不用通知xnest, xant自己和websocket建立健康检查, websocket死掉后,xant自己并不马上销毁, 会等待一段时间, 能够方便的做断线重练的功能. 坏处就是多了一个agent层, 而且多了一个进程,进程数量翻倍
***
%%-------------------
***
**liujia：**
    可以不用中间的agent进程，在websocket进程join xnest进程时，xnest monitor websocket进程，这样xnest就可以知道websocket的退出消息。也可以惰性轮巡，剔除死亡绑定进程。可以斟酌一下哪一种方式更是了。
***