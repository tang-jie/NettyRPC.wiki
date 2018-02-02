# NettyRPC之HelloWorld！
## 定义RPC服务端接口
新建文件名为[PersonManage.java](https://github.com/tang-jie/NettyRPC/blob/master/src/main/java/com/newlandframework/rpc/services/PersonManage.java)的java代码文件。
~~~~~~~~~~java
package com.newlandframework.rpc.services;

import com.newlandframework.rpc.services.pojo.Person;

public interface PersonManage {
    int save(Person p);

    void query(Person p);

    void check();

    boolean checkAge(Person p);
}
~~~~~~~~~~
## 实现RPC服务端接口
新建文件名为[PersonManageImpl.java](https://github.com/tang-jie/NettyRPC/blob/master/src/main/java/com/newlandframework/rpc/services/impl/PersonManageImpl.java)的java代码文件。
~~~~~~~~~~java
package com.newlandframework.rpc.services.impl;

import com.newlandframework.rpc.services.PersonManage;
import com.newlandframework.rpc.services.pojo.Person;

public class PersonManageImpl implements PersonManage {
    @Override
    public int save(Person p) {
        //your business logic code here!
        System.out.println("person data[" + p + "] has save!");
        return 0;
    }

    @Override
    public void query(Person p) {
        //your business logic code here!
        System.out.println("person data[" + p + "] has query!");
    }

    @Override
    public void check() {
        throw new RuntimeException("person check fail!");
    }

    @Override
    public boolean checkAge(Person p) {
        if (p.getAge() < 18) {
            throw new RuntimeException("person check age fail!");
        } else {
            System.out.println("person check age succ!");
            return true;
        }
    }
}
~~~~~~~~~~
## 注册RPC服务端接口
在[rpc-invoke-config-server.xml](https://github.com/tang-jie/NettyRPC/blob/master/src/main/resources/rpc-invoke-config-server.xml)配置文件中加入`nettyrpc:service`标签。

|属性名称|属性说明|
|---|---|
|id|对应服务标识|
|interfaceName|对应服务接口|
|ref|对应服务实现|
|filter|对应服务的过滤器。详见本文的`服务过滤器`章节。|

## 注册RPC服务器
在[rpc-invoke-config-server.xml](https://github.com/tang-jie/NettyRPC/blob/master/src/main/resources/rpc-invoke-config-server.xml)配置文件中加入`nettyrpc:registry`标签。


|属性名称|属性说明|
|---|---|
|id|RPC服务器标识|
|ipAddr|RPC服务器ip地址及端口|
|echoApiPort|RPC服务端服务能力展示开放端口|
|protocol|RPC服务端和客户端通信的序列化协议类型<br>目前支持的有：`JDKSERIALIZE、KRYOSERIALIZE、HESSIANSERIALIZE、PROTOSTUFFSERIALIZE`。<br>其分别对应JDK原生序列化协议、kryo序列化协议、hessian序列化协议、protostuff序列化协议。<br>默认protostuff序列化协议。<br>在生产环境部署运行，不建议使用JDKSERIALIZE方式，具体原因可以查看本人的NettyRPC博客文章分析。|

## 修改RPC服务端ip地址和端口参数
对应配置文件为：[rpc-server.properties](https://github.com/tang-jie/NettyRPC/blob/master/src/main/resources/rpc-server.properties)。

|属性名称|属性说明|
|---|---|
|rpc.server.addr|服务端的ip地址和端口|
|rpc.server.echo.api.port|服务端的服务能力展示开放端口|

## 定义RPC服务引用
在[rpc-invoke-config-client.xml](https://github.com/tang-jie/NettyRPC/blob/master/src/test/resources/rpc-invoke-config-client.xml)配置文件加入`nettyrpc:reference`标签。

|属性名称|属性说明|
|---|---|
|id|引用服务标识|
|interfaceName|引用服务接口|
|protocol|RPC服务端和客户端通信的序列化协议类型<br>注意要和[rpc-invoke-config-server.xml](https://github.com/tang-jie/NettyRPC/blob/master/src/main/resources/rpc-invoke-config-server.xml)中定义的序列化协议类型一致，否则会序列化、反序列化失败。|
|ipAddr|RPC服务器ip地址及端口|

## 编写RPC服务客户端
新建文件名为[PojoCallTest.java](https://github.com/tang-jie/NettyRPC/blob/master/src/test/java/com/newlandframework/test/PojoCallTest.java)的java代码文件。
~~~~~~~~~~java
package com.newlandframework.test;

import com.newlandframework.rpc.services.PersonManage;
import com.newlandframework.rpc.services.pojo.Person;
import org.springframework.context.support.ClassPathXmlApplicationContext;

public class PojoCallTest {
    public static void main(String[] args) {
        ClassPathXmlApplicationContext context = 
             new ClassPathXmlApplicationContext("classpath:rpc-invoke-config-client.xml");

        PersonManage manage = (PersonManage) context.getBean("personManage");

        Person p = new Person();
        p.setId(20150811);
        p.setName("XiaoHaoBaby");
        p.setAge(1);

        int result = manage.save(p);

        manage.query(p);

        System.out.println("call pojo rpc result:" + result);

        context.destroy();
    }
}
~~~~~~~~~~
## 启动RPC服务端
运行[RpcServerStarter.java](https://github.com/tang-jie/NettyRPC/blob/master/src/main/java/com/newlandframework/rpc/boot/RpcServerStarter.java)，启动NettyRPC服务器。注意：RPC服务器必须先启动，这样RPC客户端才能访问。

## 运行RPC客户端
* 把上述RPC服务客户端代码[PojoCallTest.java](https://github.com/tang-jie/NettyRPC/blob/master/src/test/java/com/newlandframework/test/PojoCallTest.java)，运行一下。如果一切顺利，RPC客户端控制台上会返回并打印执行结果。
* 值得注意的是，如果RPC服务端抛出异常，RPC客户端要通过[InvokeModuleException](https://github.com/tang-jie/NettyRPC/blob/master/src/main/java/com/newlandframework/rpc/exception/InvokeModuleException.java)进行捕获。
具体样例可以参考代码：[PojoCallErrorTest.java](https://github.com/tang-jie/NettyRPC/blob/master/src/test/java/com/newlandframework/test/PojoCallErrorTest.java)。

----------

# 服务过滤器
RPC服务端可以对客户端的服务进行过滤，具体是通过`nettyrpc:service`标签的`filter`属性完成的。
* 这个属性是可选的，默认是不对RPC服务进行过滤处理的。具体的过滤器要实现[Filter](https://github.com/tang-jie/NettyRPC/blob/master/src/main/java/com/newlandframework/rpc/filter/Filter.java)接口定义的方法，NettyRPC内置了一个适配过滤器[SimpleFilter](https://github.com/tang-jie/NettyRPC/blob/master/src/main/java/com/newlandframework/rpc/filter/support/SimpleFilter.java)，你可以在此基础上进行二次开发。
* 注意：[Filter](https://github.com/tang-jie/NettyRPC/blob/master/src/main/java/com/newlandframework/rpc/filter/Filter.java)接口定义的before方法是在对应RPC服务方法运行之前执行，所以如果before方法返回false，RPC服务端会拒绝执行对应的RPC服务方法。如果before返回true，则会执行RPC服务方法，执行成功之后，再执行[Filter](https://github.com/tang-jie/NettyRPC/blob/master/src/main/java/com/newlandframework/rpc/filter/Filter.java)定义的after方法。
* 被RPC服务端过滤拦截的方法，会抛出[RejectResponeException](https://github.com/tang-jie/NettyRPC/blob/master/src/main/java/com/newlandframework/rpc/exception/RejectResponeException.java)异常，RPC客户端可以进行捕获处理。
* 具体样例代码参考：[RpcFilterTest.java](https://github.com/tang-jie/NettyRPC/blob/master/src/test/java/com/newlandframework/test/RpcFilterTest.java)。

----------

# 服务异步并行加载回调
RPC服务器上面注册的服务，如果执行了非常耗时的操作，RPC客户端如果串行调用的话，效率可想而知。
* NettyRPC提供了一种调度能力：异步并行加载。可以并行的调用若干RPC服务，异步返回执行结果。这个对于要提高客户端吞吐量，减少响应等待时间，提供了一种解决手段。
* 具体代码样例参考：[AsyncRpcCallTest.java](https://github.com/tang-jie/NettyRPC/blob/master/src/test/java/com/newlandframework/test/AsyncRpcCallTest.java)。客户端调用了3个RPC服务，每个服务耗时3s，如果串行调用要耗时9s。通过并行加载，一次RPC请求的耗时响应时间等于最长的请求链的响应时间。主要是通过cglib构造mock对象，当RPC客户端需要获取真实的数据的时候，会阻塞等待至服务端执行结果返回，利用调度线程池进行并行加速处理，从而使调用等待和并行加速达到一个平衡点，整个过程透明完成。
* 值得一提的是，如果RPC服务端运行的时候抛出异常，并行加载的时候会捕获到：[AsyncCallException](https://github.com/tang-jie/NettyRPC/blob/master/src/main/java/com/newlandframework/rpc/exception/AsyncCallException.java)异常，具体样例代码可以看这里：[AsyncRpcCallErrorTest.java](https://github.com/tang-jie/NettyRPC/blob/master/src/test/java/com/newlandframework/test/AsyncRpcCallErrorTest.java)。

----------

# 服务开放能力列表展示
* RPC服务端集成了一个能力，可以通过浏览器输入：http://ip地址:18886/NettyRPC.html 可以查看目前RPC服务端已经具备的服务能力。
* 接口能力展现功能模块部署在服务端的18886端口上，在NettyRPC启动的时候，终端控制台上会输出URL地址信息：
![NettyRPC-EchoURL](https://github.com/tang-jie/NettyRPC/blob/master/docs/echo-api-1.jpg)
* 在浏览器中输入上述URL地址，查询展示如下：
![NettyRPC-ServicesShow](https://github.com/tang-jie/NettyRPC/blob/master/docs/echo-api-2.jpg)

----------

# 轻量级Java解释器
NettyRPC服务端可以解释执行客户端的Java代码，这样可以把它当做一种轻量级的Java解释器来用。
* 默认实现是将客户端的Java Source，调用tools.jar里面的Javac API进行动态编译，缓冲编译后的字节码反射得到运行实例。使得解释速度接近java静态编译的速度。
* 提供了一种新的视角，某种程度上可以让NettyRPC完成许多有意思的事情，比如：服务端运行时参数的监控、服务端的流控处理、日志的动态打印、数据的脱敏等等。可以尽情的发挥自己的想象能力。
* RPC服务器同样也可以监控拦截这些热加载的对象，通过ASM渲染增强字节码，你可以通过[Interceptor](https://github.com/tang-jie/NettyRPC/blob/master/src/main/java/com/newlandframework/rpc/compiler/intercept/Interceptor.java)接口来加入你的拦截逻辑。NettyRPC框架内置了一个拦截适配器：[SimpleMethodInterceptor](https://github.com/tang-jie/NettyRPC/blob/master/src/main/java/com/newlandframework/rpc/compiler/intercept/SimpleMethodInterceptor.java)，来默认拦截这些热加载的对象的方法。
* 具体的代码参考：[RpcServerAccessTest.java](https://github.com/tang-jie/NettyRPC/blob/master/src/test/java/com/newlandframework/test/RpcServerAccessTest.java)。

----------

# JDBC服务集成
NettyRPC还可以借助spring容器，无缝地通过JDBC和数据库进行服务集成。理论上，所有spring容器支持的用法，NettyRPC都支持。NettyRPC和JDBC集成可以达到类似fast-cgi服务的使用效果。
具体可以参考代码（基于oracle）：
* 服务端：[NettyRpcJdbcServerTest.java](https://github.com/tang-jie/NettyRPC/blob/master/src/test/java/com/newlandframework/test/jdbc/NettyRpcJdbcServerTest.java)。
* 客户端：[NettyRpcJdbcClientTest.java](https://github.com/tang-jie/NettyRPC/blob/master/src/test/java/com/newlandframework/test/jdbc/NettyRpcJdbcClientTest.java)、[NettyRpcJdbcClientErrorTest.java](https://github.com/tang-jie/NettyRPC/blob/master/src/test/java/com/newlandframework/test/jdbc/NettyRpcJdbcClientErrorTest.java)。

----------

# JMX监控集成
NettyRPC的服务端，可以通过JMX，对外暴露服务端模块调用情况的实时运行数据，从而更加直观地对服务端模块的调用情况、业务瓶颈、故障监控等维度进行客观分析评估。
* 是否开启JMX监控，可以通过环境变量：nettyrpc.jmx.invoke.metrics来控制。其中0表示关闭JMX监控，非0表示开启JMX监控。默认开启。
* 如果开启JMX监控，NettyRPC启动的时候，终端控制台上，会打印JMX URL信息：service:jmx:rmi:///jndi/rmi://10.1.8.5:1098/NettyRPCServer。
* 启动信息输出如下：
![NettyRPC-JMX](https://github.com/tang-jie/NettyRPC/blob/master/docs/NettyRPC-Start.jpg)
* 通过jconsole输入远程进程的JMX URL地址，就可以监控观察NettyRPC服务端的实时调用运行参数，涵盖维度有：调用次数、调用成功次数、调用失败次数、过滤拦截次数、调用时长、调用最大时长、调用最小时长、错误明细、最后一次错误发生的时间、调用时长统计数组区间。
* 除了通过jconsole，你还可以自行开发定制自己的第三方的监控应用，可以通过JMX接口和NettyRPC通信，获取服务实时调用的监控数据信息。

----------

# RPC调用超时处理
NettyRPC的客户端，针对调用超时的情况，会抛出[InvokeTimeoutException](https://github.com/tang-jie/NettyRPC/blob/master/src/main/java/com/newlandframework/rpc/exception/InvokeTimeoutException.java)异常，你可以通过捕获这个异常，处理RPC调用超时的场景。
* 同步RPC调用超时的情况：NettyRPC默认的超时时间为30s，你可以通过设定环境变量nettyrpc.default.msg.timeout来进行修改。同步调用超时处理的例子可以参考：[PojoTimeoutCallTest.java](https://github.com/tang-jie/NettyRPC/blob/master/src/test/java/com/newlandframework/test/PojoTimeoutCallTest.java)。
* 异步RPC调用超时的情况：NettyRPC默认的超时时间为60s，你可以通过设定环境变量nettyrpc.default.asyncmsg.timeout来进行修改。异步调用超时处理的例子可以参考：[AsyncRpcTimeoutCallTest.java](https://github.com/tang-jie/NettyRPC/blob/master/src/test/java/com/newlandframework/test/AsyncRpcTimeoutCallTest.java)。

----------

# 内置RPC模块调用监控HTTP服务器
* 利用JMX接口，从NettyRPC服务端获取模块调用的监控数据。
* 在环境变量nettyrpc.jmx.invoke.metrics为1的前提下，在浏览器输入URL：http://ip地址:18886/NettyRPC.html/metrics。
* 浏览器上显示NettyRPC监控指标界面：
![NettyRPC-Metrics](https://github.com/tang-jie/NettyRPC/blob/master/docs/NettyRPC-Metrics.jpg)
即可查看NettyRPC系统模块间的调用统计情况。
* 可以按F5刷新统计界面，查看最新的统计指标。

----------

# RPC请求链式处理
* 通过监听器链和过滤器链，可以对RPC客户端请求进行过滤和监听。具体调用流程图如下所示：
![NettyRPC-Chain](https://github.com/tang-jie/NettyRPC/blob/master/docs/chain.jpg)
* 注意链式过滤器（ChainFilter）和过滤器（Filter）的区别：链式过滤器（ChainFilter）主要对RPC请求进行过滤筛选，并且可以对请求的数据进行适当加工处理；过滤器（Filter）这里更准确的叫法应该叫“拦截器”，它可以拦截RPC请求，最终决定是否触发NettyRPC服务端的响应调用。
* 新增链式过滤器必须实现[ChainFilter](https://github.com/tang-jie/NettyRPC/blob/master/src/main/java/com/newlandframework/rpc/filter/ChainFilter.java)接口，目前NettyRPC已经内置了两个链式过滤器，分别是：[ClassLoaderChainFilter](https://github.com/tang-jie/NettyRPC/blob/master/src/main/java/com/newlandframework/rpc/filter/support/ClassLoaderChainFilter.java)、[EchoChainFilter](https://github.com/tang-jie/NettyRPC/blob/master/src/main/java/com/newlandframework/rpc/filter/support/EchoChainFilter.java)。
* 新增链式监听器必须实现[ModuleListener](https://github.com/tang-jie/NettyRPC/blob/master/src/main/java/com/newlandframework/rpc/listener/ModuleListener.java)接口，目前NettyRPC已经内置了一个链式监听器适配器：[ModuleListenerAdapter](https://github.com/tang-jie/NettyRPC/blob/master/src/main/java/com/newlandframework/rpc/listener/support/ModuleListenerAdapter.java)。
* 最终把实现的链式过滤器、链式监听器注入spring的运行上下文，具体配置可以看这里：[rpc-invoke-config-server.xml](https://github.com/tang-jie/NettyRPC/blob/master/src/main/resources/rpc-invoke-config-server.xml)。
* 链式过滤器包装类[ModuleFilterChainWrapper](https://github.com/tang-jie/NettyRPC/blob/master/src/main/java/com/newlandframework/rpc/filter/ModuleFilterChainWrapper.java)的filters属性注入链式过滤器队列。
* 链式监听器包装类[ModuleListenerChainWrapper](https://github.com/tang-jie/NettyRPC/blob/master/src/main/java/com/newlandframework/rpc/listener/ModuleListenerChainWrapper.java)的listeners属性注入链式监听器队列。

----------

# 未来计划
* NettyRPC还可以和zookeeper这样的分布式应用协调服务整合，开发分布式rpc的功能模块。
* 也许还有其它功能模块，待研究补充，敬请期待。

----------

# 写在最后
* 本人技术水平有限，在代码中，难免有不足和疏漏、甚至是bug。欢迎开源爱好者在github上，提issues进行反馈，我会进行分析评估，尽快给出答复，共同维护好这个开源项目。

----------

