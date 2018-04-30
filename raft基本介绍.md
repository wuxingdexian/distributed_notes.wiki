## 1. introduction
>　　尝试过阅读Leslie Lamport的paxos的两篇文章，《The Part-Time Parliament》读了一些就放弃了，《Paxos Made Simple》大部分都读了，里面的证明思路也基本能看懂，过段时间又忘记了。认为有这么几个原因导致我们看paxos论文吃力，一是基本的推理逻辑、数学素养的培养和训练不够，二是英文功底不行，三则Leslie的这两篇论文确实可读性可理解性不高，再者自身积累的经验和分布式知识有限。raft相对paxos的优势：（１）可理解性；（２）容易实现。有paxos基础有助于理解raft，没有也无妨。  
　　趁着近期做kafka优化维护，决定阅读raft论文，断断续续一个月看完了，觉得有必要整理笔记，便于学习。  

## 2. replicated state machine architecture
![](/Users/changgan/Pictures/raft.png)


## 3. raft consensus algorithm

