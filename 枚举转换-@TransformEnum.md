## 背景
枚举转换是最常见也是最简单的转换场景，常见的枚举类定义：
```java
public enum Sex {
    
    MALE(1, "男"),
    FEMALE(2, "女");

    private final Integer code;
  
    private final String text;

    Sex(int code, String text) {
       this.code = code;
       this.text = text;
    }

    public Integer getCode() {
        return this.code;
    }
 
    public String getText() {
        return this.text;
    }

}
```
Transformer要做的就是匹配编码值code，翻译成描述文本text，但是问题来了，每个枚举中的属性命名不一定按照code、text这种来，怎么知道枚举中的属性那个代表code，哪个代表text呢。

## Dict字典接口

Transformer中设计了一个接口`Dict`（字典），来帮助约束枚举的属性命名以实现枚举转换。

Dict结构：
```java

```

将业务枚举实现`Dict`，泛型是枚举编码值code的类型：
```java
public enum Sex implements Dict<Integer> {
    
    MALE(1, "男"),
    FEMALE(2, "女");

    Sex(Integer code, String text) {
        // 调用接口中的init方法初始化数据
        init(code, text);
    }
}
```
你会疑惑为啥枚举中的代码少了一大截，属性和get方法去哪了？

这是因为Dict不仅仅是个简单的接口，还增强了很多功能，其中最亮眼的就是枚举池设计（DictPool），所有的枚举的创建都委托给Dict的init方法来处理：

Dict中init源码：
```java
    /**
     * 初始化
     *
     * @param code 字典编码
     * @param text 字典文本
     */
    default void init(T code, String text) {
        DictPool.putDict(this, code, text);
    }
```
除此之外，Dict中还提供了getTextByCode（编码转文本），getByCode（编码转枚举），getAll（所有枚举项的集合，用于下拉框展示）等n多实用方法：

![image](https://user-images.githubusercontent.com/16471200/194697337-5ddda879-be43-4de1-b3c8-e09e2ca64d0e.png)

> Dict接口是个很棒的设计，即使不用来做字段转换光使用它来简化枚举代码也很有用，但因不属于本篇指南的重点，这里不详细介绍，感兴趣的朋友可以看源码

## 枚举转换注解介绍
`@TransformEnum`注解定义如下：
```java
/**
 * 枚举转换
 */
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Target({ElementType.FIELD})

@Transform(transformer = EnumTransformer.class)
public @interface TransformEnum {
    /**
     * 来源字段
     * <p>
     * 默认自动推断（推断规则：如注解标注的字段是userName，自动推断结果为“user”，“userId”或“userCode”）
     */
    @AliasFor(annotation = Transform.class)
    String from() default "";

    /**
     * 枚举class，必须实现了Dict接口
     */
    Class<? extends Dict<?>> value();

}
```
from属性指定来源字段，对谁转换就填那个字段；value属性指定枚举类，可以注意的到value的类型定义，传入的class须实现Dict接口。

## 使用说明

### 1、按照上述示例改造代码实现Dict接口
```java
public enum Sex implements Dict<Integer> {
    
    MALE(1, "男"),
    FEMALE(2, "女");

    Sex(Integer code, String text) {
        init(code, text);
    }
}
```
注意：如果是项目中已经有了大量传统的枚举定义，改造成本较大的话，并不是一定强制要改造成**构造方法使用init方式**才能使用，只要在枚举类中定义了`getCode()`和`getText()`两个方法即可，如下所示也是没问题的
```java
public enum Sex implements Dict<Integer> {
    
    MALE(1, "男"),
    FEMALE(2, "女");

    @Getter
    private final Integer code;

    @Getter
    private final String text;

    Sex(int code, String text) {
       this.code = code;
       this.text = text;
    }

    // 重写了Dict接口中的getCode方法
    @Override
    public Integer getCode() {
        return this.code;
    }
    // 重写了Dict接口中的getText方法
    @Override
    public String getText() {
        return this.text;
    }
}
```
### 2、在字段上使用`@TransformEnum`注解，并指定枚举类

```java
// 性别-枚举（0-男，1-女）
private Integer sex;

// 性别名称（枚举转换，指定枚举类）
@TransformEnum(Sex.class)
private String sexName;
```
### 3、🎉 Enjoy Transforming！


