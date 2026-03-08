# Transactions

Transactions are used to execute actions, and also to execute non-reactive read operations in the REPL.  Transactions are implemented using 2-phase commit with locking. We lock each variable and definition used in a transaction, using wait-die to avoid deadlocks.

## Protocol Definition

When executing an action or evaluating an expression in the REPL, the client will begin a transaction, which is assigned a globally unique transaction id `tid`.

### Lock Requests

When reading a variable `v` in the transaction, the client `c` executing the transaction sends a `READ_REQUEST(c, tid, v)` message to the node `s` defining `v`.  If `s` can acquire a read lock on `v` and send a `VALUE(tid, v)` back to `c`.  Two transactions can acquire read locks on the same variable at the same time.

When reading a definition `d`, the protocol starts out the same way.  After receiving `READ_REQUEST`, however, the node `s` identifies all variables and definitions that `d` depends on and requests a read lock on them using the same READ_REQUEST/VALUE protocol.  When all locks have been acquired for source definitions, `s` replies to `c` with a `VALUE` message.

When writing a variable `v`,  the client `c` executing the transaction sends a `WRITE_REQUEST(c, tid, v)` message to the node `s` defining `v`.  If `s` can acquire a write lock on `v` and send a `VALUE(tid, v)` back to `c` (this allows a write request to also serve as a read).  Only one transaction can acquire a write lock on a given variable at one time.

When the transaction is complete, the client sends a `RELEASE(v, tid)` message back to all the nodes from which it acquired a read lock.  It sends a `WRITE(v, tid, value)` message for each variable that it is writing.  When the nodes receive the message, they release the locks that were acquired.

### Conflicts and Wait-Die Deadlock Prevention

When a lock is requested, if there is no conflicting lock, the request succeeds and a `VALUE` message is sent, as detailed above.  If there is a conflict and all of the transaction id(s) holding the lock are younger (greater) than the current transaction id, we wait for the lock, and send a `VALUE` message later, when it is acquired.  If any of the transaction id(s) holding the lock is older (less) than the current transaction id, we abort the current transaction by sending a `REQUEST_ABORT(tid)` message to the client that holds the lock.  When the client receives a `REQUEST_ABORT` message, it sends `ABORT(tid)` messages to all the nodes where it has acquired (or tried to acquire) a lock.  It then re-tries the transaction with the same transaction id, which will eventually succeed as it will eventually be older than the transactions it competes with.

When a node receives a `ABORT(tid)` message, it releases all locks associated with transaction `tid`.

## Implementation details

Transaction ids are implemented as a pair of a (probabilistically) unique device identifier and a timestamp.  The unique device identifier is ideally an integer based on concatenating bits for the MAC address and process ID, but in practice that's not possible in the browser, so a randomly generated number will do.  Eventually, we will enforce uniqueness as part of the protocol for joining a distributed virtual machine.

The timestamp is based on wall clock time at a granularity of 1 ms or less.  We make sure the last digit is unique to the local machine by incrementing it if necessary.  Eventually, we will ensure that clocks don't get too far off within the distributed virtual machine, as that would cause problems with transaction priority.

Transaction ids are ordered lexicographically based on timestamp, with the device identifier used as a tiebreaker.

# Reactive updates

**To do**

# Notes

We may consider wound-wait in the future, but it is more complicated to implement and [it is not clear](https://www.cs.emory.edu/~cheung/Courses/554/Syllabus/8-recv+serial/deadlock-compare.html) which performs better in general
