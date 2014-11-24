An instance of `asio::use_future_t` can be used as Boost.ASIO completion handler, doing so will return a `fibio::future` immediately.

The `future` can be waited, and will be in ready state when the asynchronous operation completes or cancelled.

`asio::use_future` is a predefined instance of `asio::use_future_t`, which can be used directly instead of creating a new one.

