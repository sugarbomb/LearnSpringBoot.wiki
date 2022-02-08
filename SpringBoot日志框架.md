# Spring的日志框架
## Java混乱的日志历史 
- 日志框架 log4j（个人开源）,jul（SUN仿品，整合在java里）  
- log4j的再发展   
log4j2（apatch开发，性能比log4j更高），logback（log4j作者重新编写，性能更高）

**由于很混乱，建议通过接口（jcl或slf4j）实现日志记录**  
### 日志门面 jcl（SUN公司），slf4j（log4j作者编写，性能安全性更好）  
> 适配器 桥接器  

## springboot的日志  
### 默认配置  
- logback+slf4j  
### 使用  
- 日志级别（*） 
```
{
Looger looger = LoogerFactory.getLooger(class)  
looger.trace("message");追踪  
looger.debug();调试  
looger.info();信息    
looger.warn();警告   
logger.error();错误
}
```   
### 配置日志  
logging.level.com.feng2020=debug  
logging.file.name=springbootlog.log  
logging.file.path=E:\IdeaProjects\demo  
logging.file.max-size=5MB  
