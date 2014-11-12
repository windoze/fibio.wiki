Fiberized.IO has integrated support for Apache Thrift, both server and client.

To create a fiberized server, simply create a TFibioTCPServer with normal TProcessor and TProtocolFactory, along with a access point.
Given sample thrift file `t.thrift`:
```
namespace cpp Test
service Something {
  i32 mul10(1:i32 n)
}
```
After generating C++ files, we have following files:
* Something.cpp/Something.h
* t_constants.cpp/t_constants.h
* t_types.cpp/t_types.h
* Something_server.skeleton.cpp
Here we don't use generated server skeleton, the actual server implementation looks like:
```
#include "Something.h"
#include <boost/smart_ptr/make_shared.hpp>
#include <thrift/protocol/TBinaryProtocol.h>
#include <fibio/thrift.hpp>
#include <fibio/fiberize.hpp>

using namespace ::apache::thrift;
using namespace ::apache::thrift::protocol;
using namespace ::apache::thrift::transport;
using namespace ::apache::thrift::server;
using boost::make_shared;

using namespace  ::Test;

class SomethingHandler : virtual public SomethingIf {
 public:
  SomethingHandler() {}
  int32_t mul10(const int32_t n)
  { return n*10; }
};

int fibio::main(int argc, char **argv) {
  TFibioTCPServer server(boost::make_shared<SomethingProcessor>(boost::make_shared<SomethingHandler>()),
                                   "9090",
                                   boost::make_shared<TBinaryProtocolFactory>());
  server.serve();
  return 0;
}
```
Most parts of the server implementation are same as generated one, with few differences:
* We use `TFibioTCPServer` instead of `TSimpleServer`, the `TServerTransport` and `TTransportFactory` parameters are not used.
* The entry function is `fibio::main` instead of `main`, for simplification, of cause you can use your own code.