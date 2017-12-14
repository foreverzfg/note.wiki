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

