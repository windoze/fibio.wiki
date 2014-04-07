Let's start with a simple echo server:

<pre>
#include &lt;iostream&gt;
#include &lt;fibio/fiber.hpp&gt;
#include &lt;fibio/stream/iostream.hpp&gt;
#include &lt;fibio/fiberize.hpp&gt;

using namespace fibio;

void connection_handler(tcp_stream s)
{
    s &lt;&lt; s.rdbuf();
}

int fibio::main(int argc, char *argv[]) {
    tcp_stream_acceptor acc(atoi(argv[1]));
    while(1) {
        fiber(connection_handler, acc()).detach();
    }
    return 0;
}
</pre>

The program is straightforward:

1.  Creates a `tcp_stream_acceptor`, which is fundamentally just a listening socket, binds to a specific port.
1.  Accepts the incoming connection and creates a fiber, with the function `connection_handler` as the entry, and passes established connection as the parameter.
1.  Fiberized.IO has full support of C++ streams, hence the service fiber can be very simple, it just outputs every byte from the input buffer to the output stream. The procedure ends automatically when any direction of the TCP connection shuts down.

There is still one thing you may noticed, the main function of the program is now `fibio::main`, instead of the `main` in the global namespace, the reason is we need some initializations before fibers can work, these efforts are encapsulated into a default implementation of `main`. The function is defined in [`fibio/fiberize.hpp`](https://github.com/windoze/fibio/blob/master/include/fibio/fiberize.hpp), check it out for more details.