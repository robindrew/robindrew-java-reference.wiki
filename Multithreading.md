Multithreading is a complicated topic, but it is essential to have an in-depth understanding to be a successful Java developer.

# Thread
A Thread is a fundamental part of the JVM and represents a single 'thread' of execution. A thread executes methods, and maintains a record of the execution stack (which methods are currently executing) as it progresses.

Each thread has it's own dedicated memory called **Stack Memory**. This memory records the execution stack and the primitive variables and object pointers currently active in each method within the stack. The stack memory is limited per thread, and this limit can be set using a JVM parameter (-Xss or -XX:ThreadStackSize).

Each thread of execution is represented by an instance of [Thread](https://docs.oracle.com/en/java/javase/23/docs/api/java.base/java/lang/Thread.html). Running code in parallel can be performed in a number of ways, but ultimately reduces something similar to the following:

```java
Runnable codeToRun = ...
Thread thread = new Thread(codeToRun);
thread.start();
```

## ExecutorService
The [ExecutorService](https://docs.oracle.com/en/java/javase/23/docs/api/java.base/java/util/concurrent/ExecutorService.html) is a useful way to create a pool of one or more threads to execute code in parallel.

```java
// Create a pool of 10 threads
ExecutorService pool = Executors.newFixedThreadPool(10);

// Submit tasks to the pool to run in parallel
// In this case if 10 tasks are already running, additional tasks will be queued for execution
pool.submit(....);

// If we want to finish using the pool, we can shut it down so it won't accept new tasks ...
pool.shutdown();

// ... and wait for all existing tasks to finish
pool.awaitTermination(30, SECONDS);
```

| Description | Code |
| --- | --- |
| A fixed-size thread pool | `Executors.newFixedThreadPool(int threads)` |
| A thread pool with only one thread | `Executors.newSingleThreadExecutor()` |
| An unbounded thread pool that grows as tasks are added | `Executors.newCachedThreadPool()` |
| An unbounded thread pool that can schedule tasks | `Executors.newScheduledThreadPool(int corePoolSize)` |
| An unbounded thread pool that creates a virtual thread per task | `Executors.newVirtualThreadPerTaskExecutor()` |
