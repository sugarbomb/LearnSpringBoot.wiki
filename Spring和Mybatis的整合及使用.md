## 1.准备数据库创建表
## 2.添加起步依赖
```
<!--mysql-->
        <dependency>
            <groupId>mysql</groupId>
            <artifactId>mysql-connector-java</artifactId>
　　　　　　　　<!--加了scope会导致application.yml文件报红，但不影响操作，可加可不加，不加application.yml文件不会报红-->
            <scope>runtime</scope>
        </dependency>

<!--mybatis-->
        <dependency>
            <groupId>org.mybatis.spring.boot</groupId>
            <artifactId>mybatis-spring-boot-starter</artifactId>
            <version>2.0.1</version>
        </dependency>
```
## 3.创建POJO
## 4.创建mapper接口
public interface UserMapper {
    public List findAllUser();
}
## 5.创建映射文件
## 6.配置yml 指定映射文件位置
## 7.创建启动类，加入注解扫描
## 8.创建service controller 进行测试