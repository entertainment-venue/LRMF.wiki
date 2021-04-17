# 相关概念
源码 + 解释的方式阐述概念

// etcd/clientv3/concurrency/session.go  
// Session represents a lease kept alive for the lifetime of a client.  
// Fault-tolerant applications may use sessions to reason about liveness.  

对于session的使用者，可以认为是将自己暴露给其他peer的方式，限定时间内没有和etcd没有做互动，etcd会干掉当前进程的节点，其他peer（例如：集群中的leader角色）会watch到这个event。

session用`v3.LeaseID`作为唯一标识。
# 竞争leader的机制
进程节点竞争leader的流程如下：
* 利用tx机制，创建/获取`pfx + leaseId`这个etcd节点。如果自己尝试创建的这个节点已经存在，把竞争携带的`val`更新到当前节点中，更新的动作也使用tx，保证节点能够识别并行/并发的进程/goroutine同时更新该节点（leaseId由etcd分配给特定进程，所以大概率是防止当前go进程的并发`Campaign`设计，用tx为sdk使用者在功能和设计上做更多保证）。
* 创建节点成功后，会按照`v3.WithLastCreate(), v3.WithMaxCreateRev(maxCreateRev)`获取最新的**需要判断**的create的kv。需要判断是指：排除掉当前刚创建的kv之外是否能够获取到**其他排在前面**的kv，如果没有就认为我是leader，其他节点按照同样的方式做判断。

第一个tx相当于是做一个入队操作，队列按照create revision排列，队头是leader，依次做backup。这个机制避免[惊群效应](https://en.wikipedia.org/wiki/Thundering_herd_problem)。

关于[split-brain](https://en.wikipedia.org/wiki/Split-brain_(computing))的描述参考：[etcd文档](https://etcd.io/docs/v3.4/op-guide/failures/)，对于sdk使用者，我们认为etcd帮我们解决掉了这个问题。

# 相关文档
https://github.com/etcd-io/etcd/blob/v3.4.15/Documentation/learning/why.md  
https://fpj.systems/2016/02/10/note-on-fenci  
https://github.com/etcd-io/etcd/issues/11457  
https://jepsen.io/analyses/etcd-3.4.3  
https://www.projectcalico.org/using-etcd-for-elections/  
https://cloud.tencent.com/developer/article/14584  