* <b>Member functions</b>
    + `mutex()`
    + `mutex( const mutex& ) = delete`
        - Constructs the mutex. The mutex is in unlocked state after the call.
        - Copy constructor is deleted.
    + `void lock()`<br>Locks the mutex. If another fiber has already locked the mutex, a call to `lock` will block execution until the lock is acquired.<br>If lock is called by a fiber that already owns the mutex, a `resource_deadlock_would_occur` error condition may be thrown.
    + `bool try_lock()`<br>Tries to lock the mutex. Returns immediately. On successful lock acquisition returns `true`, otherwise returns `false`.<br>If `try_lock` is called by a fiber that already owns the mutex, it always returns `true`.
    + `void unlock()`<br>Unlocks the mutex.<br>The mutex must be locked by the current thread of execution, otherwise an `operation_not_permitted` error condition may be thrown.