一、任务状态
    1.就绪态
    2.运行态
    3.挂起态
    4.阻塞态

二、任务调度
    1.抢占式调度
        时间片轮转调度
            #define configUSE_PREEMPTION  1     是否启用抢占式调度
            #define configUSE_TIME_SLICING 1    开启时间片轮转切换
    2.协作式调度
    3.任务饥饿

    优先级反转问题：
        高优先级任务因为等待低优先级任务占用的资源，导致高优先级任务无法运行，而中优先级任务反而先运行的现象。
        简单来说，就是本来高优先级任务应该先执行，却因为资源竞争，被低优先级任务间接阻碍了。
    解决方法：
        1.优先级继承
        2.优先级天花板
        3.避免长时间持有锁、拆分临界区

三、任务间通信与同步
    1.队列
    2.信号量（二值信号量、计数信号量）
    3.互斥锁
    4.事件标志组
    5.任务通知
中断与 FreeRTOS
    中断中不能随意调用普通任务 API，需要使用带 FromISR 后缀的 API。
内存管理
    heap_1	只分配，不释放
    heap_2	可以分配和释放，可能产生碎片
    heap_3	使用标准 C 库 malloc/free
    heap_4	可以分配和释放，支持合并相邻空闲块
    heap_5	支持多个不连续内存区域

四、FreeRTOS 常见配置
    在 FreeRTOSConfig.h 中配置系统参数。
            宏	                           作用
    configUSE_PREEMPTION	        是否启用抢占式调度
    configTICK_RATE_HZ	            系统时钟节拍频率
    configMAX_PRIORITIES	        最大任务优先级数量
    configMINIMAL_STACK_SIZE	    最小任务栈大小
    configTOTAL_HEAP_SIZE	        FreeRTOS 堆大小
    configUSE_MUTEXES	            是否启用互斥锁
    configUSE_COUNTING_SEMAPHORES	是否启用计数信号量
    configUSE_TIMERS	            是否启用软件定时器