* <b>Member functions</b>
    + `condition_variable()`
    + `condition_variable(const condition_variable&) = delete`<br>Constructs an object of type `condition_variable`.<br>Copy constructor is deleted.
    + `void notify_one()`
    + `void notify_all()`
    + `void wait( unique_lock<mutex>& lock )`
    + `template< class Predicate > void wait(std::unique_lock<mutex>& lock, Predicate pred)`
    + `template< class Rep, class Period > cv_status wait_for(std::unique_lock<mutex>& lock, const std::chrono::duration<Rep,Period>& timeout_duration)`
    + `template< class Rep, class Period, class Predicate > bool wait_for(std::unique_lock<mutex>& lock, const std::chrono::duration<Rep, Period>& rel_time, Predicate pred)`
    + `template< class Clock, class Duration > cv_status wait_until(std::unique_lock<mutex>& lock, const std::chrono::time_point<Clock,Duration>& timeout_time)`
    + `template< class Clock, class Duration, class Predicate > bool wait_until(std::unique_lock<mutex>& lock, const std::chrono::time_point<Clock, Duration>& timeout_time, Predicate pred)`