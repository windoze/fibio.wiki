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

The program is pretty straightforward:
1. Create a `tcp_stream_acceptor`, which is fundamentally just a listening socket, binding to specific port.
2. Accept the incoming connection and create a `fiber` with the established connection as the parameter
3. ...