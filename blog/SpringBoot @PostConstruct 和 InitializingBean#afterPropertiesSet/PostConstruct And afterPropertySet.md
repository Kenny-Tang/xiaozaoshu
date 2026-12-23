
在 Spring Boot 中，`@PostConstruct` 和 `InitializingBean.afterPropertiesSet()` 都用于 Bean 初始化阶段执行自定义逻辑。

它们的功能非常相似，但在执行顺序、实现方式、与 Spring 框架的耦合程度，以及实际使用场景上存在区别。

先说结论：

> `@PostConstruct` 比 `afterPropertiesSet()` 更早执行。
>
> 两者都在依赖注入完成后执行，而且都发生在 Spring Bean 初始化完成之前。

## 一、两者的基本用法

### 1. @PostConstruct 注解

`@PostConstruct` 是生命周期回调注解。

```
import jakarta.annotation.PostConstruct;
import org.springframework.stereotype.Component;

@Component
public class UserService {

    @PostConstruct
    public void init() {
        System.out.println("@PostConstruct 执行");
    }
}
```

Spring 创建 `UserService` Bean 后，会自动调用 `init()`。

你不需要手动调用这个方法，也不需要实现任何接口。

注意导包：

- Spring Boot 3.x / 4.x：使用 `jakarta.annotation.PostConstruct`
- Spring Boot 2.x：通常使用 `javax.annotation.PostConstruct`

### 2. InitializingBean.afterPropertiesSet()

`afterPropertiesSet()` 是 Spring 提供的初始化生命周期接口方法。

```
import org.springframework.beans.factory.InitializingBean;
import org.springframework.stereotype.Component;

@Component
public class UserService implements InitializingBean {

    @Override
    public void afterPropertiesSet() throws Exception {
        System.out.println("afterPropertiesSet 执行");
    }
}
```

这里有两个关键点：

1. 必须实现 `InitializingBean` 接口。
2. Spring 会在 Bean 的属性填充和依赖注入完成后，自动调用 `afterPropertiesSet()`。

注意：`@Override` 本身不会触发初始化，它只是说明这个方法实现或重写了父类型的方法。

## 二、核心区别

| 对比项       | `@PostConstruct`    | `afterPropertiesSet()`   |
| --------- | ------------------- | ------------------------ |
| 实现方式      | 添加注解                | 实现 `InitializingBean` 接口 |
| 执行顺序      | 先执行                 | 后执行                      |
| 触发时机      | 依赖注入完成后             | 依赖注入完成后                  |
| Spring 耦合 | 较低                  | 较高                       |
| 方法名称      | 自定义                 | 必须叫 `afterPropertiesSet` |
| 异常声明      | 可以声明运行时异常，但不能声明受检异常 | 可以声明 `throws Exception`  |
| 底层处理      | `BeanPostProcessor` | Spring Bean 初始化机制        |
| 常见用途      | 普通初始化逻辑             | Spring 相关的初始化逻辑          |

其中最重要的是执行顺序。

## 三、Spring Bean 的完整初始化顺序

假设一个 Bean 同时使用了三种初始化方式：

```
@Component
public class MyService implements InitializingBean {

    public MyService() {
        System.out.println("1. 构造方法");
    }

    @PostConstruct
    public void init() {
        System.out.println("2. @PostConstruct");
    }

    @Override
    public void afterPropertiesSet() {
        System.out.println("3. afterPropertiesSet");
    }

    public void customInit() {
        System.out.println("4. customInit");
    }
}
```

假设还通过 Bean 定义指定了 `customInit` 为初始化方法（例如 `@Bean(initMethod = "customInit")`），执行顺序就是：

1

实例化 Bean：调用构造方法

2

属性填充：@Autowired / @Value 等

3

BeanPostProcessor 前置处理

4

@PostConstruct

5

InitializingBean.afterPropertiesSet()

6

自定义 initMethod

7

BeanPostProcessor 后置处理

8

Bean 初始化完成

这里是简化的常规流程。`@PostConstruct` 实际上是在初始化前置处理器阶段由相关 `BeanPostProcessor` 调用的，并不是完全独立于前置处理阶段。

Spring 官方文档也明确规定了三种初始化回调的顺序：`@PostConstruct` → `afterPropertiesSet()` → 自定义 `init` 方法。

[image](https://www.google.com/s2/favicons?domain=https://docs.spring.io\&sz=32)

Spring Documentation



## 四、底层源码是怎么实现的？

理解这部分，对阅读 Spring 源码特别有帮助。

核心逻辑位于：

```
AbstractAutowireCapableBeanFactory
    .initializeBean(...)
```

简化后的核心调用：

```
protected Object initializeBean(
        String beanName,
        Object bean,
        RootBeanDefinition mbd) {

    // 1. 执行 BeanPostProcessor 前置处理
    Object wrappedBean =
            applyBeanPostProcessorsBeforeInitialization(
                    bean, beanName);

    // 2. 执行初始化方法
    invokeInitMethods(beanName, wrappedBean, mbd);

    // 3. 执行 BeanPostProcessor 后置处理
    wrappedBean =
            applyBeanPostProcessorsAfterInitialization(
                    wrappedBean, beanName);

    return wrappedBean;
}
```

具体来说：

`@PostConstruct`

由 `CommonAnnotationBeanPostProcessor`（通过其父类的生命周期注解处理机制）在 `postProcessBeforeInitialization()` 阶段调用。

`afterPropertiesSet()`

由 `invokeInitMethods()` 检测 Bean 是否实现 `InitializingBean` 后调用。

这就解释了为什么 `@PostConstruct` 总是在 `afterPropertiesSet()` 之前执行。

## 五、能不能同时使用？

可以。

```
@Component
public class TestService implements InitializingBean {

    @PostConstruct
    public void init() {
        System.out.println("执行 PostConstruct");
    }

    @Override
    public void afterPropertiesSet() {
        System.out.println("执行 afterPropertiesSet");
    }
}
```

输出：

```
执行 PostConstruct
执行 afterPropertiesSet
```

不过，有个值得注意的特殊情况：

```
@Component
public class TestService implements InitializingBean {

    @PostConstruct
    @Override
    public void afterPropertiesSet() {
        System.out.println("初始化");
    }
}
```

这种写法是合法的，而且正常情况下只会执行一次。

原因是 Spring 会识别该方法已经作为初始化生命周期方法执行过，避免 `InitializingBean` 的重复调用。

所以如果你在项目里看到：

```
@PostConstruct
@Override
public void afterPropertiesSet() {
    // 初始化逻辑
}
```

一般没必要同时添加两个标记。保留 `@Override` 并实现 `InitializingBean`，或者改成单独的 `@PostConstruct` 方法即可。

## 六、实际开发应该使用哪个？

普通业务开发，优先使用 `@PostConstruct`。

例如初始化本地缓存、检查配置、构建内存数据结构：

```
@Service
public class ConfigService {

    private Map<String, String> configMap;

    @PostConstruct
    public void init() {
        configMap = new HashMap<>();
        configMap.put("timeout", "3000");
        configMap.put("retry", "3");
    }
}
```

如果正在编写与 Spring 容器生命周期紧密关联的框架组件，实现 `InitializingBean` 也是合理的。

但还要区分一个重要场景：Bean 初始化完成，不等于整个 Spring Boot 应用已经启动完成。

例如启动后需要执行数据库预热、任务调度初始化等操作，可以考虑：

```
@Component
public class StartupService {

    @EventListener(ApplicationReadyEvent.class)
    public void onReady() {
        System.out.println("Spring Boot 应用已经准备就绪");
    }
}
```

`ApplicationReadyEvent` 更适合需要在 Spring Boot 启动完成后执行的逻辑，而不是放到 Bean 的初始化方法中。

## 七、最终总结

| 你的需求                  | 推荐方式                         |
| --------------------- | ---------------------------- |
| Bean 注入完成后执行初始化       | `@PostConstruct`             |
| 实现 Spring 框架组件的初始化契约  | `InitializingBean`           |
| 使用 `@Bean` 自定义初始化方法   | `@Bean(initMethod = "...")`  |
| 所有常规单例 Bean 初始化完成后执行  | `SmartInitializingSingleton` |
| Spring Boot 应用准备就绪后执行 | `ApplicationReadyEvent`      |

最值得记住的两句话：

1. `@PostConstruct` 和 `afterPropertiesSet()` 都是 Bean 级别的初始化回调，前者先执行。
2. `ApplicationReadyEvent` 是应用级别的启动完成事件，与前两者不是同一阶段。