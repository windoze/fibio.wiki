Some extensions have been added into future package, includes:

*`wait_for_all`<BR>wait for multiple futures until <B>all</B> of them are ready

*`wait_for_any`<BR>wait for multiple futures until <B>any one</B> of them are ready, returns the index or iterator of ready future

*`make_ready_future`<BR>returns a future in ready state, the value can be acquired immediately without blocking.