1、在运行时添加运行参数
java -Dfile.encoding=utf-8 -jar xxxxxxx.jar

2、今天在使用 maven 打包spring boot 项目上线时，遇到一个坑，项目本地启动中文是没有乱码的 ，但是当我把打包好的jar ，扔向服务器时运行时，中文全部乱码，开始还以为是liuxn 本身一些配置我没有配置好，后来经过测试，打包的jar 文件本身中文就已经乱码，下面为本人调试修改后可以正常打包可执行jar并中文不乱码的pom.xml配置文件。
<!--  spring boot 项目打包成 可执行 jar 包 必须添加 ， 打包方式 找到 当前项目目录  cmd  执行 mvn clean package -->
    <build>
        <plugins>
            <!-- 打包成可执行jar,防止中文乱码，必须要下面这一个插件  -->
            <plugin> 
                <groupId>org.apache.maven.plugins</groupId> 
                <artifactId>maven-compiler-plugin</artifactId> 
                <configuration> 
                <source>1.8</source> 
                <target>1.8</target> 
                <encoding>utf-8</encoding> 
                </configuration> 
            </plugin> 
            <plugin> 
                <groupId>org.springframework.boot</groupId> 
                <artifactId>spring-boot-maven-plugin</artifactId> 
                <configuration> 
                  <!-- 这里为项目启动类-->
                  <mainClass>com.szhz.StartupApplication</mainClass> 
                </configuration> 
                <executions> 
                  <execution> 
                    <goals> 
                      <goal>repackage</goal> 
                    </goals> 
                  </execution> 
                </executions> 
            </plugin> 
        </plugins>
    </build>


3、有时出现日志文件中是正常的，但控制台出现乱码，可能是日志的配置编码有问题