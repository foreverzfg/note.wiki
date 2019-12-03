最典型集群模式： Master/Slave 模式（主备模式）。在这种模式中，通常 Master服务器作为主服务器提供写服务，其他的 Slave 服务器从服务器通过异步复制的方式获取 Master 服务器最新的数据提供读服务。但是，在 ZooKeeper 中没有选择传统的 Master/Slave 概念，而是引入了Leader、Follower 和 Observer 三种角色.ZooKeeper 集群中的所有机器通过一个 Leader 选举过程来选定一台称为 “Leader” 的机器，Leader 既可以为客户端提供写服务又能提供读服务。除了 Leader 外，Follower 和 Observer 都只能提供读服务。**Follower 和 Observer 唯一的区别在于 Observer 机器不参与 Leader 的选举过程，也不参与写操作的“过半写成功”策略，因此 Observer 机器可以在不影响写性能的情况下提升集群的读性能。**


Leader:1、事务请求的唯一调度和处理者，保证集群事务处理的顺序性；2、集群内部各服务器的调度者
Follower：1、处理客户端非事务请求，转发事务请求给Leader服务器；2、参与事务请求Proposal的投票；3、参与Leader选举的投票。
Observer：Follower和Observer唯一的区别在于Observer机器不参与Leader的选举过程，也不参与写操作的“过半写成功”策略，因此Observer机器可以在不影响写性能的情况下操作集群的读性能。
客户端：请求发起方。

当Leader服务器出现网络中断、崩溃退出与重启等异常情况时，ZAB协议就会进入恢复模式并选举产生新的Leader服务器，过程大致如下：
1、Leader election（选举阶段）：节点在一开始都处于选举阶段，只在有一个节点得到超过半数的票数，它就可以当选准Leader。
2、Discovery（发现阶段）：在这个阶段，Follower跟准Leader进行通信，同步Follower最近接收的事务提议。
3、Synchronization（同步阶段）：同步阶段主要是利用Leader前一个附页获得的最新提议历史，同步集群中所有的副本。同步完成之后准Leader才会成为真正的Leader。
4、Broadcast（广播阶段）：到了这个阶段，Zookeeper集群才能正式对外提供事务服务，并且Leader可以进行消息广播。同时如果有新的节点加入，还需要对新节点进行同步。