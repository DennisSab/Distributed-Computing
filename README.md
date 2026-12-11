# Concurrent Flight Reservation System (C + Pthreads)

A multithreaded system written in **C with POSIX threads** that produces and manages airline reservations. Hundreds of threads write to shared data structures at the same time, and a controller thread checks after each phase that no reservation was lost, duplicated or put in the wrong place.

Built for the course *Principles of Distributed Computing* (HY-486, University of Crete, Spring 2024).

**Skills shown:** Pthreads, mutexes and condition variables, a custom barrier, concurrent data structures (lock-based stack, two-lock queue, lazy-synchronized sorted linked list), producer/consumer design, correctness checks with invariants, C and Make.

---

## What it does

You start the program with one number **A**. It then creates:

| Threads | How many | What they do |
|---------|----------|--------------|
| **Agencies** | A² | Produce reservations and insert them into flights (Phase 1). |
| **Airlines** | A | Move reservations between flights to balance the load (Phase 2). |
| **Controller** | 1 | Checks that the system is correct after each phase. |

Each airline has one flight. A flight has two shared structures:

- a **stack** of completed reservations, with a fixed capacity (bigger planes for higher flight numbers, from `1.5·A² − (A−1)·A` up to `1.5·A²`),
- a **queue** of pending reservations, used when the stack is full.

In total the system creates **A³** reservations, and the stacks have enough room for all of them. About half the flights overbook and the other half have free seats.

## How it works

**Phase 1: produce reservations**

1. All A² agency threads run in parallel. Agency `X` creates A reservations with numbers `i·A² + X` and sends them to flight `(X−1) mod A`.
2. Each reservation goes on the flight's stack. When the stack is full, it goes into the flight's waiting queue.
3. The agencies wait on a barrier. Then the controller checks:
   - **Stack overflow:** no stack holds more than its capacity.
   - **Total size:** exactly A³ reservations exist.
   - **Keysum:** the sum of all reservation numbers equals `(A⁶ + A³) / 2`.

**Phase 2: balance the flights**

1. Airlines with a non-empty queue move their waiting reservations into a shared **central list**, sorted by reservation number.
2. Airlines with free seats take reservations from the central list and push them onto their own stack, until the stack is full or the central list is empty.
3. A shared counter (`number_of_inserter_airlines`, protected by a mutex) tells the airlines when all inserters have finished.
4. The controller runs the same three checks again, plus a **completion check**: all queues and the central list are empty.

If any check fails, the program prints which one and why, and exits with an error.

### Data structures

| Structure | Used for | Synchronization |
|-----------|----------|-----------------|
| Stack | Completed reservations per flight | One coarse-grained lock |
| Unbounded total queue | Pending reservations per flight | Separate head and tail locks |
| Sorted linked list | Central list (Phase 2) | Per-node locks with a `marked` flag (lazy list) |
| Barrier | Separates the phases | Mutex + condition variable |

## Project structure

```
Project1/
├── main.c            Reads A, creates the threads, runs the two phases
├── init.c            Sets up flights, stacks, queues, central list and barriers
├── makeRes.c         Phase 1: agencies push to stacks or enqueue to queues
├── controlPhase1.c   Controller checks after Phase 1
├── phase2.c          Phase 2: central list insert and remove
├── controlPhase2.c   Controller checks after Phase 2
├── barrier.c         Barrier built from a mutex and a condition variable
├── print.c           Debug helpers to print stacks, queues and the list
├── header.h          Shared structs and function declarations
└── Makefile
```

## Build and run

You need `gcc` and `make` on Linux or macOS.

```bash
cd Project1
make
./project 4        # A = 4 → 4 airlines, 16 agencies, 64 reservations
```

Clean the build with `make clean`.

### Example output (A = 4)

```
Flight 0 :stack overflow check passed(capacity:12,found:12)
Flight 1 :stack overflow check passed(capacity:16,found:16)
Flight 2 :stack overflow check passed(capacity:20,found:16)
Flight 3 :stack overflow check passed(capacity:24,found:16)
total size check passed(expected:64,found:64)
total keysum check passed(expected:2080,found:2080)

 PHASE B ----------------------------

Flight 0 :stack overflow check passed(capacity:12,found:12)
Flight 1 :stack overflow check passed(capacity:16,found:16)
Flight 2 :stack overflow check passed(capacity:20,found:20)
Flight 3 :stack overflow check passed(capacity:24,found:16)
total size check passed(expected:64,found:64)
total keysum check passed(expected:2080,found:2080)
Reservations completion check passed
```

After Phase 2, flight 2 is full: it took the 4 reservations that were waiting in the queue of flight 0.

## Known limitations

Tested with A = 2 to 20 (all checks pass, also over 200 repeated runs). Open issues:

- ThreadSanitizer reports data races: an agency reads the stack size before it takes the lock, and the airlines read the central list head without a lock ([#2](https://github.com/DennisSab/Distributed-Computing/issues/2)).
- The keysum uses 32-bit integers, so the check is not reliable for A ≥ 41 ([#3](https://github.com/DennisSab/Distributed-Computing/issues/3)).
- The program does not check its input. Without an argument it runs with A = 0 ([#4](https://github.com/DennisSab/Distributed-Computing/issues/4)).
- In Phase 2 the inserters work one after the other, and the removers start only after all inserters finish, so the two groups do not overlap ([#5](https://github.com/DennisSab/Distributed-Computing/issues/5)).

## Author

**Ntenis Sampani** · [GitHub](https://github.com/DennisSab)
