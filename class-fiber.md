Fibers allow multiple pieces of code to run asynchronously and simultaneously.

* <b>Types</b>
    + `id`: The fiber id type
    + `attributes`: Fiber attributes
* <b>Methods</b>
    + `fiber()`
    + `fiber( fiber&& other )`
    + `template< class Function, class... Args >
explicit fiber( Function&& f, Args&&... args )`<br>Creates new fiber object and associates it with a fiber of execution.
        - `other`: another fiber object to construct this fiber object with
        - `f`: function to execute in the new fiber
        - `args... `: arguments to pass to the new function
    + `operator=( fiber&& other )`<br>Assigns the state of other to `*this` using move semantics.
    + `bool joinable() const`<br>Checks whether the fiber is joinable, a fiber is joinable only if it is:
        - The fiber is *not* the current fiber.
        - The fiber has been started, may or may not ended.
        - The fiber has *not* been joined.
        - The fiber is running in the same scheduler as the current fiber.
    + `fiber::id get_id() const`<br>Returns the _id_ of the fiber
    + `static unsigned hardware_concurrency()`<br>Returns number of concurrent fibers supported by the implementation. The value should be considered only a hint.
    + `void join(bool propagate_exception=false)`<br>Blocks the current fiber until the fiber identified by `*this` finishes its execution.
        - `propagate_exception`<br>Propagate uncaught exception to the fiber calls `join()` if set to `true`. If a fiber ends with uncaught exception that not propagated to other fiber, `std::terminate()` will be called.<br>The default value of the parameter is `false`, this behavior consists with `std::thread`.
    + `void detach()`<br>Separates the fiber of execution from the fiber object, allowing execution to continue independently.<br>After calling detach `*this` no longer owns any fiber.
    + `void swap(fiber &other)`<br>Exchanges two fiber objects.
        - `other`: the fiber to swap with
* <b>Non-member functions</b>
    + `void std::swap( fiber &lhs, fiber &rhs )`<br>Overloads the `std::swap` algorithm for `fiber`. Exchanges the state of lhs with that of rhs. Effectively calls `lhs.swap(rhs)`.
 