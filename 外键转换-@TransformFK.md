## 背景
试想这样一个场景：你有一个学生表，表中有个班级id字段，当查询学生信息时需要关联班级表把班级名称给查出来。

当数据对象中的外键id要转换成名称时，如果使用连表查询，就不得不放弃MybatisPlus、JPA等框架提供的单表查询增强功能。

所以这种表中的外键仅仅用来展示外键id对应的名字，而不会涉及外键表的查询条件时，在业务逻辑上就是等价于一个单表查询，可以用转换插件来实现

## 注解定义
```java
public @interface TransformFK {
    /**
     * 来源字段
     * <p>
     * 默认自动推断（推断规则：如注解标注的字段是userName，自动推断结果为“user”，“userId”或“userCode”）
     */
    String from() default "";

    /**
     * 外键表的 mapper-class，必须实现自BaseMapper接口
     */
    Class<? extends BaseMapper<?>> mapper();

    /**
     * 指定外键表bean的字段（想转换为哪个字段）
     */
    String to();
}
```

### 使用示例
外键转换功能依赖mybatis-plus，作为额外的扩展包，首先引入扩展包依赖：
```xml
     <dependency>
         <groupId>io.github.luo-zhan</groupId>
         <artifactId>transform-extension-for-mybatis-plus</artifactId>
         <version>2.0.0-RELEASE</version>
     </dependency>
```
接着在字段上使用`@TransformFK`注解：
```java
private Long classId;

@TransformFK(mapper = ClassMapper.class, to="name")
private String className;
```
mapper属性指定外键表的Mapper类，to属性指定外键表对应的实体中的目标字段，如班级实体有三个字段（id，name，desc），想将班级id转换成班级名称（name），to就指定“name”字段

> 注意，由于字段转换是在web层使用，直接使用dao层的类是不规范的做法，所以正规项目这种场景会用自定义转换去实现

### Enjoy transforming!