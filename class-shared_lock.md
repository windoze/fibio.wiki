<b>The class conforms to `std::shared_lock` in C++14</b>
* <b>Member types</b>
    + `mutex_type`: `Mutex`
* <b>Member functions</b>
    + `shared_lock()`
    + `shared_lock( shared_lock&& other )`
    + `explicit shared_lock( mutex_type& m )`
    + `shared_lock( mutex_type& m, defer_lock_t t )`
    + `shared_lock( mutex_type& m, try_to_lock_t t )`
    + `shared_lock( mutex_type& m, adopt_lock_t t )`
    + `template< class Rep, class Period > shared_lock( mutex_type& m, const std::chrono::duration<Rep,Period>& timeout_duration )`
    + `template< class Clock, class Duration > shared_lock( mutex_type& m, const std::chrono::time_point<Clock,Duration>& timeout_time )`
    + `shared_lock& operator=( shared_lock&& other ) `
    + `void lock()`
    + `bool try_lock()`
    + `template< class Rep, class Period > bool try_lock_for( const std::chrono::duration<Rep,Period>& timeout_duration )`
    + `template< class Clock, class Duration > bool try_lock_until( const std::chrono::time_point<Clock,Duration>& timeout_time )`
    + `void unlock()`
    + `template< class Mutex > void swap( shared_lock<Mutex>& other )`
    + `mutex_type* release()`
    + `mutex_type* mutex() const`
    + `bool owns_lock() const`
    + `explicit operator bool() const`
* <b>Non-member functions</b>
    + `template< class Mutex > void swap( shared_lock<Mutex>& lhs, shared_lock<Mutex>& rhs )`
