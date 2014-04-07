Fibers allow multiple pieces of code to run asynchronously and simultaneously.

* Types
    + `id`: The fiber id type
    + `attributes`: Fiber attributes
* Methods
    + `fiber()`
    + `fiber( fiber&& other )`
    + `template< class Function, class... Args >
explicit fiber( Function&& f, Args&&... args )`<br>Creates new fiber object and associates it with a fiber of execution.
        - `other`: another fiber object to construct this fiber object with
        - `f`: function to execute in the new fiber
        - `args... `: arguments to pass to the new function
    + `operator=( fiber&& other )`<br>Assigns the state of other to `*this` using move semantics.