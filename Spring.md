1、Spring对像中的destory-method，只有在容器Close的时候，才会对管理的### 单例对象执行对应的销毁方法，

2、Spring注解中的@Controller、@Service、@Respority注解与@Commponent功能类似，只不过约定@Controller注解用于控制层、@@Service用于服务层、@Respority用于DAO层，@Commponent用于注解比较中立的类；对于给类中的属性赋值，用@Value注解；如果属性是对象，那么用@Resource注解，若被引入的Bean的Id不与属性名一样，需要为@Resource指定name属性，指向对应的Bean的Id。

3、Spring配置，在web.xml中添加 ，用于指定Spring文件的位置，由Servlet容器创建Spring容器。
<context-param>
		<param-name>contextConfigLocation</param-name>  必须是contextConfigLocation这名字
		<param-value>/WEB-INF/right/*Context.xml</param-value> 配置文件位置
	</context-param>

添加Listener
<listener>
		<listener-class>
			org.springframework.web.context.ContextLoaderListener
		</listener-class>
	</listener>

4、Web应用 启动
读取web.xml--》创建ServeltContext对象（即Application对象）--》读取context-param中的配置，创建对应的容器--》将容器存入Application中。

5、@Restcontroller=@controller+在每个方法上面加@Responsebody即表示返回的是Json格式。

6、在SpringBoot中，定义一个主类，带Main方法，用@enableAutoConfigration定义自动配置，同时加上@ComponentScan（basePackage="扫描包”）。在Main方法中用SpringApplication.run(主类名.class, Main方法参数）就可以运行了。

7、Springboot默认静态资源需要放在classpath目录下。

8、类上的注解@ConntrollerAdvice，表示这个类用于切换（一般进行异常拦截），在该类的方法上面添加@ResponseBody表示拦截的结果是返回为Json数据，@ExceptionHanlder（RuntimeExcepttion.class）也添加在方法上（表示该方法拦截运行时异常）。

9、ModelMap相当于HttpSelveltRequst，可以放返回给前端的参数addAttribute. jsp是换为Servelt，ftl(freemarke)是换为html

10.@Import 和 @ComponentScan 类似；
@EnableAutoConfiguration 和 @SpringBootApplication 类似；---注意，只能使用一次，建议用在primary @Configuration class上。
@SpringBootApplication 等同于默认的属性的 @Configuration, @EnableAutoConfiguration and @ComponentScan。 
-- 注意，@ComponentScan 不能凭空使用

11、运行fat jar（executable jar）
java -jar target/xxxx.jar    注意，是在项目路径下执行。
开启远程调试支持：
java -Xdebug -Xrunjdwp:server=y,transport=dt_socket,address=8000,suspend=n -jar target/myproject-0.0.1-SNAPSHOT.jar

12、模版引擎：动态页面静态化

13、Ecache，需要在启动类上添加注解（@EnableEache），然后在方法上添加注解@Cache，那么查询结果就会被缓存，清除缓存（要得到ecache.xml里面配置的cache,然后调用clear方法。

14、SpringBoot定时：在启动类上添加注解@EnableScheduled，然后在要定时的方法上面添加注解@Schedule。

15、异步调用：在启动类上添加注解@EnableAsyn,然后在对应的方法上添加@Asyn（方法返回值必须为空），对应的方法就会异步调用。

16、SpringBoot获取自定义参数（配置文件的参数值） 在对应的属性上加@Vallue（"${配置项名称}")

17、多环境配置，
  (1)、在application.properties中添加配置spring.profiles.active=aaa；
  (2)、新建application-aaa.properites那么所有的配置就会只读application-aaa.properites里面的

18、修改端口、根路径
server.port=8123
server.context-path=/basepath

19、SpringBoot打包：需要在Pom.xml里面添加启动主函数的类，否则打包后运行不起，报“缺失主函数”。运行java -jar Jar或War包名。

20、@Configuration //声明当前类是一个配置类， @ComponentScan("com.zfg.ch1.dl") //扫描包下的使用@Service、@Component,@Repository、@Controller类，并注册为@Bean。 当@Bean注解在方法上时，方法的名称就是Bean的名称; 
@EnableAspectJAutoProxy注解开启Spring对AspectJ的支持

21、AnnotationConfigApplicationContext 构造方法为被@Configuration注解的类名，这样就可以从这个配置类中获取Bean信息
 public static void main(String[] args) {
        AnnotationConfigApplicationContext configApplicationContext = new AnnotationConfigApplicationContext(DiConfig.class); //DiConfig.class中被@Configuration 与@ComponentScan注解，拥有相关的配置信息
        UseFunctionService service = (UseFunctionService)configApplicationContext.getBean(UseFunctionService.class);

        System.out.println(service.SayHello("aaaa"));
        configApplicationContext.close();
    }


