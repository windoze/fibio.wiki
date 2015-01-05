Some extensions have been added into future package, includes:

* `template<typename ...Futures> wait_for_all(Futures&... futures)`
* `template<typename ...Futures> std::size_t wait_for_any(std::tuple<Futures&...> &&futures)`
* `template<typename ...Futures> std::size_t wait_for_any(std::tuple<Futures&...> &futures)`<BR>wait for multiple futures until <B>all</B> of them are ready

* `wait_for_any`<BR>wait for multiple futures until <B>any one</B> of them are ready, returns the index or iterator of ready future

* `make_ready_future`<BR>returns a future in ready state, the value can be acquired immediately without blocking.

* `template<typename T> struct async_executor`<BR>run function with `T` as return type asynchronously in a fiber pool, returns `future<T>`.

* `template<typename Fn> struct async_function`<BR>asynchronous wrapper for the function, wrapper accepts same arguments as the original function and returns a future.

* `template<typename Fn> make_async`<BR>creates `async_function` wrapper for the function.