Spring Boot使用非常特别的PropertySource顺序，这个顺序的设计是为了允许值的合理重写。属性被认为是按照以下顺序：

Devtools global settings properties on your home directory (~/.spring-boot-devtools.properties when devtools is active).
@TestPropertySource annotations on your tests.
@SpringBootTest#properties annotation attribute on your tests.
Command line arguments.
Properties from SPRING_APPLICATION_JSON (inline JSON embedded in an environment variable or system property)
ServletConfig init parameters.
ServletContext init parameters.
JNDI attributes from java:comp/env.
Java System properties (System.getProperties()).
OS environment variables.
A RandomValuePropertySource that only has properties in random.*.
Profile-specific application properties outside of your packaged jar (application-{profile}.properties and YAML variants)
Profile-specific application properties packaged inside your jar (application-{profile}.properties and YAML variants)
Application properties outside of your packaged jar (application.properties and YAML variants).
Application properties packaged inside your jar (application.properties and YAML variants).
@PropertySource annotations on your @Configuration classes.
Default properties (specified using SpringApplication.setDefaultProperties).

根目录下的开发工具全局设置属性(当开发工具激活时为~/.spring-boot-devtools.properties)。

测试中的@TestPropertySource注解。
测试中的@SpringBootTest#properties注解特性。
命令行参数。
SPRING_APPLICATION_JSON中的属性(环境变量或系统属性中的内联JSON嵌入)。
ServletConfig初始化参数。
ServletContext初始化参数。
java:comp/env的JNDI特性。
Java系统属性 (System.getProperties())。
操作系统环境变量。
RandomValuePropertySource只在random.*中有属性。
jar包之外的指定配置文件的应用属性(application-{profile}.properties和YAML变量)。
jar包之内的指定配置文件的应用属性(application-{profile}.properties和YAML变量)。
jar包之外的应用属性 (application.properties和YAML变量)。
jar包之内的应用属性 (application.properties和YAML变量)。
@Configuration类中的@PropertySource注解 。
默认属性(通过SpringApplication.setDefaultProperties指定).



`# **但是，若使用了配置服务器，好像起作用的属性是配置服务器中的属性，若配置服务器中没有对应的属性，才按照上面的顺序（最上面的优先级越高）**`