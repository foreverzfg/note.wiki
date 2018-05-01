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