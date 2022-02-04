# Springboot的配置文件使用和自动配置原理
## spring initialzer初始化向导  
1. 快速配置  
> - 父级maven的创建，类型为POM，父级maven是抽象的  
> - 微服务中，子级项目里的maven可以自动继承父级maven的配置，但需在pom文件里声明父级maven，
## 自定义springapplication
> 跳过没讲，官网有介绍，但需要理解一些规则  

##  配置文件的使用  
1. 配置文件  
> application是配置文件的默认名字，配置文件后缀使用``application.properties或者application.yml ``   
>> - properties  
>>> - 扁平格式   
对象.属性 = 值
>> - yaml  
>>> - 树形格式   
```
    {
     父级:
      子级：值
      兄：值  
    }
```
> 配置文件可以修改springboot配置默认值，如内嵌tomcat和她的一些参数。  
- 多个配置文件的读取**优先级**顺序为 yml——yaml——properties，配置内容是互补的，相同配置冲突下的加载不一样。  
配置较多时使用yml格式可能看的更清晰些。  
- 配件文件在不同位置的加载顺序为   
>> 

## SpringBoot自动配置原理
1. ``@EnableAutoConfiguration``注解
> 开启了自动配置，