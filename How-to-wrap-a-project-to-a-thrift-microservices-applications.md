Let's assume we can an overwhelming simple project X containing only one file _app.py_ and one method _calculate_, and we try to wrap this easy project to a micro-services application.
<pre><code># app.py
def calculate(a, b):
    return a + b</code></pre>

#### 1. Download && Build Thrift 
I tend to install thrift server on Centos, but you can find other ways [here](https://thrift.apache.org/docs/install/centos) 
#### 2. Write a thrift file (equivalent to the interface)
<pre><code># tutorial.thrift
service XService {
   struct calculateRequest {
       1: required i32 a;
       2: required i32 b;
   }
   struct calculateResponse {
       1: required i32 code; # 0: success, 1: fail
   }
   calculateResponse calculate(1: calculateRequest)
}</code></pre>

#### 3. generate server && client code in Python automatically
<pre><code># thrift server will generate the whole code automatically
# thrift --gen py tutorial.thrift

# tutorialServer.py
import glob
import sys
sys.path.append('gen-py')
sys.path.insert(0, glob.glob('../../lib/py/build/lib*')[0])
from tutorial import X
from thrift.transport import TSocket
from thrift.transport import TTransport
from thrift.protocol import TBinaryProtocol
from thrift.server import TServer

class XHandler:
    def __init__(self):
        pass

    def calculate(self, n1, n2):  # the un-implemented function
        pass

    # eliminate extra automatic code

if __name__ == '__main__':
    handler = XHandler()
    processor = X.Processor(handler)
    transport = TSocket.TServerSocket(host='127.0.0.1', port=9090)
    tfactory = TTransport.TBufferedTransportFactory()
    pfactory = TBinaryProtocol.TBinaryProtocolFactory()
    server = TServer.TSimpleServer(processor, transport, tfactory, pfactory)
    # You could do one of these for a multithreaded server
    # server = TServer.TThreadedServer(
    #     processor, transport, tfactory, pfactory)
</code></pre>

#### 4. integrate the simple project X into this thrift service, let's implement the function calculate
<pre><code>import app
# this function is a wrap function
def calculate(self, n1, n2):
    return app.calculate(n1, n2)
</code></pre>

#### 5. start the thrift server application
<pre><code>python tutorialServer.py
# this will start a application binding the port 9090</code></pre>

#### 6. using the automatic code to communicate with this micro-services application
<pre><code>import sys
import glob
sys.path.append('gen-py')
sys.path.insert(0, glob.glob('../../lib/py/build/lib*')[0])

from tutorial import X

from thrift import Thrift
from thrift.transport import TSocket
from thrift.transport import TTransport
from thrift.protocol import TBinaryProtocol


def main():
    # Make socket
    transport = TSocket.TSocket('localhost', 9090)

    # Buffering is critical. Raw sockets are very slow
    transport = TTransport.TBufferedTransport(transport)

    # Wrap in a protocol
    protocol = TBinaryProtocol.TBinaryProtocol(transport)

    # Create a client to use the protocol encoder
    client = X.Client(protocol)

    # Open
    transport.open()

    # envoke the application
    print client.calculate(1, 2)

    # Close
    transport.close()
</code></pre>

