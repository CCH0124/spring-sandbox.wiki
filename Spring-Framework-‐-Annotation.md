- @SpringBootApplication
- @RestController
- @Autowired
- @Value
- @Enable
- @Configuration
- @Bean



## DI 相關註釋

1. @Autowired
可以使用 `@Autowired` 來標記，Spring 將解析和注入的依賴項。

**Constructor injection**

```java
@Controller
public class CarConstructorController {

    private CarService carService;
    
    @Autowired
    CarConstructorController(CarService carService) {
        this.carService = carService;
    }
}
```

**Setter injection**
```java
@Controller
public class CarSetterController {

    private CarService carService;
    
    @Autowired
    void setCarService(CarService  carService) {
        this.carService = carService;
    }
}
```

**Field injection**

```java
@Controller
public class CarController {
    @Autowired
    private CarService carService;

    public void get() {
        carService.out();
        System.out.println("Controller Layer");
    }
}
```

**Arg Injection**

```java
@Controller
public class CarArgController {

    private CarService carService;
    
    public CarArgController(@Autowired CarService carService) {
        this.carService = carService;
    }
}
```

2. @Bean

在 Spring 中，構成應用程式主要架構，並由 Spring IoC 容器管理的物件稱為 Bean。 Bean 是 Spring IoC 容器實例化、組裝和管理的物件。

此註釋可作用於方法。`@Bean` 是一個實例化 Spring bean 的工廠方法

```java
@Target({ElementType.METHOD, ElementType.ANNOTATION_TYPE})
@Retention(RetentionPolicy.RUNTIME)
@Documented
public @interface Bean {

	/**
	 * Alias for {@link #name}.
	 * <p>Intended to be used when no other attributes are needed, for example:
	 * {@code @Bean("customBeanName")}.
	 * @since 4.3.3
	 * @see #name
	 */
	@AliasFor("name")
	String[] value() default {};
...
}
```

```java
@Configuration
@ComponentScan(basePackageClasses = Vehicle.class)
public class Config {
    @Bean
    public Brand getBrand() {
        return new Brand("volvo", 1844);
    }
}
```

預設上產生的 Bean 與工廠方法具有相同的名稱。如果想以不同的方式命名它，可以使用 name 參數進行別名上的設定。

```java
@Configuration
@ComponentScan(basePackageClasses = Vehicle.class)
public class Config {
    @Bean("brand")
    public Brand getBrand() {
        return new Brand("volvo", 1844);
    }
}
```

>注意，所有用 `@Bean` 註解的方法都必須在 `@Configuration` 類別中

3. @Qualifier

透過 `@Qualifier` 和 `@Autowired` 來提供想要在不明確的情況下使用的 Bean。




