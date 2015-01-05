Some extensions have been added into future package, includes:

* `template<typename ...Futures> void wait_for_all(Futures&... futures)`
<BR>`template<typename ...Futures> void wait_for_all(std::tuple<Futures&...> &futures)`
<BR>`template<typename ...Futures> void wait_for_all(std::tuple<Futures&...> &&futures)`
<BR>`template<typename Iterator> void wait_for_all(Iterator begin, Iterator end)`
<BR>wait for multiple futures until <B>all</B> of them are ready

* `template<typename ...Futures> size_t wait_for_any(Futures&... futures)`
<BR>`template<typename ...Futures> size_t wait_for_any(std::tuple<Futures&...> &futures)`
<BR>`template<typename ...Futures> size_t wait_for_any(std::tuple<Futures&...> &&futures)`
<BR>`template<typename Iterator> Iterator wait_for_any(Iterator begin, Iterator end)`
<BR>wait for multiple futures until <B>any one</B> of them are ready, returns the index or iterator of ready future

* `template <typename T> future<typename std::decay<T>::type> make_ready_future(T&& value)`
<BR>returns a future in ready state, the value can be acquired immediately without blocking.

* `template<typename T> struct async_executor`
<BR>run function with `T` as return type asynchronously in a fiber pool, returns `future<T>`.

* `template<typename Fn> struct async_function`
<BR>asynchronous wrapper for the function, wrapper accepts same arguments as the original function and returns a future.

* `template<typename Fn> make_async(Fn &&fn)`
<BR>creates `async_function` wrapper for the function.