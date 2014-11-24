An instance of `asio::use_future_t` can be used as Boost.ASIO completion handler, doing so will return a `fibio::future` immediately.

The `future` can be waited, and will be in ready state when the asynchronous operation completes or cancelled.

