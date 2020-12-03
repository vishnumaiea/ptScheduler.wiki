##  Description

**Pretty tiny Scheduler** is a non-preemptive task scheduler that helps you write **periodic tasks** easily and effectively without using ordinary delay routines or using `millis()` function on your own. Under the hood, ptScheduler uses the native `millis()` implementation. The `millis()` function is a timer based **ISR** that increments a global counter variable (unsigned integer) every millisecond. When you create a new ptScheduler object, you can specify the time intervals and execution modes. All the class member variables and functions are public and therefore gives you full control over your tasks, allowing dynamically changing the behavior of the task.

To run a task, just enclose the **`call()`** function inside a **conditional** statement, either inside your infinite loop or inside a function. Every time you invoke the `call()` function, it checks the elapsed time to determine if your task has to be executed. If yes, it will return `true` and cause the code under the conditional block to be executed once.

###  Advantages
1. There exists many task schedulers and RTOSs for microcontroller platforms. Some of them are hard to use, and consume a good amount of your flash and RAM. But ptScheduler is a low footprint library without any advanced features but allows you to write periodic tasks easily.

2. Write clean and intuitive code.

3. There is no overhead of context switching, callbacks, or intensive dynamic memory management. ptScheduler uses just enough state variables to run your tasks, and is executed by invoking a single `call()` function.

4. The order of execution of tasks is fixed and **deterministic**. For example if two tasks get their interval times elapsed around the same time, the task that appears first on your code will be executed first. There is no concept of dynamic queues or priorities.

5. Dynamically change the behavior of a task by manipulating the state variables and counters.

6. ptScheduler can be stripped down to remove all unwanted modes and thus reduce code size.

###  Limitations

1. ptScheduler is not a replacement for a proper RTOS and doesn't have advanced features.

2. There is no guarantee your task will be executed at exact intervals. If another task takes a long time to complete, it can delay all other tasks.

3. Does not work when interrupts are disabled globally, because doing so will also prevent the `millis()` function from running.

##  Installation

To install ptScheduler to your computer, 
* Method 1 : Using git, clone this repository to your default Arduino `libraries` folder in your root workspace folder.
* Method 2 : Download the repository as a ZIP file and extract it to the `libraries` folder.

If you have Arduino IDE open, restart it. Under `Sketch -> Include Library` you will see the ptScheduler library in the Contributed libraries category. That means the library was properly installed.

To use the examples, go to `File -> Examples -> ptScheduler` and open a sketch you prefer.
