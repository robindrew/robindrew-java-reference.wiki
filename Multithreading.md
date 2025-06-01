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

private final Object monitor = new Object();
private int counter = 0;

// Only a single thread can execute with a synchronized block (for a given monitor)
public void increment() {
   synchronized(monitor) {
      counter++;
   }
}
```

We can suspend a thread within a synchronized block if it needs to wait for another thread to perform an operation before it can continue by using the wait/notify mechanism.

```java
private final Object monitor = new Object();

// Wait
synchronized(monitor) {
   while(true) {
      // Suspend thread (until notify called by another thread)
      monitor.wait();
      // When notify is called however, we must still check whether or not we must continue to wait (hence the loop)
   }
}

// Notify
synchronized(monitor) {
   // Perform an operation then notify a single waiting thread
   monitor.notify();

   // Alternative perform an operation then notify all waiting threads!
   monitor.notifyAll();
}

```
Unfortunately synchronization like this is quite simple and restrictive and can result in poor performance.

### ReentrantLock
Instead we can uses lock objects which provide much greater flexibility.

```java
private final Lock lock = new ReentrantLock();
private int counter = 0;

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
The greatest flexibility is afforded by the [ReentrantReadWriteLock](https://docs.oracle.com/en/java/javase/23/docs//api/java.base/java/util/concurrent/locks/ReentrantReadWriteLock.html). It provides two locks, a read lock that allows simultanious access for any number of threads, and an associated write lock by contrast only allows access to a single thread at a time (like the synchronized block), while also preventing any other thread aquiring the read lock.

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

### Conditions
The equivalent of wait/notify for locks is called a [Condition](https://docs.oracle.com/en/java/javase/23/docs/api/java.base/java/util/concurrent/locks/Condition.html). You can create more than one for each lock and they provide the same operations.

| Operation | Code |
| --- | --- |
| Wait | `condition.await()` |
| Notify | `condition.signal()` |
| Notify All | `condition.signalAll()` |

See the source code for [LinkedBlockingQueue](https://docs.oracle.com/en/java/javase/23/docs//api/java.base/java/util/concurrent/LinkedBlockingQueue.html) for the classic example of using multiple conditions with a single lock.

### Fairness
In locking, fairness determines whether threads are guaranteed to queue up and aquire a lock in the order they arrived. By default locks are **not** fair as it is more performant. A non-fair lock allows threads to attempt to aquire the lock as they arrive, which means that a thread could _steal_ the lock if it arrives just as the lock is released, regardless of how many other threads are waiting. Fair locking disables this optimisation, ensuring threads only aquire the lock in the order in which they arrived chronologically.

All synchronized blocks are use non-fair locking. Also Locks are non-fair in the default constructor, however an alternative constructor provides the option to enable fairness.

### Reentrancy
Reentrancy is simply the concept of allowing a lock to be aquired more than once by a thread that already holds it. A counter marks how many times the thread has aquired the same lock. Each call to release the lock decrements the counter, but it is only actually released when the counter reaches zero. All locks and the synchronized block are reentrant.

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

The [Executors](https://docs.oracle.com/en/java/javase/23/docs/api/java.base/java/util/concurrent/Executors.html) utility provides a number of static factory methods to create executor services, including:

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

## Flow Control
When multiple threads are executing in parallel, it is often necessary to coordinate between them.

| Description | Code |
| --- | --- |
| [CountDownLatch](https://docs.oracle.com/en/java/javase/23/docs/api/java.base/java/util/concurrent/CountDownLatch.html) | A latch initialised with a counter on which threads wait and which releases all waiting threads when the counter reaches zero |
| [CyclicBarrier](https://docs.oracle.com/en/java/javase/23/docs/api/java.base/java/util/concurrent/CyclicBarrier.html) | Allows threads to be suspended waiting on the barrier until a specific number of threads have arrived, at which point all are released |


