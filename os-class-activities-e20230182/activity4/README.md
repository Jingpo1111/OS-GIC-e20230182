# Class Activity 4 — Shared File API

- **Student Name:** [Phai Jingpo]
- **Student ID:** e20230182
- **Partner Name:** [Thea Rosa]
- **Partner Student ID:** [e20230854]
- **Server Machine Owner:** [jingpo-phai]
- **Server IP Address:** 192.168.71.175

---

## Task 1: C++ Before Mutex

![C++ before mutex](screenshots/cpp_before_mutex.png)

- Expected score after 20 total client requests: 20
- Actual score: [your result, e.g. 4]
- What happened: The final score was less than 20. The server creates one thread per client, and many threads read the same old value from `shared_score.txt` during the 200 ms sleep. Each thread added 1 to that old value and wrote it back, so they overwrote each other's updates. The server log also shows the same score printed several times, which means many updates were lost.

---

## Task 2: C++ After Mutex

![C++ after mutex](screenshots/cpp_after_mutex.png)

- Expected score after 20 total client requests: 20
- Actual score: 20
- What changed after adding mutex: `std::lock_guard<std::mutex>` lets only one thread at a time run `update_score()`. Each thread finishes its full read, increment and write before the next thread starts. The server log shows the scores going up one by one from 1 to 20, and every run gives 20.

---

## Task 3: Java Before Synchronized

![Java before synchronized](screenshots/java_before_synchronized.png)

- Expected score after 20 total client requests: 20
- Actual score: [your result, e.g. 6]
- What happened: The result was the same as in C++. Each client is handled in a new `Thread`, and several threads read the file before any of them wrote the new value. They all wrote the same or similar numbers, so updates were lost and the final score was below 20.

---

## Task 4: Java After Synchronized

![Java after synchronized](screenshots/java_after_synchronized.png)

- Expected score after 20 total client requests: 20
- Actual score: 20
- What changed after adding synchronized: `updateScore()` is now `static synchronized`, so a thread must hold the class lock before it can enter the method. Only one thread updates the file at a time, and the other threads wait. The scores go up from 1 to 20 with no repeats, and every run gives 20.

---

## Questions

**1. Why should clients send requests to the server instead of writing the file directly?**

If every client opens and writes the file itself, many separate programs on different machines change the same file without coordinating, and there is no single place to control access. With a server, only one program touches `shared_score.txt`. The server can check requests, control the order of updates, and use one lock to protect the file. Clients also do not need direct access to the server's file system.

**2. Why does the server still have a race condition before mutex or `synchronized`?**

The server creates a new thread for every client, so many threads run `update_score` at the same time. The update has three steps: read, add 1, write. Two threads can both read the same value (for example 5), both add 1, and both write 6, so one update is lost. The 200 ms sleep between the read and the write makes this overlap very likely.

**3. In the C++ fixed version, what does `std::lock_guard<std::mutex>` protect?**

It protects the whole critical section inside `update_score()`: reading the file, sleeping, incrementing, writing the new value, and printing. The lock is taken when `lock_guard` is created and released automatically when the function returns, even if an error happens. Only one thread can be inside this section at a time.

**4. In the Java fixed version, what does `synchronized` protect?**

It protects the whole `updateScore()` method. Because the method is `static synchronized`, it locks on the class object (`ScoreServerSync.class`). Only one thread can run the read, increment and write at a time. The other threads block until the lock is released when the method finishes.

**5. Why is the final score expected to be 20 when Student A sends 10 requests and Student B sends 10 requests?**

The file starts at 0, and each request adds exactly 1. There are 10 + 10 = 20 requests, so 0 + 20 = 20. With proper synchronization no update is lost, so the result is always 20.

**6. What could happen if two separate servers update the same file at the same time?**

The race condition comes back. A mutex or `synchronized` only works inside one process: each server has its own lock and cannot see the other server's lock. The two servers could read the same value and overwrite each other, so updates are lost and the score is wrong. They could even corrupt the file. Fixing this needs a lock shared between processes, such as an OS file lock (`flock`/`FileChannel.lock()`), or a single server or database in charge of the data.

---

## Reflection

Both languages solve the problem the same way: they make the read, modify and write of the file one critical section that only one thread can enter at a time. In C++, I create a `std::mutex` myself and lock it with `std::lock_guard`, which uses RAII to unlock automatically when the scope ends. In Java, I just add the `synchronized` keyword and the JVM handles locking and unlocking with the object's built-in monitor lock. Java is simpler to write, while C++ gives more control, for example over which mutex to use and how large the locked section is.

This activity showed me that putting a server in front of a shared resource is not enough by itself. If the server is multi-threaded, the threads inside it still race. The before versions lost updates, and the bug did not appear on every run because it depends on timing, which makes race conditions hard to find. Any shared resource that many threads read and write must be protected with a lock, and the locked section should cover the full read-modify-write operation.
