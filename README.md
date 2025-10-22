# Project Report: Reader-Writer Problem Solution (Java Semaphore Implementation)

**Student:** Elif Oskanbaş  

---

## 1. Introduction

This report documents the solution developed for the **Reader-Writer Problem**, a fundamental synchronization challenge in operating systems.  
The solution is implemented in **Java** using the **Semaphore** concurrency mechanism.  
The primary goal is to manage concurrent access to a shared data resource, ensuring data consistency by adhering to specific access rules.  
This implementation follows the **First Reader-Writer Problem (Reader-Preference)** approach.

---

## 2. Problem Definition

The Reader-Writer Problem dictates the following access rules for shared data:

- **Concurrent Reading:** Multiple reader threads must be allowed to access the data simultaneously.  
- **Exclusive Writing:** If a writer thread is accessing the data, no other thread (reader or writer) may access it.  
- **Synchronization:** Writers must wait for all active readers to finish, and readers must wait if a writer has been granted access.

---

## 3. Design and Implementation (Java Semaphores)

The core of the solution is the **ReadWriteLock** class, which uses two semaphores and a counter to enforce the synchronization rules.

### Key Components

| Component | Type | Initial Value | Purpose |
|------------|------|---------------|----------|
| `rw_mutex` | Semaphore | 1 | Read/Write Control: Provides mutual exclusion for writers and acts as a gate for the first reader to block waiting writers. |
| `mutex` | Semaphore | 1 | Counter Safety: Ensures atomic and thread-safe updates to the shared `readCount` variable. |
| `readCount` | int | 0 | Tracks the number of threads currently performing a read operation. |

---

### Access Mechanism

#### A. Reader Access (`readLock` / `readUnLock`)
- **Acquire:**  
  A reader first acquires `mutex` to safely increment `readCount`.  
  If it is the first reader (`readCount == 0`), it acquires `rw_mutex`, which blocks any waiting writers.  
  It then releases `mutex`.

- **Release:**  
  The reader acquires `mutex` to safely decrement `readCount`.  
  If it is the last reader (`readCount == 0`), it releases `rw_mutex`, allowing blocked writers to proceed.  
  It then releases `mutex`.

#### B. Writer Access (`writeLock` / `writeUnLock`)
- **Acquire:**  
  A writer attempts to acquire `rw_mutex`.  
  If the lock is held by a reader (or group of readers) or another writer, the current writer blocks until `rw_mutex` is released.

- **Release:**  
  The writer simply releases `rw_mutex` upon completion, unblocking a waiting thread (either the first reader or another writer).

---

## 4. Test Cases

The provided `Test.java` class demonstrates thread interaction by initiating multiple reader and writer threads (`Reader 1, 2, 3` and `Writer 1, 2`).

| Scenario | Expected Outcome | Result |
|-----------|------------------|--------|
| **Concurrent Readers** | Multiple reader threads access the resource simultaneously (as shown by overlapping "is reading..." outputs). |  Success |
| **Reader Blocks Writer** | Readers start first. The writer blocks until the last reader releases the lock. |  Success |
| **Writer Blocks All** | Writer starts first. All subsequent readers and writers block until the writer releases the lock. |  Success |

---

## 5. Conclusion

The implementation successfully solves the **Reader-Writer Problem** using **Java semaphores**.  
It effectively ensures **mutual exclusion** for writers while maximizing **concurrency** for readers, adhering strictly to the synchronization constraints required for robust shared data management in a multi-threaded environment.

---
