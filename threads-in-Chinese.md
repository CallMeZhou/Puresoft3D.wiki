#线程模型  
Puresoft3D分配了一个线程给顶点处理，将所有剩余线程留给了片元处理。前文已介绍过原因，如果记不清了可以[回去看一眼](https://github.com/CallMeZhou/Puresoft3D/wiki/overview-in-Chinese#%E7%BA%BF%E7%A8%8B%E6%A8%A1%E5%9E%8B)。  
  
顶点处理阶段始于PuresoftPipeline::drawVAO()函数，并且在调用者线程里执行。当该阶段产生了一条扫描线处理信息后（包括栅格坐标、端点插值、步进插值等），会生成一则片元处理任务并送往相应的片元处理线程的队列里继续处理。下图显示了两种线程的关系。  
![](https://bxzf1q.dm2302.livefilestore.com/y3mdjq41h0cIKKym2e5Gj_v87yTinyy3S4aMmY41euT18m4gs88_-4UBriT9TKCNsPwrTARsxzT0Rl0yhhmx_dmpzA0ngZCWkFNn2lWfWRQc7wt0j5r_QnawuTNbgmAXvsB9cE82nk-hyK8P5rygpg0-1Qauxs7n0BQav3fGb_X9Rg?width=579&height=315&cropmode=none)  
一则片元处理任务只包含一条扫描线的信息。例如，假设一个三角形被栅格化为10条扫描线，则将有10则片元处理任务被发送到相应的片元线程里。  
  
为了是并行性最大化，当考虑线程模型时，我主要斟酌了以下三点：  
  
##应该最小化线程同步  
同一时刻不可以允许两个片元线程更新同一片元，如果这种情况将要发生，则线程间不得不进行临界区同步，否则至少深度测试将出错。而如果同步多个线程，意味着它们只能排着队轮流工作，这样就伤害了并行性。  
  
##应该避免FALSE SHARING  
同一时刻，如果两个片元线程分别更新两个不同片元，但它们在内存中的间隔少于64字节（即在同一条高速缓存线里），则此时CPU不得不同步两个核心的相应的高速缓存线的内容，造成额外开销，同样会伤害并行性。  
  
##应该最小化内核级的线程休眠  
虽然在告诉运转的draw-call中，这种情况不会时常发生，但万一某一瞬间片元线程的队列空了，这是如果采用内核同步对象（如信号量）来使线程等待，则将耗费上千个CPU周期（至少Windows系统是这样的），浪费很多宝贵计算资源。  
  
前两个问题很好解决。在想片元线程发送片元处理任务时，只需根据扫描线的行号来映射片元线程号即可，如下公式所示:  
![](https://opdraw.dm2302.livefilestore.com/y3m1s31b3R8o44C1vAs5E7XmvWnvRFLXnuTb8clz3teNiQYiAq0eP8Z4WikW92HYVjsmIt14JA9VwZAdtUe1pAE4sm801JTmMgtdQRbWA1umuARPoD7Om6T2XENvQio7LV6MfId4lWMLobh2NJV-wLMs-J6Ycng2S4WSNueJO3AFA4?width=265&height=27&cropmode=none)  
这样一来，位于特定行号上的片元处理任务只会发送给特定片元线程，或者换句话说，不同片元线程一定在不同的图像行上工作，首先这样就不需要线程间同步，其次false sharing的情况发生的概率会显著减小。（当然还有有可能发生，即当一个线程在更新扫描线y的末尾附近片元，而另一个线程在更新扫描线y+1的开头附近片元的时候）  

对于第三个问题，我在线程任务队列里直接使用了spin waiting来代替内核同步对象，伪码如下：  
```CPP
T* beginPop(void)
{
	while(true)
	{
		if(0 == m_len)
		{
		}
		else
		{
			break;
		}
	}

	return m_queue + m_out;
}

void endPop(void)
{
	if(LEN == ++m_out) // it’s a ring queue…
	{
		m_out = 0;
	}

	InterlockedDecrement(&m_len);
}
```
  
不过现实总是复杂的。有些情形里顶点处理独占一线程还是会显著浪费资源。假如要在画面上画一个大矩形 —— 比如画天空盒（sky box）怎么样？这种情况下，往往那个大矩形就是两个大三角形，总共6个顶点，而且没什么额外属性。这时顶点处理会很快结束工作，进入spin waiting状态，但是片元线程的工作量是巨大的，不会很快结束。这样，顶点处理线程所占用的CPU核心就浪费了。如下图所示：    
![](https://bxwvvw.dm2302.livefilestore.com/y3mo-ly57YUQEpyt_IpdK6tA3L6gGZ9FmHnUgTwMI6bMNnta4ODdH5wFWWTZDn_-pbi--PUQujelRbPTRxRydtkJqxy9RFHfDMpjyxFunFHDs1gsPJGqoaGiwJDrhLuZK6DFMAFefdYJkm5CAogiNKTdUMnHcl7vGLVD4IvVMJVRNY?width=630&height=264&cropmode=none)  
为了解决这一问题，我设计了一个特殊工作模式，启用后另顶点处理线程会均分一个份额的片元处理任务。在它完成了所有顶点处理工作后，会查看自己的片元处理任务队列，如果此时已经有闲下来的片元处理线程，就再次分发出去，否则就自己处理，直到自己的队列为空。这样就把上图中顶点线程浪费的那段时间利用上了。下面伪码描述了这一做法：  
```CPP
Vertex_thread()
{
    For each scanline
    {
        Dispatch fragment tasks to the queues of fragment threads, including the extra queue of its own.
    }

    For each tasks in the extra queue
    {
        Dispatched = false
        For each fragment thread
        {
            If the thread is free
            {
                Dispatch fragment tasks to the thread
                Dispatched = true
            }
        }

        if(not Dispatched) // if all fragment threads are still busy
        {
            Process the task
        }
    }
}
```
实际测试中这种做法确实只在类似惠子天空盒的情况下有显著效果，绘制普通场景物体时性能提升不明显。所以我最终把这种工作模式做成了可选项。  
  
[返回“我们的图形管线”](https://github.com/CallMeZhou/Puresoft3D/wiki/pipeline-in-Chinese)  
  
  
[返回“我们开始吧”](https://github.com/CallMeZhou/Puresoft3D/wiki/letssetoff-in-Chinese)  
[返回总目录](https://github.com/CallMeZhou/Puresoft3D/wiki/Home-in-Chinese)  
  
  
---
*你已经到达本项目WIKI的最后一页了，我很[感x(激+动)]。有什么想对我说的吗？请联系我： [chzhoubj@cn.ibm.com](mailto:chzhoubj@cn.ibm.com)，或者[agedboy@sina.com](agedboy@sina.com)*
