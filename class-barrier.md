* <b>Member functions</b>
    + `explicit barrier(unsigned int count)`
    + `barrier(const barrier &)=delete`
    + `template <typename F> barrier(unsigned int count, F&& completion)`
    + `bool wait()`
    + `void count_down_and_wait()`
