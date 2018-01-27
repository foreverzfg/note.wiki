原因：oracle的jar包平时放在tomcat下面,虽然在BuildPath中引入了,但是仍然不起作用!!必须要在tomcat下面放
这个jar包,或者在工程中的lib下面放这个包!!
对于Maven
需要在pom.xml中配置
  <dependency>
<groupId>com.oracle</groupId>
<artifactId>ojdbc</artifactId>
<version>14</version>
<scope>system</scope>
<systemPath>${project.basedir}/src/main/任意资源目录下，/ojdbc14.jar</systemPath>
</dependency>
指向JAR包的路径

其他可参考http://www.360doc.com/content/10/1018/21/3879860_62058909.shtml
