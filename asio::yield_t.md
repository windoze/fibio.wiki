An instance of `asio::yield_t` can be used as Boost.ASIO completion handler, doing so will pause current fiber, the fiber will resume when asynchronous operation completes or cancelled.

`asio::yield_t::operator[](boost::system::error_code &ec)` can be used to retrieve the error code.