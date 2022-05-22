# Spark
## SparkSQL
### Caused by: java.lang.ClassNotFoundException: com.esotericsoftware.kryo.pool.KryoFactory
原因：sparksql原来使用com.esotericsoftware.kryo:kryo:jar:2.21，但其他的依赖中包含com.esotericsoftware.kryo:kryo:jar:2.24.0，
在多版本同时存在的情况下，Java 类加载器加载到了高版本的 kryo。由于高低版本不兼容，因为sparksql报错。

使用下面的命令排查冲突的依赖：

```
mvn -Dverbose dependency:tree | grep -i "omitted for conflict"
```
<img width="896" alt="image" src="https://user-images.githubusercontent.com/63184217/169692964-fac7be1e-009c-4ba8-96fa-ee0e52e064d7.png">


参考文档：https://www.playpi.org/2019112901.html
# Flink
# Other