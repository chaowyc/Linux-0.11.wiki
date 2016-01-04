### 进程轨迹的跟踪和统计
*by chaowyc, ITX351*

#### 关键字：**PCB**  **进程切换** **fork()** **schedule()**

### 实验分析
#### 进程状态分析
linux0.11中一共有五种状态，宏定义详见linux/include/linux/sched.h文件

<pre><code>
1. TASK_RUNNING                   0
2. TASK_INTERRUPTIBLE             1
3. TASK_UNINTERRUPTIBLE           2
4. TASK_ZOMBIE                    3
5. TASK_STOPPED                   4
</code></pre>


TASK_RUNNING  进程处于运行或者就绪状态。linux0.11中新建态，运行态和就绪态为同一状态，运行态和就绪态的区别在于是否分配了时间片。

TASK_INTERRUPTIBLE  进程处于可中断等待状态
TASK_UNINTERRUPTIBLE 进程处于不可中断等待状态
以上两种状态都表明进程处于等待状态，唯一的区别在于唤醒的方式不同，可中断等待状态可以由所等待的信号唤醒，也可由wake_up()唤醒。不可中断等待状态只能由wake_up()唤醒。

TASK_ZOMBIE  进程处于僵死状态，停止运行，等待父进程对其PCB资源占用的回收。
TASK_STOPPED 进程已经停止运行。

进程处于TASK_ZOMBIE 状态时，其所占用的资源(除其本身PCB所占用的内存页)均已回收，但是还没有给父进程发送子进程终止信号SIGCHLD。当进程进行调度时发现进程状态为TASK_ZOMBIE，那么就给其父进程发送子进程终止信号SIGCHLD，由其父进程回收PCB所占用的内存页，然后重新调度。父进程一般调用系统调用waitpid()来等待子进程的结束，然后回收子进程所占用的资源。

linux0.11中，除进程0外，其他所有的进程均由父进程产生，系统初始化的时候，会产生进程0，进程0通过fork()产生进程1，然后由进程1产生其他进程。进程1的生命周期为从创建到操作系统退出整段时间，操作系统工作时，进程1是不会消亡的，此外进程1为所有状态为TASK_ZOMBIE的父进程，根据POSIX.1的要求，若父进程已经先行终止，则子进程应该被进程1收容，所以每一个状态为TASK_ZOMBIE的进程都会有一个父进程。

#### 状态转移分析
新建 -> 就绪
linux0.11中，新建态和就绪态为同一个状态，通过fork()产生一个子进程，fork()会调用copy_process()函数，分析copy_process()函数可知，子进程会复制一份父进程的PCB，代码段，数据段，页目录项，页表项等，所以在本次实验中，process.log文件只需在进程0中打开一次即可，因为所有的子进程都会继承它。

就绪 -> 运行

linux0.11中就绪态和运行态也用同一种状态标识，代码实现上区别这两种状态，是通过schedule()函数调度获得cpu的控制权，一旦获得cpu的控制权，就为运行态，否则为就绪态。

运行 -> 就绪

通过schedule()函数调度，时间片用完的进程将会被其他进程抢占，失去cpu的控制权，从而逻辑上由运行态转为就绪态。

运行 -> 等待

linux0.11中，进程由运行态转为等待状态有这样几种情况：
主动暂停，由系统调用sys_pause()控制。
不可中断睡眠，由系统调用 sleep_on()控制。
可中断睡眠， 由系统调用 interruptible_sleep_on()控制。
父进程等待子进程退出， 由系统调用sys_waitpid()控制。

等待 -> 就绪

对于可中断睡眠状态的进程可以通过信号值来唤醒，也可通过wake_up()显示唤醒。对不可中断睡眠状态的进程只能通过wake_up()显示唤醒。

退出

进程运行结束，或者人为的杀死，就会转为僵死状态，处于僵死状态的进程会在调度时候被释放回收。

通过以上分析，linux0.11中状态转移图为：
![state](http://i.imgur.com/NXbsLS9.jpg)

为了逻辑上清晰，区分了新建态，就绪态，和运行态。

所以本次实验将要修改的代码有：
fork.c中的copy_process函数；sched.c中的schedule函数、sys_pause函数、sleep_on函数、interruptible_sleep_on函数、wake_up函数；exit.c中的do_exit函数、sys_waitpid函数。

### 进程切换点分析与修改
#### fork.c copy_process()函数
位置：linux/kernel
对应状态转移：新建态 就绪态 运行态。
先将新建的进程状态置为不可中断状态，因为此时还没有给新建的子进程PCB初始化，为了防止在PCB初始化过程中被调度，所以一开始置为不可中断。接着当PCB初始化完毕，会将子进程的状态置为运行态，此时表明子进程创建完毕，由前面介绍可知，新建态 就绪态 运行态为同一状态，所以此时要写两条记录：新建和就绪。
<pre><code>p = (struct task_struct *) get_free_page();
	if (!p)
		return -EAGAIN;
	task[nr] = p;
	*p = *current;	/* NOTE! this doesn't copy the supervisor stack */
	p->state = TASK_UNINTERRUPTIBLE;
	.
	.
	.
	p->start_time = jiffies;
	.
	.
	.
	set_tss_desc(gdt+(nr<<1)+FIRST_TSS_ENTRY,&(p->tss));
	set_ldt_desc(gdt+(nr<<1)+FIRST_LDT_ENTRY,&(p->ldt));
	fprintk(3, "%ld\t%c\t%ld\n", last_pid, 'N', jiffies); //向log文件输出
	fprintk(3, "%ld\t%c\t%ld\n", last_pid, 'J', jiffies); //向log文件输出
	p->state = TASK_RUNNING;	/* do this last, just in case */
	return last_pid;
</code></pre>

#### sched.c schedule()函数

schedule()负责从队列中选择一个将要运行的进程。
添加的代码有两部分：
1. 如果当前等待的进程所等待的信号被置位且当前进程处于可中断等待状态，则将其置为就绪态，所以此时添加一条记录。
2. 在修改被调度到的进程时要对上一个运行的进程状态进行判断，如果上一个（即current）进程此时的状态是就绪态（TASK_RUNNING），则说明上一个进程是被抢占的（可能是时间片用完，或其他进程的优先级提高），则也要记录上一个进程的状态改变，由运行态变成就绪态。
<pre><code>void schedule(void)
{
	int i,next,c;
	struct task_struct ** p;
/* check alarm, wake up any interruptible tasks that have got a signal */
	for(p = &LAST_TASK ; p > &FIRST_TASK ; --p)
		if (*p) {
			if ((*p)->alarm && (*p)->alarm < jiffies) {
					(*p)->signal |= (1<<(SIGALRM-1));
					(*p)->alarm = 0;
				}
			if (((*p)->signal & ~(_BLOCKABLE & (*p)->blocked)) &&(*p)->state==TASK_INTERRUPTIBLE)
			{
				if((*p)->state != TASK_RUNNING)
                    fprintk(3,"%ld\t%c\t%ld\n",(*p)->pid,'J',jiffies);
				(*p)->state=TASK_RUNNING;
			}
		}
/* this is the scheduler proper: */
	while (1) {
		c = -1;
		next = 0;
		i = NR_TASKS;
		p = &task[NR_TASKS];
		while (--i) {
			if (!*--p)
				continue;
			if ((*p)->state == TASK_RUNNING && (*p)->counter > c)
				c = (*p)->counter, next = i;
		}
		if (c) break;
		for(p = &LAST_TASK ; p > &FIRST_TASK ; --p)
		if (*p)
				(*p)->counter = ((*p)->counter >> 1) +(*p)->priority;
	}
	if(task[next]->pid != current->pid)
    {
        if(current->state == TASK_RUNNING)
        {
            fprintk(3,"%ld\t%c\t%ld\n", current->pid, 'J', jiffies);
        }
        fprintk(3,"%ld\t%c\t%ld\n", task[next]->pid, 'R', jiffies);
    }
	switch_to(next);
}
</code></pre>


#### sys_pasue()
这个函数是进程主动进行等待，让出CPU，然后让系统进行进程调度。

<pre><code>int sys_pause(void)
{
	if(current->state != TASK_INTERRUPTIBLE)
        fprintk(3,"%ld\t%c\t%ld\n", current->pid, 'W', jiffies);
	current->state = TASK_INTERRUPTIBLE;
	schedule();
	return 0;
}
</code></pre>


####  sleep_on & interruptible_sleep_on
两个函数类似，一个用于可中断，一个用于不可中断。

<pre><code>void sleep_on(struct task_struct **p)
{
	struct task_struct *tmp;
	if (!p)
		return;
	if (current == &(init_task.task))
		panic("task[0] trying to sleep");
	tmp = *p;
	*p = current;
	if(current->state != TASK_UNINTERRUPTIBLE)
        fprintk(3,"%ld\t%c\t%ld\n",current->pid,'W',jiffies);
	current->state = TASK_UNINTERRUPTIBLE;
	schedule();
	if (tmp)
	{
		if(tmp->state != 0)
            fprintk(3,"%ld\t%c\t%ld\n",tmp->pid,'J',jiffies);
		tmp->state=0;
	}
}
</code></pre>


#### wake_up()
用于唤醒进程

<pre><code>void wake_up(struct task_struct **p)
{
	if (p && *p) {
		if((**p).state !=0)
            fprintk(3,"%ld\t%c\t%ld\n",(**p).pid,'J',jiffies);
		(**p).state=0;
		*p=NULL;
	}
}
</code></pre>


#### do_exit()
处理僵死状态的进程

<pre><code>int do_exit(long code)
{
	int i;
	free_page_tables(get_base(current->ldt[1]),get_limit(0x0f));
	free_page_tables(get_base(current->ldt[2]),get_limit(0x17));
	
		for (i=0 ; i<NR_TASKS ; i++)
		if (task[i] && task[i]->father == current->pid) {
			task[i]->father = 1;
			if (task[i]->state == TASK_ZOMBIE)
				/* assumption task[1] is always init */
			(void) send_sig(SIGCHLD, task[1], 1);
		}
	for (i=0 ; i<NR_OPEN ; i++)
		if (current->filp[i])
			sys_close(i);
	iput(current->pwd);
	current->pwd=NULL;
	iput(current->root);
	current->root=NULL;
	iput(current->executable);
	current->executable=NULL;
	if (current->leader && current->tty >= 0)
		tty_table[current->tty].pgrp = 0;
	if (last_task_used_math == current)
		last_task_used_math = NULL;
	if (current->leader)
		kill_session();
	current->state = TASK_ZOMBIE;
	fprintk(3, "%ld\t%c\t%ld\n", current->pid, 'E', jiffies);
	current->exit_code = code;
	tell_father(current->father);
	schedule();
	return (-1);	/* just to suppress warnings */
}
</code></pre>


#### sys_waitpid()
父进程等待子进程结束

<pre><code>if (flag) {
		if (options & WNOHANG)
			return 0;
		current->state=TASK_INTERRUPTIBLE;
		fprintk(3, "%ld\t%c\t%ld\n", current->pid, 'W', jiffies);
		schedule();
		if (!(current->signal &= ~(1<<(SIGCHLD-1))))
			goto repeat;
		else
			return -EINTR;
	}
</code></pre>

### 调度算法的修改
修改时间片即可，由老师提示可知 count priority的初值为15个系统滴答，而系统滴答的定义老师也给出了具体解释和位置。
最简单的修改方法就是修改 HZ的值即可。


### 编写样本程序

<pre><code>int main(int argc, char * argv[])
{
	if(!fork())
	{
		cpuio_bound(10, 1, 0);
	}
	if(!fork())
	{
		cpuio_bound(10, 0, 1);
	}
	if(!fork())
	{
		cpuio_bound(10, 1, 1);
	}
	if(!fork())
	{
		cpuio_bound(10, 1, 9);
	}
	return 0;
}
</code></pre>


### 数据收集

在linux0.11 依次运行 process->eixt->sync，即可收集到修改时间片前的log和修改时间片之后的log。
收集数据如下：

<pre><code>1	N	48 新建进程1
1	J	48 进程1就绪
0	J	48 
1	R	48 进程0被进程1抢占
2	N	49 进程1生成进程2
2	J	49
1	W	49 进程1主动等待
2	R	49 进程2运行
3	N	64
3	J	64
2	J	64
3	R	64
3	W	68
2	R	68
2	E	73
1	J	73
1	R	73
4	N	74
4	J	74
</code></pre>

### 问题回答

**1. 结合自己的体会，谈谈从程序设计者的角度看，单进程编程和多进程编程最大的区别是什么？**

并发技术，是可以让计算机在同一时间同时执行多条任务的技术。多线程、多进程技术都满足并发。多进程编程主要内容包括进程控制和进程之间的通信。单进程（单线程或多线程）模型采用全异步的模式处理请求，做到高并发量、高吞吐量。多进程相对于多线程，优势在于任务独立。线程崩溃会影响整个进程，其他线程也无法继续进行。多进程编程则不受其他任务影响。多进程的资源分配方案相比单进程更自由，而任务间的通信也更复杂。

**2. 你是如何修改时间片的？仅针对样本程序建立的进程，在修改时间片前后，log文件的统计结果（不包括Graphic）都是什么样？结合你的修改分析一下为什么会这样变化，或者为什么没变化？**

修改了include/linux/sched.h中HZ 的值。HZ分别为100和200。

log1 HZ = 100
<pre><code>(Unit: tick)
Process   Turnaround   Waiting   CPU Burst   I/O Burst
      0         3517        67           8          73
      1           26         0           2          24
      2           24         4          20           0
      3         3003         0           4        2999
      4         4199        73          61        4065
      5            3         1           2           0
      6            7         1           6           0
      7            3         0           3           0
      8          744         7          29         708
      9            3         1           2           0
     10          216         2          13         201
     11           50         0          50           0
     12           93         0          93           0
     13           23         1          22           0
     14           36         0          36           0
     15            3         1           2           0
     16            5         0           5           0
     17          667       307         360           0
     18          695        62           0         633
     19          695       255         229         210
     20          605       185         100         320
     21           47        45           2           0
     22            0         0           0           0
Average:      637.57     44.00
Throughout: 0.54/s 
</code></pre>
log2 HZ = 200
<pre><code>(Unit: tick)
Process   Turnaround   Waiting   CPU Burst   I/O Burst
      0         6091       134          55         220
      1           52         0           3          49
      2           49         8          41           0
      3         6004         0           8        5996
      4         8869       103         126        8640
      5            6         1           5           0
      6           12         1          11           0
      7            6         1           5           0
      8          440         2          46         392
      9            6         0           6           0
     10          433         1          27         405
     11          102         1         101           0
     12          187         1         186           0
     13           47         1          46           0
     14           73         1          72           0
     15            6         1           5           0
     16           10         1           8           0
     17         1155       599         556           0
     18         1074        37           0        1037
     19         1132       542         379         211
     20         1011       401         200         410
     21           51        46           5           0
     22           16        16           0           0
Average:     1166.61     82.52
Throughout: 0.51/s
</code></pre>

#### 分析数据
观察上述两组数据，可以看出：第一，系统中进程0、1以及shell进程是占用系统最多的进程，也是系统中必须存在的进程，也可以得出实际上系统大部分时间都在等待中。第二，每10ms产生一次中断改为每5ms产生一次中断，平均运行滴答数、等待滴答数都扩大到了大约二倍。每秒平均运行的进程数基本不变。由于操作时间不同，造成的数据结果也不一致。
