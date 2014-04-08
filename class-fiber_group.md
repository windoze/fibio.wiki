* <b>Member Functions</b>
    + `fiber_group()`
    + `bool is_this_fiber_in()`
    + `bool is_fiber_in(fiber* f)`
    + `template<typename Fn, typename... Args> fiber* create_fiber(Fn &&fn, Args&&... args)`
    + `void add_fiber(fiber* thrd)`
    + `void remove_fiber(fiber* thrd)`
    + `void join_all()`
    + `size_t size() const`
