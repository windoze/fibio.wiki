* <b>Member Types</b>
    + `element_type`:`T`
* <b>Member Functions</b>
    + `fiber_specific_ptr()`
    + `explicit fiber_specific_ptr(void (*cleanup_function)(T*))`
    + `fiber_specific_ptr(fiber_specific_ptr&)=delete`
    + `T* get() const`
    + `T* operator->() const`
    + `T& operator*() const`
    + `T* release()`
    + `void reset(T* new_value=0)`
