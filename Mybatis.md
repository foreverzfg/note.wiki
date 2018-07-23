1、SpringBoot集成Mybatis时，Mybatis属性注入方式：a)、通过Mybatis属性文件注入（在application.properties中添加Mybatis属性文件信息如：
mybatis.config-locations=classpath:/fixedconfig/mybatis_config.xml 在配置文件中就可做任何配置，如自定义属性、DB配置、拦截器、映射等所有Mybatis配置

b)、在代码中获取SqlSessionFactory 时设置


@Configuration
@MapperScan(basePackages = "com.zte.anyservice.gw", sqlSessionTemplateRef = "onLineSqlSessionTemplate")
public class OnLineDSConfig {

    @Value("${mybatis.config-locations}")
    private String mybatiesCfg_location;

    @Value("${config.db.type}")
    private String configDBType;


    @Bean(name = "onLineDataSource")
    @ConfigurationProperties(prefix = "spring.datasource.online")
    @Primary
    public DataSource setDataSource() {
        return new ZteDataSource();
    }


    @Bean(name = "onLineSqlSessionFactory")
    @Primary
    public SqlSessionFactory setSqlSessionFactory(@Qualifier("onLineDataSource") DataSource dataSource) throws Exception {
        SqlSessionFactoryBean bean = new SqlSessionFactoryBean();

        bean.setDataSource(dataSource);
        /*
        //这里还可以设置自定义的属性，对应mybaties配置文件中的这种写法<properties>-->
		<!--<property name="configDBType" value="3"/>-->
	<!--</properties>
        */
        Properties p = new Properties();
        p.setProperty("configDBType",configDBType);
        bean.setConfigurationProperties( p);
        bean.setMapperLocations(new PathMatchingResourcePatternResolver().getResources("classpath:/mapper/**/*.xml"));
        bean.setConfigLocation(new PathMatchingResourcePatternResolver().getResource(mybatiesCfg_location));
        return bean.getObject();
    }

    @Bean(name = "onLineSqlSessionTemplate")
    @Primary
    public SqlSessionTemplate setSqlSessionTemplate(@Qualifier("onLineSqlSessionFactory") SqlSessionFactory sqlSessionFactory) throws Exception {
        return new SqlSessionTemplate(sqlSessionFactory);
    }
}


2、mybatis同一份mapper.xml文件支持不同数据库
有些情况下在mapper.xml文件中相同功能的Sql语句在不同数据库下有不同的写法，这时可能用mybatis的bind属性。
**<bind name="dbtype" value="${configDBType}"/>**
        **<if test="dbtype==1">**
            **order by type desc**
        **</if>**
        **<if test="dbtype==3">**
            **order by type asc**
        **</if>**
其中configDBType为自定义属性，将其值绑定到变量dbtype上，当dbtype值为1时，降序排列、为3时升序排列。
