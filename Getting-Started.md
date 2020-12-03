![ptScheduler](https://github.com/vishnumaiea/ptScheduler/blob/main/assets/ptScheduler-Logomark-01-PNG-1_4.png)

##  Description

**Pretty tiny Scheduler** or **ptScheduler** is a non-preemptive task scheduler that helps you write **periodic non-blocking tasks** easily and effectively without using ordinary delay routines or using `millis()` function on your own. Under the hood, ptScheduler uses the native `millis()` implementation. The `millis()` function is a timer based **ISR** that increments a global counter variable (unsigned integer) every millisecond. When you create a new ptScheduler object, you can specify the time intervals and execution modes. All the class member variables and functions are public and therefore gives you full control over your tasks, allowing dynamically changing the behavior of the task.

To run a task, just enclose the **`call()`** function inside a **conditional** statement, either inside your infinite loop or inside a function. Every time you invoke the `call()` function, it checks the elapsed time to determine if your task has to be executed. If yes, it will return `true` and cause the code under the conditional block to be executed once.

###  Advantages
1. Write non-blocking periodic tasks with any number of custom length intervals and iterations.

2. Custom pre-delay before task execution.

3. There exists many task schedulers and RTOSs for microcontroller platforms. Some of them are hard to use, and consume a good amount of your flash and RAM. But ptScheduler is a low footprint library without any advanced features but allows you to write periodic tasks easily.

4. Write clean and intuitive code.

5. There is no overhead of context switching, callbacks, or intensive dynamic memory management. ptScheduler uses just enough state variables to run your tasks, and is executed by invoking a single `call()` function.

6. The order of execution of tasks is fixed and **deterministic**. For example if two tasks get their interval times elapsed around the same time, the task that appears first on your code will be executed first. There is no concept of dynamic queues or priorities.

7. Dynamically change the behavior of a task by manipulating the state variables and counters.

8. ptScheduler can be stripped down to remove all unwanted modes and thus reduce code size.

###  Limitations

1. ptScheduler is not a replacement for a proper RTOS and doesn't have advanced features.

2. There is no guarantee your task will be executed at exact intervals. If another task takes a long time to complete, it can delay all other tasks.

3. Does not work when interrupts are disabled globally, because doing so will also prevent the `millis()` function from running.

##  Installation

To install ptScheduler to your computer, 
* Method 1 : Using git, clone this repository to your default Arduino `libraries` folder in your root workspace folder.
* Method 2 : Download the repository as a ZIP file and extract it to the `libraries` folder.

If you have Arduino IDE open, restart it. Under `Sketch -> Include Library` you will see the ptScheduler library in the _Contributed librarie_s category. That means the library is properly installed.

To use the examples, go to `File -> Examples -> ptScheduler` and open a sketch you prefer. The basic operation is demonstrated in the **[Basic.ino](https://github.com/vishnumaiea/ptScheduler/tree/main/examples/Basic)** sketch.

## Usage

To create a new task, you have the following constructors available.

```cpp
ptScheduler (interval);  //default EPO mode (unless you set the iterations)
ptScheduler (mode, interval); //EPO, EIO, UPO, UIO
ptScheduler (mode, interval_1, interval_2);
ptScheduler (mode, interval_list, interval_count);
```

The intervals are specified in milliseconds. If you want to run a task once every second, you should use the **[Equal interval, Periodic, Oneshot]** or the **EPO** mode.

```cpp
ptScheduler sayHello = ptScheduler(1000);
```

`sayHello` is a new object that you can use to invoke the `call()` function anywhere in the code. To do that, enclose the `call()` in any conditional statements. For example,

```cpp
void loop() {
  if (sayHello.call()) {
    Serial.println("Hello World");
  }
}
```

This will print `Hello World` to the serial monitor every second.

