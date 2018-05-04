## 1. introduction
* 尝试过阅读Leslie Lamport的paxos的两篇文章，《The Part-Time Parliament》读了一些就放弃了，《Paxos Made Simple》大部分都读了，里面的证明思路也基本能看懂，过段时间又忘记了。认为有这么几个原因导致我们看paxos论文吃力，一是基本的推理逻辑、数学素养的培养和训练不够，二是英文功底不行，三则Leslie的这两篇论文确实可读性可理解性不高，再者自身积累的经验和分布式知识有限。raft相对paxos的优势：（１）可理解性；（２）容易实现。有paxos基础有助于理解raft，没有也无妨。  
* 趁着近期做kafka优化维护，决定阅读raft论文，断断续续一个月看完了，我把个人觉得感兴趣的部分做些笔记。  

## 2. replicated state machine architecture
* 和zk、chubby一样，集群对外提供的服务是单写多读的模式。  
（1）集群中leader统一负责外部的写入请求，然后同步写操作到follower，保证整个集群数据的唯一性、正确性。  
（2）集群所有机器lead、follower都能对外提供读请求，增加集群可用性、吞吐量，提供一致性的数据访问。  
* 因为所有的节点的日志都是相同顺序保存，那么不同节点根据日志计算出来的最终结果是一致的，而leader对外必须永远保存最新的状态机（state machine）。
![](https://github.com/wuxingdexian/distributed_notes/blob/master/raft/state-machine.png)

## 3. raft consensus algorithm
### 3.1. 状态机（角色）
* raft抽象了三个状态：leader、follower、candidate，三个状态转换如下。raft和paxos的一致性算法模拟了西方政治制度生活过程，可以理解为三个角色，follower是民众，candidate是总统候选人，leader是总统。
![三个角色](https://github.com/wuxingdexian/distributed_notes/blob/master/raft/roles.png)
* raft和paxos算法模型都是从西方民主政治选举制度抽象而来，假如发明人是一个中国人，一致性算法是否会以专制的政治制度为蓝本？有意思的是，论文5.2章节提到了选择leader选举算法时的另一个考虑“等级制度ranking system”，不过最终还是选择了随机化的方法。

### 3.2.2 逻辑时钟（任期，term）
* 时间天然具有全序关系，但直接基于时间控制不合适，raft将时间进行切分成段，按时间先后逐次编号，得到逻辑时钟。
可以理解每个leader有一个任期term。
![term](https://github.com/wuxingdexian/distributed_notes/blob/master/raft/term.png)

* 现在状态机和逻辑时钟（角色+任期）都具备了，下面就看如何正确的进行选举了。
