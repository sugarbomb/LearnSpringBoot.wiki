
**[Mybatis](https://mybatis.org/mybatis-3/zh/index.html)  是一款优秀的持久层框架，它支持自定义 SQL、存储过程以及高级映射。**   
**MyBatis 可以通过简单的 XML 或注解来配置和映射原始类型、接口和 Java POJO（Plain Old Java Objects，普通老式 Java 对象）为数据库中的记录。**  

## 1.准备数据库创建表

## 2.添加POM依赖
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
**属性名与数据库列名对应 否则无法解析 也要添加构构造方法**
```
{
public class sqltest {
    private int test_id; 
    private String test_name;

    public int getTest_id() {
        return test_id;
    }

    public void setTest_id(int test_id) {
        this.test_id = test_id;
    }

    public String getTest_name() {
        return test_name;
    }

    public void setTest_name(String test_name) {
        this.test_name = test_name;
    }
}
}
```
```
{
CREATE TABLE table (
test_id int primary key主键 no NULL非空 unique唯一  auto_increment自增
test_name char
)engine=InnoDB default charset=utf-8
}
```
## 4.创建mapper接口
UserMapper.class
```
public interface UserMapper {
    List findAllUser();
}
```
## 5.创建映射文件
UserMapper.xml
**程序员可以提供一个接口，然后提供对应接口的一个mapper.xml文件。MyBatis会自动将对应接口的一个mapper.xml文件。**  
**MyBatis会自动将接口和xml文件进行绑定。实际上就是MyBatis会根据接口和对应的xml文件创建接口的实现类。也就是说可以得到接口类型的对象，方便方法的调用。**  
### 模板 
```
{
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace=" ">/*命名空间*/
    <select id="findAllUser"  resultType="com.example.demo.pojo.sqltest">
/* id="selById" parameterType="int"接收值 resultType="User"*/
        SELECT * FROM mysqltest;
    </select>
</mapper>
}
```
**要点**
- xml 文件名要和接口名一致 UserMapper.class--UserMapper.xml
- 配置文件中的命名空间要和接口名一致 namespace="com.example.demo.mapper.UserMapper"--UserMapper.class
- id和和接口中的方法名一致 id="findAllUser"--public interface UserMapper { List findAllUser(); }
当需要扫描多个接口时，可以使用package标签，扫描包下的所有接口
## 6.配置yml 
```
spring:
  datasource:
    url: jdbc:mysql://127.0.0.1:3306/basetest?characterEncoding=utf8&useSSL=false&serverTimezone=GMT%2B8 /*注意更改数据库名*/
    username: root
    password: 123456
    driver-class-name: com.mysql.cj.jdbc.Driver

mybatis:
  mapper-locations: classpath:mybatis/mapper/*Mapper.xml /*指定扫描映射文件位置*/
  type-aliases-package: com.example.demo.pojo
```

## 7.创建启动类，加入注解扫描
### 也可以指定一个包名，MyBatis 会在包名下面搜索需要的 Java Bean，并匹配java类名，简化全限定名  
扫描包名`  type-aliases-package: com.example.demo.pojo`  
>  `<select id="findAllUser"  resultType="com.example.demo.pojo.sqltest"> `   
简化->  
> `<select id="findAllUser"  resultType="sqltest">`
## 8.创建service controller 进行测试


## SQL 映射文件几个元素
### 查询语句 
```
<select
  id="selectPerson"
  parameterType="int"
  parameterMap="deprecated"
  resultType="hashmap"
  resultMap="personResultMap"
  flushCache="false"
  useCache="true"
  timeout="10"
  fetchSize="256"
  statementType="PREPARED"
  resultSetType="FORWARD_ONLY">
```
### 数据变更语句
```
<insert
  id="insertAuthor"
  parameterType="domain.blog.Author"
  flushCache="true"
  statementType="PREPARED"
  keyProperty=""
  keyColumn=""
  useGeneratedKeys=""
  timeout="20">

<update
  id="updateAuthor"
  parameterType="domain.blog.Author"
  flushCache="true"
  statementType="PREPARED"
  timeout="20">

<delete
  id="deleteAuthor"
  parameterType="domain.blog.Author"
  flushCache="true"
  statementType="PREPARED"
  timeout="20">

```