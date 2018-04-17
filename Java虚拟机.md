1、Java虚拟机的运行时数据区分为：程序计数器、Java虚拟机栈、本地方法栈、Java堆、方法区、运行时常量池。
    程序计数器是线程私有，用于标识程序执行的位置。如果线程执行的是Java方法，则记录的是正在执行的虚拟机字节码地址，如果执行的是Native方法，则程序计数器为空（Undefined），程序计数器是唯一在Java虚拟机规范中没有规定任何OutOfMemoryError的区域。
    Java虚拟机栈也是线程私有的，与线程相同的生命周期，它描述的是Java方法执行的内存模型：每个方法在执行的同时会创建一个栈帧用于存储局部变量、操作数栈、动态链接、方法出口信息。方法从调用到执行结束的过程就对应一个栈帧在虚拟机中入栈到出栈的过程（如果线程请求的栈深度大于虚拟机所允许的栈深度-Xss128k,就抛出StackOverflowError，虚拟机栈可以动态扩展，如果扩展时无法申请到足够的内存，就抛出OutOfMemoryError。
    本地方法栈：与虚拟机栈作用相似，本地方法栈为虚拟机调用本地方法服务，有些虚拟机将Java虚拟机栈与本地方法栈合而为一。本地方法栈也会抛出StackOverflowError与OutOfMemoryError。
    Java堆：所有对象与数组都在椎上分配，根据垃圾收集算法Java堆可细分为新生代和老年代，更细分为Eden空间、Form Survivor空间与To Survivor空间，从内存分配角度看，Java堆可以划分为我狐假虎威线程私有的分配缓冲区（Thread Local Allocation Buffer TLAB）。Java堆可处理物理上不连续的空间，只有逻辑上是连续的即可（-Xmx与-Xms)不足时OutOfMemoryError。
    方法区：与堆一样是线程共享的内在区域，用于存储已经被虚拟机加载的类信息、常量、静态变量、即时编译器编译后的代码等数据。虽然Java虚拟机规范将其描述为堆 的一个逻辑部分，但却有一个别名Non-Heeap（非堆） -XX:MaxPermSize=512m -XX:PermSize=256m，抛出OutOfMemoryError。
    运行时常量池：方法区的一部分，用于存储编译期生成的各种字面量与符号引用。Java语言并不要求常量一定是编译期才能产生，在运行期也能产生常量被放入常量池中，典型的就是String类的intern()方法。 方法区的一部分，OutOfMemoryError。
