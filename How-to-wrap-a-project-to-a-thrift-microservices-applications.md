Let's assume we can an overwhelming simple project containing only one file _app.py_ and one method _calculate_, and we try to wrap this easy project to a micro-services application.
<pre><code># app.py
def calculate(a, b):
    return a + b</code></pre>

#### 1. Download && Build Thrift 
I tend to install thrift server on Centos, but you can find other ways [here](https://thrift.apache.org/docs/install/centos)