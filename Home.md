
基于https://github.com/jcoleman/tomcat-redis-session-manager 修改而来，主要是修改了序列化方法为kryo库，经过测试性能高了40%

使用方法：
1. 把下列jar包拷贝到tomcat的lib目录
commons-pool2-2.2.jar
jedis-2.5.2.jar
tomcat-juli-7.0.63.jar
tomcat-redis-session-manager-2.0.jar
kryo-3.0.4-SNAPSHOT
minlog-1.3.0.jar
objenesis-2.1.jar
reflectasm-1.10.1-shaded.jar

2. 修改context.xml，这里修改方法与https://github.com/jcoleman/tomcat-redis-session-manager  中的wiki完全一样

3. 确保webapp中保存到session中的对象都实现了serializable接口

4. 重新启动tomcat

其他限制和功能参考https://github.com/jcoleman/tomcat-redis-session-manager 中的wiki和博客http://blog.csdn.net/yao219/article/details/48374399
