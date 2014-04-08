<b>C++ streambuf/iostream support</b>
* `enum duplex_mode`
    + `full_duplex`: Input and output operations are independent.
    + `half_duplex`: Stream flushes output buffer before actual reading operation, this is the default mode.
* [`class fiberized_streambuf`]()
* [`class fiberized_iostream`]()
* [`struct stream_acceptor`]()
* `typedef fiberized_iostream<boost::asio::ip::tcp::socket> tcp_stream`
* `typedef fiberized_iostream<boost::asio::posix::stream_descriptor> posix_stream`
* `typedef fiberized_iostream<boost::asio::local::stream_protocol::socket> local_stream`
* `typedef stream_acceptor<tcp_stream> tcp_stream_acceptor`
* `typedef stream_acceptor<local_stream> local_stream_acceptor`
