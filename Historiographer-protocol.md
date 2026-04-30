The original [Historiographer paper](https://dl.acm.org/doi/10.1145/3618305.3623597) provides the high-level motivation and design.

# Transactions

Transactions are used to execute actions, and also to execute non-reactive read operations in the REPL.  Transactions are implemented using 2-phase commit with locking. We lock each variable and definition used in a transaction, using wait-die to avoid deadlocks.

## Protocol Definition

When executing an action or evaluating an expression in the REPL, the client will begin a transaction, which is assigned a globally unique transaction id `tid`.

### Lock Requests

When reading a variable `v` in the transaction, the client `c` executing the transaction sends a `READ_REQUEST(c, tid, v)` message to the node `s` defining `v`.  If `s` can acquire a read lock on `v`, it will send a `VALUE(tid, v, value, { latest_tid })` back to `c`, where `latest_tid` is the latest transaciton to modify `v`.  Two transactions can acquire read locks on the same variable at the same time.

When reading a definition `d`, the protocol starts out the same way.  After receiving `READ_REQUEST`, however, the node `s` identifies all variables and definitions that `d` depends on and requests a read lock on them using the same READ_REQUEST/VALUE protocol.  When all locks have been acquired for source definitions, `s` replies to `c` with a `VALUE` message. The `VALUE` messages accumulate all the `latest_tid`s into a set.  If one transaction in the set depends on another in the set, the latter is removed for efficiency's sake.  Thus the set of `latest_tid`s is the smallest set of transactions that is sufficient to determine the dependencies of the current transaction.

When writing a variable `v`,  the client `c` executing the transaction sends a `WRITE_REQUEST(c, tid, v)` message to the node `s` defining `v`.  If `s` can acquire a write lock on `v` and send a `VALUE(tid, v, value, { latest_tid })` back to `c` (this allows a write request to also serve as a read).  Only one transaction can acquire a write lock on a given variable at one time.

When the transaction is complete, the client sends a `RELEASE(v, tid)` message back to all the nodes from which it acquired a read lock.  It sends a `WRITE(v, tid, value)` message for each variable that it is writing.  When the nodes receive either message, they release the locks that were acquired.  When a `WRITE` message is received, the variable updates its stored latest modifying transaction.

### Conflicts and Wait-Die Deadlock Prevention

When a lock is requested, if there is no conflicting lock, the request succeeds and a `VALUE` message is sent, as detailed above.  If there is a conflict and all of the transaction id(s) holding the lock are younger in age than the current transaction id, we wait for the lock, and send a `VALUE` message later, when it is acquired.  If any of the transaction id(s) holding the lock is older in age than the current transaction id, we abort the current transaction by sending a `REQUEST_ABORT(tid)` message to the client that holds the lock.  When the client receives a `REQUEST_ABORT` message, it sends `ABORT(tid)` messages to all the nodes where it has acquired (or tried to acquire) a lock.  It then re-tries the transaction with the same transaction id, which will eventually succeed as it will eventually be older than the transactions it competes with.

When a node receives a `ABORT(tid)` message, it releases all locks associated with transaction `tid`.

## Implementation details

Transaction ids are implemented as a pair of a (probabilistically) unique node identifier and a timestamp.  The unique node identifier is ideally an integer based on concatenating bits for the MAC address and process ID, but in practice that's not possible in the browser, so a randomly generated number will do (with high probability).  Eventually, we will enforce uniqueness as part of the protocol for joining a distributed virtual machine, so we don't have to rely on "high probability."

The timestamp is based on wall clock time at a granularity of 1 ms or less.  We make sure the last digit is unique to the local machine by incrementing it if necessary.  Eventually, we will ensure that clocks don't get too far off within the distributed virtual machine, as that would cause problems with transaction priority.

Transaction ids have an *age* that is based on timestamp, with the device identifier used as a tiebreaker.  Age is used only for wait-die synchronization.

After transactions have completed, a partial *dependency* order is determined.  Transaction B depends on Transaction A iff Transaction B reads or writes a variable that Transaction A wrote.

# Reactive updates

## Simple protocol (glitches may occur)

When a `def d` is initialized, the owning node `n` will send a `REQUEST_UPDATES(n, d, { v1 v2 ... d1 d2 ... })` message to any node that contains variables `v1 v2 ...` and definitions `d1 d2 ...` that `d` directly depends on.  When those nodes receive the message, they will add `(n, d)` to the set of definitions to update for each of the variables and definitions in `{ v1 v2 ... d1 d2 ... }`.

When a variable or definition `x` is updated to hold a new value, or when a `REQUEST_UPDATES` message is initially received, the owning node `n` will go through all the `(n, d)` pairs in the dependency list and send a message to n: `UPDATE(x, value)`.

When a definition `d` receives an `UPDATE(x, value)` message, it updates (or initializes) its cached value for `x`.  If it has a cached value for all variables and definitions it depends on, it recomputes the value for `d` and sends `UPDATE` messages onward as specified above.

## Glitch-free protocol (may have livelocks)

**To do: finish me**

Figure out what transactions a given node has to know the orderings for

Updates are delayed until a consistent set of updates has been received.  Define the consistent set, following Historiographer.  Determine what needs to be sent in the messages to make this happen (mainly a set of transactions that an update depends on)  Determine when transactions can safely be forgotten, so that messages don't grow in size without bound.

## Glitch-free and livelock-free protocol

Come up with a way to prevent livelock, or detect and mitigate it when it does occur.

# Data structures

**To do: include reactive update data structures related to glitch freedom and livelock prevention**

For each variable, we store
* the current value
* the lock held, either
  * Empty
  * Write(tid)
  * Read(set of tid)
* a set `{ (n, d) ... }` of nodes and definitions that depend on this variable
* the most recent transaction to modify it

For each definition, we store
* the current value
* the cached value of all variables and definitions it directly depends on
* the expression
* the lock held, either
  * Empty
  * Write(tid)
  * Read(set of tid)
* the set of variables and definitions that it transitively depends on
* information about pending recursive lock requests.  This is a map from `tid` (one of the transaction(s) holding a lock on us) to a set of variables and definitions that we need to hear back from.
* a set `{ (n, d) ... }` of nodes and definitions that depend on this definition

When a client runs a transaction, we store
* the transaction id
* the pending read/write request (if any) and a `Future` to update with success (if the lock is acquired) or failure (if we get a `REQUEST_ABORT` instead)
* the set of locks (directly) held, so we know who to send `RELEASE`/`WRITE`/`ABORT` messages to.
  * the current value
  * the last value written, if any (only for write locks)

Every node must also know
* Its unique node identifier
* The last timestamp used for a transaction ID (to ensure uniqueness)

# Notes

We may consider wound-wait in the future, but it is more complicated to implement and [it is not clear](https://www.cs.emory.edu/~cheung/Courses/554/Syllabus/8-recv+serial/deadlock-compare.html) which performs better in general
