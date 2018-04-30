## 1. introduction
* 尝试过阅读Leslie Lamport的paxos的两篇文章，《The Part-Time Parliament》读了一些就放弃了，《Paxos Made Simple》大部分都读了，里面的证明思路也基本能看懂，过段时间又忘记了。认为有这么几个原因导致我们看paxos论文吃力，一是基本的推理逻辑、数学素养的培养和训练不够，二是英文功底不行，三则Leslie的这两篇论文确实可读性可理解性不高，再者自身积累的经验和分布式知识有限。raft相对paxos的优势：（１）可理解性；（２）容易实现。有paxos基础有助于理解raft，没有也无妨。  
* 趁着近期做kafka优化维护，决定阅读raft论文，断断续续一个月看完了，觉得有必要整理笔记，便于学习。  

## 2. replicated state machine architecture
* 和zk、chubby一样，集群对外提供的服务是单写多读的模式。  
（1）集群中leader统一负责外部的写入请求，然后同步写操作到follower，保证整个集群数据的唯一性、正确性。  
（2）集群所有机器lead、follower都能对外提供读请求，增加集群可用性、吞吐量，提供一致性的数据访问。  
* 因为所有的节点的日志都是相同顺序保存，那么不同节点根据日志计算出来的最终结果是一致的，而leader对外必须永远保存最新的状态机（state machine）。
![](https://github.com/wuxingdexian/distributed_notes/blob/master/raft/state-machine.png)

## 3. raft consensus algorithm
### 3.1. 模型-角色
* raft抽象了三个角色：leader、follower、candidate，三个角色的状态转换如下。
![三个角色](https://github.com/wuxingdexian/distributed_notes/blob/master/raft/roles.png)
* raft和paxos算法模型都是从西方民主政治选举借鉴而来，和其总统选举方式本质是一致的。其实

### 3.2.2 模型-任期（term）


