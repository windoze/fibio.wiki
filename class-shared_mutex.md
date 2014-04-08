* <b>Member functions</b>
    + `mutex()`
    + `mutex( const mutex& ) = delete`<br>Constructs the mutex. The mutex is in unlocked state after the call.<br>Copy constructor is deleted.
    + `void lock()`<br>Locks the mutex. If another fiber has already locked the mutex, a call to `lock` will block execution until the lock is acquired.<br>If lock is called by a fiber that already owns the mutex, a `resource_deadlock_would_occur` error condition may be thrown.
    + `bool try_lock()`<br>Tries to lock the mutex. Returns immediately. On successful lock acquisition returns `true`, otherwise returns `false`.<br>If `try_lock` is called by a fiber that already owns the mutex, it always returns `true`.
    + `void unlock()`<br>Unlocks the mutex.<br>The mutex must be locked by the current fiber of execution, otherwise an `operation_not_permitted` error condition may be thrown.
    + `void lock_shared()`
    + `bool try_lock_shared()`
    + `template <class Rep, class Period> bool try_lock_shared_for(const std::chrono::duration<Rep, Period>& rel_time)`
    + `template <class Clock, class Duration> bool try_lock_shared_until(const std::chrono::time_point<Clock, Duration>& abs_time)`
    + `void unlock_shared()`
    + `void lock_upgrade()`
    + `bool try_lock_upgrade()`
    + `template <class Rep, class Period> bool try_lock_upgrade_for(const std::chrono::duration<Rep, Period>& rel_time)`
    + `template <class Clock, class Duration> bool try_lock_upgrade_until(const std::chrono::time_point<Clock, Duration>& abs_time)`
    + `void unlock_upgrade()`
    + `void unlock_upgrade_and_lock()`
    + `void unlock_and_lock_upgrade()`
    + `bool try_unlock_upgrade_and_lock()`
    + `template <class Rep, class Period> bool try_unlock_upgrade_and_lock_for(const std::chrono::duration<Rep, Period>& rel_time)`
    + `template <class Clock, class Duration> bool try_unlock_upgrade_and_lock_until(const std::chrono::time_point<Clock, Duration>& abs_time)`
    + `void unlock_and_lock_shared()`
    + `bool try_unlock_shared_and_lock()`
    + `template <class Rep, class Period>
        bool try_unlock_shared_and_lock_for(const std::chrono::duration<Rep, Period>& rel_time)`
    + `template <class Clock, class Duration>
        bool try_unlock_shared_and_lock_until(const std::chrono::time_point<Clock, Duration>& abs_time)`
    + `void unlock_upgrade_and_lock_shared()`
    + `bool try_unlock_shared_and_lock_upgrade()`
    + `template <class Rep, class Period>
        bool try_unlock_shared_and_lock_upgrade_for(const std::chrono::duration<Rep, Period>& rel_time)`
    + `template <class Clock, class Duration>
        bool try_unlock_shared_and_lock_upgrade_until(const std::chrono::time_point<Clock, Duration>& abs_time)`
