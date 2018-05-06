1、Maven中在Pom.xml中引入了依赖，但代码中仍然找不到类，提示添加依赖----在Maven中ReImport；
2、有时项目启动报错，是因为Pom.xml中的Jar包版本不对或者引用了多余的Jar包。
3、spring-boot-devtools （Pom.xml中添加依赖）热部署不生效：1）在设置中打开自动编译--》在Idea的Setting-》Compiler中要勾选“Build Project Acuomatically”.
  2）、打开运行时编译 按快捷键 Shift+Ctrl+Alt+/ ，选择 Registry--》然后勾选--》compiler.automake.allow.when.app.runnig.
  3)、在Pom.xml的Build中添加插件。
<plugins>
            <!-- 用于将应用打成可直接运行的jar（该jar就是用于生产环境中的jar） 值得注意的是，如果没有引用spring-boot-starter-parent做parent，
               且采用了上述的第二种方式，这里也要做出相应的改动 -->
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
                <configuration>
                    <fork>true</fork><!-- 如果没有该项配置，肯呢个devtools不会起作用，即应用不会restart -->
                </configuration>
            </plugin>
            <!-- spring Boot在编译的时候，是有默认JDK版本的，如果我们期望使用我们要的JDK版本的话，那么要配置呢 -->
            <plugin>
                <artifactId>maven-compiler-plugin</artifactId>
                <configuration>
                    <source>1.8</source>
                    <target>1.8</target>
                </configuration>
            </plugin>
        </plugins>

4、pom.xml中的Scope代表类库与项目的关系，默认为Compile表示编译与打包都需要，Test表示仅在单元测试时需要。Provided表示在编译时需要，代打包阶段不需要（因为项目的目标环境已经提供了），Runtime表示在编译和打包时不需要，但运行时需要（如某个数据库驱动，编译与打包都不需要，但测试应用要连到数据库时就需要此驱动）

5、@Value并不能在任何Spring管理的Bean中使用，因为@Value本身是通过AutoWiredAnnotationBeanPostProcessor实现的，它是BeanPostProcessor接口的实现类，因此任何BeanPostProcessor和BeanFactoryPostProcessor的子类中都不能使用@Value来注入属性，因为那时@Value还没有被处理。

6、单元测试时，默认情况下单元测试完毕，事务总是会回滚，有时需要通过灵气库查看数据结果而不需要事务回滚，可以在方法上使用@Rollback（true）。 但我实际上是在单元测试方法上不论加没有加@Rollback，并且无论Rollback（false）或@Rollback（true）,都没有回滚，数据都入库了。但在方法上加上Transactional注解，数据就没有入库，数据执行了回流，保持原来。“@Transactional”注解有两个出处，一是来自JAVA官方，包名为“javax.transaction”，一是来自Spring Framework，包名为“org.springframework.transaction.annotation”，在Spring框架中，大部分的情况下，它们都可以交换使用，效果是等价的，只不过Spring Framework提供的“@Transactional”功能更强，粒度更细，例如支持“TransactionManager”的配置、支持隔离性（isolation）、只读（isolation）、超时(timeout)等特性，所以如果希望更高控制力度的事务管理，那么Spring Framework的“@Transactional”将是你的最佳选择，如果更多考虑扩展性、兼容性的话，那么JAVA官方“@Transactional”当仁不让。

7、SpingBoot有时启动不成功，出现些莫名其妙的错误，比如
server.BuildMessageDispatcher - 远程主机强迫关闭了一个现有的连接。 
java.io.IOException: 远程主机强迫关闭了一个现有的连接。
	at sun.nio.ch.SocketDispatcher.read0(Native Method)
	at sun.nio.ch.SocketDispatcher.read(SocketDispatcher.java:43)
	at sun.nio.ch.IOUtil.readIntoNativeBuffer(IOUtil.java:223)
	at sun.nio.ch.IOUtil.read(IOUtil.java:192)
	at sun.nio.ch.SocketChannelImpl.read(SocketChannelImpl.java:380)
	at io.netty.buffer.PooledUnsafeDirectByteBuf.setBytes(PooledUnsafeDirectByteBuf.java:288)
	at io.netty.buffer.AbstractByteBuf.writeBytes(AbstractByteBuf.java:1100)
	at io.netty.channel.socket.nio.NioSocketChannel.doReadBytes(NioSocketChannel.java:372)
	at io.netty.channel.nio.AbstractNioByteChannel$NioByteUnsafe.read(AbstractNioByteChannel.java:123)
	at io.netty.channel.nio.NioEventLoop.processSelectedKey(NioEventLoop.java:624)
	at io.netty.channel.nio.NioEventLoop.processSelectedKeysOptimized(NioEventLoop.java:559)
	at io.netty.channel.nio.NioEventLoop.processSelectedKeys(NioEventLoop.java:476)
	at io.netty.channel.nio.NioEventLoop.run(NioEventLoop.java:438)
	at io.netty.util.concurrent.SingleThreadEventExecutor$5.run(SingleThreadEventExecutor.java:858)

可以检查一下POM.xml文件，删除里面多余的依赖引用。