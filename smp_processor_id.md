## 分析smp_processor_id()

一直以来，我以为`smp_processor_id()`是获取logical cpuid，那么logical cpuid又是在哪里赋值的呢，还是走进代码，先看**include/linux/smp.h**：

```c
#define smp_processor_id()  raw_smp_processor_id()
```

架构相关实现在**arch/sw_64/include/asm/smp.h**：

```c
#define raw_smp_processor_id()  (current_thread_info()->cpu)
```
所以关键是看 `current_thread_info`

```C
register struct thread_info *__current_thread_info __asm__("$8");
#define current_thread_info()  __current_thread_info
```
**arch/sw_64/kernel/entry.S** 定义了各种进入内核的入口，以**entSys**为例：

```assembly
entSys:
     SAVE_ALL
     ldi $8, 0x3fff
     bic $sp, $8, $8
     ldi $4, NR_SYSCALLS($31)
     stl $16, SP_OFF_PT_REGS+24($sp)
     ……
.end entInt
```
寄存器`$8`存的是当前内核栈顶。用户进程并没有机会访问`current_thread_info()->cpu`，只有进入内核才能访问。

在smp环境下，每个cpu核上都有一个idle进程，内核栈即当前cpu上idle进程的栈。idle进程是个percpu变量，定义在**kernel/smpboot.c**：
```c
static DEFINE_PER_CPU(struct task_struct *, idle_threads);
```
该定义只是在内核映像的.data..percpu段为这些`task_struct`指针预留空间，内核启动后要在smp引导阶段对指针所指向的结构体做初始化。boot cpu上的`idle_threads`, 其结构与对应`thread_info`均已在链接时完成分配和大部分初始化工作，内核运行后只需少量的设置。boot cpu要负责创建和初始化secondary cpu的`idle_threads`。boot cpu的执行路径如下:    

```
smp_init -->  idle_threads_init --> idle_init --> fork_idle

fork_idle
    |--> copy_process 
    |        |--> dup_task_struct
    |                    |--> alloc_thread_info_node
    |-->init_idle
             |--> __set_task_cpu
```

`smp_init()`首先调用`idle_threads_init()`进行percpu变量`idle_threads`的初始化，为除`boot_cpu`之外的所有prossible的cpu调用`init_idle()`：

```C
void __init idle_threads_init(void)
{
    unsigned int cpu, boot_cpu;

    boot_cpu = smp_processor_id();

    for_each_possible_cpu(cpu) {
        if (cpu != boot_cpu)
            idle_init(cpu);                                                                 
    }
}
```
`idle_init()`调用`fork_idle()`，`fork_idle()`首先通过`copy_process()`创建新进程的`task_struct`，随后调用`init_idle()`对新进程的`task_struct`进行设置。注意`init_idle()`和`idle_init()`的区别，内核函数的命名真是醉了。

```C
struct task_struct *fork_idle(int cpu)
{      
    struct task_struct *task;
    task = copy_process(CLONE_VM, 0, 0, NULL, &init_struct_pid, 0, 0);
    if (!IS_ERR(task)) {
       init_idle_pids(task->pids);
       init_idle(task, cpu);
    }
    return task;
}
```

`copy_process()`的核心功能是复制一个进程的状态给新的进程，包括寄存器、地址空间、运行环境的配置等等，新进程暂时不会启动。此过程将调用`dup_task_struct()`为派生的idle进程分配`thread_info`，把申请到的栈空间赋给`tsk->stack`，代码如下：

```C
static struct task_struct *dup_task_struct(struct task_struct *orig)
{
    struct task_struct *tsk;
    struct thread_info *ti;
    int node = tsk_fork_get_node(orig);
    int err;

    tsk = alloc_task_struct_node(node);
    if (!tsk)
        return NULL;

    ti = alloc_thread_info_node(tsk, node);
    if (!ti)
        goto free_tsk;

    err = arch_dup_task_struct(tsk, orig);
    if (err)
        goto free_ti;

    tsk->stack = ti;
    /*以下省略*/
 }

```
栈空间已经有了，接下来只需要在对应的位置上赋值，就能正确访问`current_thread_info()->cpu`了。这部分在`init_idle()`中完成。`init_idle()`为指定的cpu设置idle thread，其中会调用`__set_task_cpu()`将cpu的值赋给`task_thread_info(p)->cpu`

```C
static inline void __set_task_cpu(struct task_struct *p, unsigned int cpu)
{
    set_task_rq(p, cpu);
#ifdef CONFIG_SMP
    /*
     * After ->cpu is set up to a new value, task_rq_lock(p, ...) can be
     * successfuly executed on another CPU. We must ensure that updates of
     * per-task data have been completed by this moment.
     */
    smp_wmb();
    task_thread_info(p)->cpu = cpu;
    p->wake_cpu = cpu;
#endif
}
```
`task_thread_info()`的定义在**include/linux/sched.h**里：

```C
#define task_thread_info(task)  ((struct thread_info *)(task)->stack)
```
正是在这里把cpu号写入当前idle thread对应`thread_info`结构的cpu字段。

关于`task_thread_info()`，我们再来看看**arch/sw_64/kernel/smp.c**中的`secondary_cpu_start()`函数。

```C
static int secondary_cpu_start(int cpuid, struct task_struct *idle)
{                                                                                                                                  
    struct percpu_struct *cpu;
    struct pcb_struct *hwpcb, *ipcb;
    unsigned long timeout;
      
    cpu = (struct percpu_struct *)
        ((char*)hwrpb
         + hwrpb->processor_offset
         + cpuid * hwrpb->processor_size);
    hwpcb = (struct pcb_struct *) cpu->hwpcb;
    ipcb = &task_thread_info(idle)->pcb;

    /* Initialize the CPU's HWPCB to something just good enough for
       us to get started.  Immediately after starting, we'll swpctx
       to the target idle task's pcb.  Reuse the stack in the mean
       time.  Precalculate the target PCBB.  */
    hwpcb->ksp = (unsigned long)ipcb + sizeof(union thread_union) - 16;
    ipcb->ksp = (unsigned long)ipcb + sizeof(union thread_union) - 16;
    hwpcb->usp = 0;
    ipcb->usp = 0;
    hwpcb->ptbr = ipcb->ptbr;
    hwpcb->pcc = 0;
    ipcb->pcc = 0;
    hwpcb->asn = 0;
    ipcb->asn = 0;
    hwpcb->unique = virt_to_phys(ipcb);
    ipcb->unique = virt_to_phys(ipcb);
    hwpcb->flags = ipcb->flags;
    hwpcb->res1 = hwpcb->res2 = 0;
    ipcb->res1 = ipcb->res2 = 0;
    /*以下省略*/
```
这里的ipcb表示idle thread的`pcb_struct`，`hwpcb`是alpha的**Hardware Privileged Context Block**，包含在`hwrpb`结构中。这里对`ipcb`和`hwpcb`的设置重复了，我认为没有必要，在hmcode里，swpctx应该只使用ipcb的信息，hwpcb在bootlaoder有用，但只有`hwpcb->unique`有作用，其他字段暂时没用。

## 小结

原本想分析`smp_processor_id()`，最后顺藤摸瓜找到了smp环境下secondary cpu的kernel stack的来源。bootloader里初始的栈空间是人为规划的，比较容易理解。内核运行后，boot cpu在为secondary cpu创建idle进程时把secondary cpu上的kernel stack搞定了。
