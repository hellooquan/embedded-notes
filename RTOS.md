一、任务状态
    1.就绪态
    2.运行态
    3.挂起态
    4.阻塞态

二、任务调度
```
    1.抢占式调度
        时间片轮转调度
            #define configUSE_PREEMPTION  1     是否启用抢占式调度
            #define configUSE_TIME_SLICING 1    开启时间片轮转切换
    2.协作式调度
    3.任务饥饿
```
```
    优先级反转问题
        高优先级任务因为等待低优先级任务占用的资源，导致高优先级任务无法运行，而中优先级任务反而先运行的现象。
        简单来说，就是本来高优先级任务应该先执行，却因为资源竞争，被低优先级任务间接阻碍了。

    举个例子
        假设有三个任务：
        任务	优先级	作用
        Task_H	3（高）	读取传感器
        Task_M	2（中）	数据处理
        Task_L	1（低）	LCD 显示

        三个任务都需要访问同一个共享资源，例如 I2C 总线。
        假设使用互斥锁保护 I2C 总线。
        执行过程如下：
        第一步：低优先级任务获得互斥锁
            Task_L 正在使用 I2C 总线，获得了互斥锁。
        第二步：高优先级任务需要使用 I2C 总线
            Task_H 尝试获取互斥锁，但锁已经被 Task_L 占用。
            因此 Task_H 进入阻塞状态，等待 Task_L 释放互斥锁。
        第三步：中优先级任务开始运行
            此时 Task_M 进入 Ready 状态。
            由于 Task_M 的优先级高于 Task_L，因此 Task_M 抢占 Task_L。
            Task_L 无法继续执行，也就无法释放互斥锁。
        第四步：出现优先级反转
            虽然 Task_H 的优先级最高，但是它一直在等待 Task_L 释放互斥锁。
            而 Task_L 又被 Task_M 抢占。
        于是出现：
        - Task_H：高优先级，却无法运行。
        - Task_M：中优先级，正在运行。
        - Task_L：低优先级，却掌握着高优先级任务需要的资源。
        这就是优先级反转。

    如何解决优先级反转？
        FreeRTOS 使用一种机制解决这个问题，叫做：
        优先级继承（Priority Inheritance）。
        它的核心思想是：
        当高优先级任务等待低优先级任务持有的互斥锁时，暂时提高低优先级任务的优先级。

    还是刚才的例子：
        1. Task_L 持有互斥锁。
        2. Task_H 尝试获取互斥锁，因为锁被占用，所以进入阻塞状态。
        3. FreeRTOS 暂时将 Task_L 的优先级提升到 Task_H 的优先级。
        4. 此时 Task_M 即使就绪，也不能抢占 Task_L。
        5. Task_L 继续执行，直到释放互斥锁。
        6. Task_H 获得互斥锁，开始运行。
        7. Task_L 恢复原来的优先级。

    解决方法：
        1.优先级继承
        2.优先级天花板
        3.避免长时间持有锁、拆分临界区

    总结笔记
            概念	            含义
        优先级反转	高优先级任务被低优先级任务间接阻碍
        产生原因	低优先级任务持有共享资源，中优先级任务抢占它
        解决机制	优先级继承
        实现方式	使用 FreeRTOS 互斥锁
        优先级继承	暂时提高持锁任务的优先级
```
    

三、任务间通信与同步
    1.消息队列
    2.信号量（二值信号量、计数信号量）
    3.互斥锁
    4.事件标志组
    5.任务通知
    6.临界区与挂起调度器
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