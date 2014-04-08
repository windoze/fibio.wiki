* <b>Functions</b>
    + `void yield()`<br> Call this function would suspend the current fiber and put it on the back of the queue of fibers that are ready to run.
    + `fiber::id get_id()`<br>Returns the id of the current fiber.
    + `bool is_a_fiber()`<br>Indicates if the current running context is a fiber.
    + `template< class Rep, class Period > void sleep_for( const std::chrono::duration<Rep,Period>& sleep_duration )`<br>Stops the execution of the current fiber for a specified time duration
    + `template< class Clock, class Duration > void sleep_until( const std::chrono::time_point<Clock,Duration>& sleep_time )`<br>Stops the execution of the current fiber until a specified time point