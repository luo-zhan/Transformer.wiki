## @TransformDict
数据字典一般适用于字典项有可能改变的情况，会建立一张数据字典表存储各种数据字典数据

Transformer已经提供了@TransformDict注解，定义如下：
```java
/**
 * 数据字典转换
 *
 * @author R
 */
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Target({ElementType.FIELD})

@Transform
public @interface TransformDict {

    /**
     * 来源字段
     * <p>
     * 默认自动推断（推断规则：如注解标注的字段是userName，自动推断结果为“user”，“userId”或“userCode”）
     */
    @AliasFor(annotation = Transform.class)
    String from() default "";

    /**
     * 组名
     * 数据字典中有许多不同的组，如”sex“，”orderType“等等
     */
    String group();

}
```
## 使用说明
数据字典因为和业务相关，所以要先自定义一个数据字典转换器：
```java
/**
 * 数据字典转换器（示例）
 */
@Component
public class DictTransformer implements IDictTransformer<Integer> {
    @Resource
    private DictionaryService dictionaryService;
    @Override
    public String transform(@Nonnull Integer originalValue, String group) {
        // 实际情况这里可以调用远程服务或本地服务
        return dictionaryService.getText(group, originalValue);
    }
}
```
注意：
1. 实现IDictTransformer接口，泛型是数据字典中字典编码的类型
2. 在类上加上`@Component`加入spring容器，Transformer会在启动时扫描`IDictTransformer`接口的实现类，扫描到了实现类才能使用字典转换功能。

实现方法中根据你的实际情况实现转换逻辑，注意group指的就是数据字典中的“组名”或者叫“类型”，如“sex”、“orderType”等等。

然后就可以在字段上使用`@TransformDict`注解开启转换功能了
```java
// 班干部id
private Integer classLeader;

// 班干部名称（数据字典转换）
@TransformDict(group = "classLeader")
private String classLeaderName;
```