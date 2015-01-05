Some extensions have been added into future package, includes:

*`wait_for_all`<BR>wait for multiple futures until <B>all</B> of them are ready

*`wait_for_any`<BR>wait for multiple futures until <B>any one</B> of them are ready, returns the index or iterator of ready future

*`make_ready_future`<BR>returns a future in ready state, the value can be acquired immediately without blocking.

*`struct async_executor`<BR>run function asynchronously in a fiber pool, returns a future.

*`struct async_function`<BR>asynchronous wrapper for the function, wrapper accepts same arguments as the original function and returns a future.

*`make_async`<BR>creates `async_function` wrapper for the function.