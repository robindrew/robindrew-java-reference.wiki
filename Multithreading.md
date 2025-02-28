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

## Locking
To prevent two threads from executing the same piece of code, we using locking or _synchronization_.

### Synchronized
For simple situations we can use the synchronized keyword on a method or within a method.
```java

private volatile int counter;

// This method is implicitly synchronized on 'this'
public synchronized void increment() {
   counter++;
}

// Or we can explicitly synchronize on 'this'
public void increment() {
   synchronized(this) {
      counter++;
   }
}
```

Unfortunately synchronization like this is quite simple and restrictive and can result in poor performance.

### ReentrantLock
Instead we can uses lock objects which provide much greater flexibility.

```java
private final Lock lock = new ReentrantLock();

public void increment() {
   lock.lock();
   try {
      counter++;
   } finally {
      lock.unlock();
   }
}

```
Although this is much more verbose, it is very flexible in usage as the lock does not need to be locked and unlocked in the same method

### ReentrantReadWriteLock
The greatest flexibility is afforded by the [ReentrantReadWriteLock](https://docs.oracle.com/en/java/javase/23/docs//api/java.base/java/util/concurrent/locks/ReentrantReadWriteLock.html). It provides two locks, a read lock that allows thread-safe simultanious access for any number of threads, and an associated write lock which allows only single-threaded access.

```java
private final ReentrantReadWriteLock lock = new ReentrantReadWriteLock();

private int counter = 0;

// Any number of threads can access this simultaniously (unless the write lock is active)
public int get() {
   lock.readLock().lock();
   try {
      return counter;
   } finally {
      lock.readLock().unlock();
   }
}

// Only a single thread can access this method (and it blocks all write lock access until complete)
public void increment() {
   lock.writeLock().lock();
   try {
      counter++;
   } finally {
      lock.writeLock().unlock();
   }
}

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

## Atomic Variables
Use of locking when threads interact with shared data is _expensive_. There is however a lock-free mechanism to update shared data that provides thread-safe atomic operations.

The [Atomic Operations](https://docs.oracle.com/en/java/javase/23/docs/api/java.base/java/util/concurrent/atomic/package-summary.html) package contains a number of variables that are lock-free, including:

| Description | Code |
| --- | --- |
| A primtive int | [AtomicInteger](https://docs.oracle.com/en/java/javase/23/docs/api/java.base/java/util/concurrent/atomic/AtomicInteger.html) |
| A primitive long | [AtomicLong](https://docs.oracle.com/en/java/javase/23/docs/api/java.base/java/util/concurrent/atomic/AtomicLong.html) |
| A primitive boolean | [AtomicBoolean](https://docs.oracle.com/en/java/javase/23/docs/api/java.base/java/util/concurrent/atomic/AtomicBoolean.html) |
| An Object reference | [AtomicReference](https://docs.oracle.com/en/java/javase/23/docs/api/java.base/java/util/concurrent/atomic/AtomicReference.html) | A primitive int array | [AtomicIntegerArray](https://docs.oracle.com/en/java/javase/23/docs/api/java.base/java/util/concurrent/atomic/AtomicIntegerArray.html) |
| A primitive long array | [AtomicLongArray](https://docs.oracle.com/en/java/javase/23/docs/api/java.base/java/util/concurrent/atomic/AtomicLongArray.html) |
| An Object reference array | [AtomicReferenceArray](https://docs.oracle.com/en/java/javase/23/docs/api/java.base/java/util/concurrent/atomic/AtomicReferenceArray.html)|
