1、核心类加载器
BootStrapClassLoader  c++实现加载JDK核心类库，rt.jar

2、扩展类库加载器
ExtensionClass  jre\lib\ext\*

3、应用程序类加载器
ApplicationClassLoader classpath目录

4、自定义加载器

为避免重复加载，如果一个类加载器收到了类加载请求，首先不会自己去加载，而是把这个请求委派给父类加载（一直到核心类加载器）如果父类加载器无法加载，才会自己去加载

每个Jsp文件都有一个自己的JspClasserLoader。
