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
class User {
    UserService userService;

    @Autowired
    User(UserService userService) {
        this.userService= userService;
    }
}
```

**Setter injection**
```java
class User {
    UserService userService;

    @Autowired
    void setUserService(UserService  userService) {
        this.userService= userService;
    }
}
```

**Field injection**

```java
class User {
    @Autowired
    UserService userService;
}
```

**Arg Injection**

```java
class User {
    UserService userService;

    public User(@Autowired UserService  userService) {
        this.userService= userService;
   }
```