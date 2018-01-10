Maven在编译多个工程的时候，相当耗时，特别是WEB工程，在linux环境下编译甚至需要3-5分钟，那如果多个，时间会更久。
于是本人研究后进行了优化：

a)增加跳过测试代码的编译命令 -Dmaven.test.skip=true ；

b)增加编译-Dmaven.compile.fork=true 参数，用以指明多线程进行编译；

c)如果你用的Maven是3.×以上版本，可以增加 -T 1C 参数，表示每个CPU核心跑一个工程；

命令如下：

mvn clean package -T 1C -Dmaven.test.skip=true  -Dmaven.compile.fork=true