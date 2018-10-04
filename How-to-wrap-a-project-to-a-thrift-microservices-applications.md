Let's assume we can an overwhelming simple project containing only one file _app.py_ and one method _calculate_, and we try to wrap this easy project to a micro-services application.
<pre><code># app.py
def calculate(a, b):
    return a + b</code></pre>

#### 1. Download Thrift 
I tend to use git resouce code directly, but you can find other ways [here](https://thrift.apache.org/download)
<pre><code>git clone https://github.com/apache/thrift.git
cd thrift</code></pre>