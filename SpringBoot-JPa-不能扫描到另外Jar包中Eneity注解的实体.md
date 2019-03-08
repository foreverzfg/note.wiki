学些spring boot，spring boot零配置还是挺好用的，当看到spring data jpa时，我想自己写一下，spring data jpa 还是挺好用的，其中的那个写jpa对应的dao层，只需要extends JpaRepository<实体, 实体对应的主键>，然后在接口上用@Query写对应的hql语句，这点我觉得快赶上mybatis的灵活性了，在其他层注入的时候发现注入不进去，经自己一中午的查资料和实践发现，spring data jpa 由于我用的是spring boot，所以我只说spring boot中的解决。需要在配置类的上面加上@EnableJpaRepositories(basePackages={"dao层对应的包路径"})，这样jpa的dao层就注入进来了。结果启动spring boot 时发现，又有 Not a managed type: class ******的错误，# **经查询发现少了jpa entity路径的配置，在配置类的头部加上标记：@EntityScan("entity对应的包路径")**
--------------------- 

原文：https://blog.csdn.net/lilovfly/article/details/53319745 
