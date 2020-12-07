![ptScheduler](https://github.com/vishnumaiea/ptScheduler/blob/main/assets/ptScheduler-Logomark-01-PNG-1_4.png)

##  Description

**Pretty tiny Scheduler** or **ptScheduler** is a non-preemptive task scheduler library for Arduino that helps you to write **non-blocking periodic tasks** easily and effectively without using ordinary delay routines or using `millis()` function on your own.

Under the hood, ptScheduler uses the native `millis()` implementation. The `millis()` function is a timer based **ISR** (Interrupt Service Routine) that increments a global counter variable (32-bit unsigned integer) every millisecond.

When you create a new ptScheduler object, you can specify the **time intervals** and **execution modes**. All the class member variables and functions are public and that gives you full control over your tasks, allowing dynamically changing the behavior of the task.

To run a task, just enclose the **`call()`** function inside any **conditional statements**, either inside your infinite loop or inside a function. For example,

```cpp
if (myTask.call()) {
  //your code
}
```

Every time you invoke the `call()` function, it checks if the elapsed time is larger than the preset interval. If yes, `call()` will return `true` and cause the code under the conditional block to be executed once.

###  Advantages
1. Write non-blocking periodic tasks with any number of custom length intervals and iterations.

2. Custom pre-delay before task execution.

3. There exists many task schedulers and RTOSs for microcontroller platforms. Some of them are hard to use, and consume a good amount of your flash and RAM. But ptScheduler is a low footprint library without any advanced features but allows you to write periodic tasks easily.

4. Write clean and intuitive code.

5. There is no overhead of context switching, callbacks, or intensive dynamic memory management. ptScheduler uses just enough state variables to run your tasks, and is executed by invoking a single `call()` function.

6. The order of execution of tasks is fixed and **deterministic**. For example if two tasks get their interval times elapsed around the same time, the task that appears first on your code will be executed first. There is no concept of dynamic queues or priorities.

7. Dynamically change the behavior of a task by manipulating the state variables and counters.

8. ptScheduler can be stripped down to remove all unwanted modes and thus reduce code size.

9. ptScheduler tasks can coexist with preemptive RTOS tasks (such as FreeRTOS tasks).

10. ptScheduler is safe from **millis() overflow** issues.

###  Limitations

1. ptScheduler is not a replacement for a proper RTOS and doesn't have advanced features.

2. There is no guarantee your task will be executed at exact intervals. If another task takes a long time to complete, it can delay all other tasks.

3. You have to poll the `call()` function continuously to determine when to run your task.

4. Does not work when interrupts are disabled globally, because doing so will also prevent the `millis()` function from running.

##  Installation

To install ptScheduler to your computer, 
* Method 1 : Using git, clone this repository to your default Arduino `libraries` folder in your root workspace folder.
* Method 2 : Download the repository as a ZIP file and extract it to the `libraries` folder.

If you have Arduino IDE open, restart it. Under `Sketch -> Include Library` you will see the ptScheduler library in the _Contributed libraries_ category. That means the library is installed correctly.

To use the examples, go to `File -> Examples -> ptScheduler` and open an example sketch you like. The basic operation is demonstrated in the **[Hello-World.ino](https://github.com/vishnumaiea/ptScheduler/blob/main/examples/Hello-World/Hello-World.ino)** and **[Basic.ino](https://github.com/vishnumaiea/ptScheduler/tree/main/examples/Basic)** sketches.

## Basic Usage

Let's see how a basic `Hello World` example works.

```cpp
#include "ptScheduler.h"

//create tasks
ptScheduler sayHello = ptScheduler(1000);

//setup function runs once
void setup() {
  Serial.begin(9600);
}

//infinite loop
void loop() {
  if (sayHello.call()) {  //executed every second
    Serial.println("Hello World");
  }

  //add other tasks and non-blocking code here
}
```
In the first line we add the header file. Then we create a new object, instantiating it with a value of **1000 milliseconds**. This creates a new task that will be executed **once every second** for an indefinite period of time, unless you stop it manually.

Every time the loop() function is executed, the `call()` function is invoked. The function checks the elapsed time, and if it elapses 1 second after the last execution, `call()` returns **true**. This means the code inside the conditional block will be executed once. If the time elapsed is less than 1 second at any point, `call()` will return **false**, and the conditional block is skipped.

If you open the serial monitor, you will see `Hello World` printed every second.

## Modes

There are three properties that determine the task mode.

### 1. Oneshot or Spanning

There are two types of tasks - **oneshot** and **spanning**. A oneshot task is executed **once** every recurring interval. See the graph below.

<img src="https://github.com/vishnumaiea/ptScheduler/blob/main/assets/ptScheduler-Task-Types-Oneshot_1.png" alt="ptScheduler Oneshot Task" width="700"/>

For example, every time a oneshot task is executed, you can toggle the state of an LED. This will blink the LED at every interval.

A **spanning task** is a one that is executed repeatedly during an interval. See the graph below.

<img src="https://github.com/vishnumaiea/ptScheduler/blob/main/assets/ptScheduler-Task-Types-Equal-Initerval_1.png" alt="ptScheduler Spanning Task" width="700"/>

Both the tasks shown above have a single interval value of T<sub>i</sub>

### 2. Equal or Unequal Intervals

Tasks are **periodic** or **recurring** and their intervals can be equal or unequal. For example, below is a spanning task with two unequal intervals.

<img src="https://github.com/vishnumaiea/ptScheduler/blob/main/assets/ptScheduler-Task-Types-Unequal-Interval_1.png" alt="ptScheduler Unequal Interval Spanning Task" width="700"/>

pTschdeuler allows you to set any number of intervals of any length. For example, something like below is also possible with 6 interval values of different lengths. Every **interval set** is called an **iteration**. This iteration or pattern can repeat as many times you want.

<img src="https://github.com/vishnumaiea/ptScheduler/blob/main/assets/ptScheduler-Task-Types-Unequal-Interval_2.png" alt="ptScheduler Unequal Interval Spanning Task" width="700"/>

### 3. Periodic/Recurring or Iterated

A task can run for either an indefinite period of time or stop after a number of iterations. You can set the number of iteration for a task using `setIteration()` function. If no iteration was set (`itearations` = 0), it will be a periodic indefinite task.

Depending on these properties, there can be 8 modes.

#### 1. EPO - Equal, Periodic, Oneshot

<img src="https://github.com/vishnumaiea/ptScheduler/blob/main/assets/ptScheduler-Task-Types-EPO_1.png" alt="ptScheduler EPO Task" width="700"/>

This example has a single interval value of T<sub>i</sub>.

Call `setTaskMode(PT_MODE_EPO)` to use this mode.

#### 2. EIO - Equal, Iterated, Oneshot

<img src="https://github.com/vishnumaiea/ptScheduler/blob/main/assets/ptScheduler-Task-Types-EIO_1.png" alt="ptScheduler EIO Task" width="700"/>

This example also has single interval value but it is iterated. After 5 iterations, the task will be either disabled or suspended.

Call `setTaskMode(PT_MODE_EIO)` to use this mode.

#### 3. UPO - Unequal, Periodic, Oneshot

<img src="https://github.com/vishnumaiea/ptScheduler/blob/main/assets/ptScheduler-Task-Types-UPO_1.png" alt="ptScheduler UPO Task" width="700"/>

This example has two intervals T<sub>1</sub> and T<sub>2</sub>.

Call `setTaskMode(PT_MODE_UPO)` to use this mode.

#### 4. UIO - Unequal, Iterated, Oneshot

<img src="https://github.com/vishnumaiea/ptScheduler/blob/main/assets/ptScheduler-Task-Types-UIO_1.png" alt="ptScheduler UIO Task" width="700"/>

This example has two intervals and the iteration is set to 2.

Call `setTaskMode(PT_MODE_UIO)` to use this mode.

#### 5. EPS - Equal, Periodic, Spanning

<img src="https://github.com/vishnumaiea/ptScheduler/blob/main/assets/ptScheduler-Task-Types-EPS_1.png" alt="ptScheduler EPS Task" width="700"/>

This is a spanning task with equal intervals. Iteration is not set and so it repeats indefinitely.

Call `setTaskMode(PT_MODE_EPS)` to use this mode.

#### 6. EIS - Equal, Iterated, Spanning

<img src="https://github.com/vishnumaiea/ptScheduler/blob/main/assets/ptScheduler-Task-Types-EIS_1.png" alt="ptScheduler EIS Task" width="700"/>

This has iterations set to 4.

Call `setTaskMode(PT_MODE_EIS)` to use this mode.

#### 7. UPS - Unequal, Periodic, Spanning

<img src="https://github.com/vishnumaiea/ptScheduler/blob/main/assets/ptScheduler-Task-Types-UPS_1.png" alt="ptScheduler UPS Task" width="700"/>

This spanning task has two unequal intervals T<sub>1</sub> and T<sub>2</sub>.

Call `setTaskMode(PT_MODE_UPS)` to use this mode.

#### 8. UIS - Unequal, Iterated, Spanning

<img src="https://github.com/vishnumaiea/ptScheduler/blob/main/assets/ptScheduler-Task-Types-UIS_1.png" alt="ptScheduler UIS Task" width="700"/>

This spanning task has two unequal intervals T<sub>1</sub> and T<sub>2</sub> and is also iterated.

Call `setTaskMode(PT_MODE_UIS)` to use this mode.


In addition to these, you can set a **skip time** or a **pre-task delay**. You can either express this delay in milliseconds, number of intervals or number of iterations. T<sub>s</sub> is the skip time.

<img src="https://github.com/vishnumaiea/ptScheduler/blob/main/assets/ptScheduler-Task-Types-Skipped_1.png" alt="ptScheduler Skipped Task" width="700"/>

See the next page for detailed explanation of all functions and variables.