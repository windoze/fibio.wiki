An instance of `asio::use_future_t` can be used as Boost.ASIO completion handler, doing so will return a fibio::future, which can be waited. The future will be in ready state when the asynchronous operation completes or cancelled.

