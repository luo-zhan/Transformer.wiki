## 定义
所谓解包器，就是把原始数据从包装类中解析出来的类，Transformer支持在方法上使用@Transform开启自动转换功能，但是要求方法返回值必须是集合或者Bean对象，那如果返回类型上有包装类如IPage，ResultWrapper等怎么办？

如下所示，常见的两种场景：
```java
// 1、使用IPage包装，常见于分页查询
@Transform
public IPage<StudentVO> getStudentPage() {
...
}

// 2、使用ResultWrapper包装，常见于统一返回数据格式
@Transform
public ResultWrapper<IPage<StudentVO>> getStudentWrapper() {
    return ResultWrapper.success(getStudentPage());
}
```
如上，Transformer是无法识别返回特殊类型的，这时就需要解包器Unwrapper上场了

## 解包器示例
在Transformer的myabatis-plus扩展包中，已经实现了IPage的UnWrapper，源码如下：
```java
/**
 * mybatis-plus的IPage解包器
 */
public class IPageUnWrapper<T> implements UnWrapper<IPage<T>> {

    @Override
    public Object unWrap(IPage<T> source) {
        return source.getRecords();
    }

}
```
实现非常简单，框架IPageUnWrapper实现UnWrapper接口，并指定目标类型的泛型，在方法中实现目标类型的解包逻辑，需要注意的是，解包后的类型虽然定义为Object，但实际上必须是返回集合或者Bean

然后注册到spring容器中就能生效了：
```
    /**
     * 注册IPage解包器
     */
    @Bean
    public IPageUnWrapper<Object> iPageUnWrapper() {
        return new IPageUnWrapper<>();
    }
```


如果要使用Transformer的mybatis-plus扩展包，需要多添加一个依赖：
```xml
<dependency>
   <groupId>io.github.luo-zhan</groupId>
   <artifactId>transform-spring-boot-starter</artifactId>
   <version>2.0.0-RELEASE</version>
</dependency>
<!--添加mybatis0-plus的扩展包 -->
<dependency>
    <groupId>io.github.luo-zhan</groupId>
    <artifactId>transform-extension-for-mybatis-plus</artifactId>
    <version>2.0.0-RELEASE</version>
</dependency>

> 完整代码见demo示例中的`TransformExtendForMyBatisPlusAutoConfiguration`类

```
## 自定义解包器
接下来说说自定义解包器，以统一返回数据格式的ResultWrapper类为例（有的会叫做Result，R，都一样）
定义一个ResultUnWrapper类：
```java
    /**
     * ResultWrapper的解包器
     */
    public static class ResultUnWrapper implements UnWrapper<ResultWrapper<?>> {
        @Override
        public Object unWrap(ResultWrapper<?> source) {
            Object data = source.getData();
            if (data instanceof IPage) { 
                // 如果是分页的话要拿到里面的集合数据
                return ((IPage<?>) data).getRecords();
            }
            // List或bean直接返回
            return data;
        }
    }
```
因为ResultUnWrapper包装的数据有可能是分页数据，所以需要额外处理一下。同样的，要确保解包之后返回类型是集合或者Bean。

接着写个配置类，注入spring容器即可：
```java
/**
 * 转换插件配置\
 */
@Configuration
public class TransformConfig {

    @Bean
    public ResultUnWrapper resultUnWrapper() {
        return new ResultUnWrapper();
    }
}
```

> 完整代码见demo示例中的`TransformConfig`类
