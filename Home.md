Welcome to the raft-zh_cn wiki!


一些关键问题的理解：
1. 脑裂

   Leader通过心跳，检测到如果没有得到大多数follower的回复，则自动降级。
https://www.cnblogs.com/xybaby/p/10124083.html#_label_9

2. 日志复制会不会存在“对客户端来说”没有commit（commit之前leader宕机）的日志，最后任然被其它新leader commit？

   答案是：存在。如何handle这种情况呢？幂等性处理，去重。
https://stackoverflow.com/questions/50856934/could-raft-elect-a-leader-with-uncommitted-log