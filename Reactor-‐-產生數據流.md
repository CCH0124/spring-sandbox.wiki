## 產收流
1. Flux

可以發出 `0..n` 元素的流

```java
Flux<Integer> just = Flux.just(1, 2, 3, 4);
```

2. Mono

可以發出 `0..1` 元素的流

```java
Mono<Integer> just = Mono.just(1);
```

`Flux` 和 `Mono` 都是 Reactive Streams `Publisher` 介面的實現。

```java
Publisher<String> just = Mono.just("Hello");
```

## 訂閱流

有了產生流，需要訂閱它才能發出元素。

