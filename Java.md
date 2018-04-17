1、静态方法只能访问静态变量，原因是非静态变量属于对象，静态方法访问时，可能还没有对应的对象；
2、Java序列化两种方式，一种是直接继承Serializable接口，另外一种是继承Externalizable接口（Externalizable与是继承自Serializable接口，只不过多了两个方法，一个是序列化writeExternal，一个是readExternal，分别用于序列化读与写《可以控制对象序列化哪些字段，哪些不序列化》），

3、方法中的匿名内部类若想访问方法中的变量，那么该变量需要被定义为final

4、Java 8 中的另一个变化是引入了默认方法和接口的静态方法，它改变了人们认识类库的方式，接口中的方法也可以包含代码体了。

5、一些操作在有序的流上开销更大，调用unordered 方法消除这种顺序就能解决该问题。大多数操作都是在有序流上效率更高，比如filter、map 和reduce 等。

6、这会带来一些意想不到的结果，比如使用并行流时，forEach 方法不能保证元素是按顺序处理的。如果需要保证按顺序处理，应该使用forEachOrdered 方法.

7、你希望使用一个特定的集合收集值，而且你可以稍后指定该集合的类型。比如，你可能希望使用TreeSet，而不是由框架在背后自动为你指定一种类型的Set。此时就可以使用toCollection，它接受一个函数作为参数，来创建集合如使用toCollection，用定制的集合收集元素stream.collect(toCollection(TreeSet::new));

8、数据分块用收集器partitioningBy，它接受一个流，并将其分成两部分。它使用Predicate 对象判断一个元素应该属于哪个部分，并根据布尔值返回一个Map 到列表。因此，对于true List 中的元素，Predicate 返回true；对其他List 中的元素，Predicate 返回false。如
将艺术家组成的流分成乐队和独唱歌手两部分
public Map<Boolean, List<Artist>> bandsAndSolo(Stream<Artist> artists) {
return artists.collect(partitioningBy(artist -> artist.isSolo()));
}

9、数据分组是一种更自然的分割数据操作，与将数据分成ture 和false 两部分不同，可以使用任意值对数据分组。比如现在有一个由专辑组成的流，可以按专辑当中的主唱对专辑分组。如
public Map<Artist, List<Album>> albumsByArtist(Stream<Album> albums) {
return albums.collect(groupingBy(album -> album.getMainMusician()));
}

10、mapping 允许在收集器的容器上执行类似map 的操作。但是需要指明使用什么样的集合类存储结果，比如toList。

11、 Java编译javac Test.java
     运行 java -Xms120m -Xss128k Test
     java命令的class文件没有带.class.

12、maven打包时跳过测试 mvn install -DskipTests 或者 mvn install -Dmaven.test.skip=true或者
<build>  
    <plugins>  
      <plugin>  
        <groupId>org.apache.maven.plugins</groupId>  
        <artifactId>maven-surefire-plugin</artifactId>  
        <version>2.18.1</version>  
        <configuration>  
          <skipTests>true</skipTests>  
        </configuration>  
      </plugin>  
    </plugins>  
  </build>  