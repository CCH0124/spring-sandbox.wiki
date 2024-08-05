## Mapping Data
執行轉換

```java
@Test
    public void map_test() {
        List<Integer> eles = new ArrayList<>();
        Flux.just(1, 2, 3, 4)
                .log()
                .map(i -> i * 10)
                .log()
                .subscribe(eles::add);

        Assertions.assertIterableEquals(eles, List.of(10, 20, 30, 40));
    }
```

當 `onNext()` 被呼叫時，`map()` 將會被應用。

## Combining Two Streams
使用 `zip()` 函數，將另一個流與另一個流結合起來。

```java
    @Test
    public void zip_test() {
        List<String> eles = new ArrayList<>();
        Flux.just(1, 2, 3, 4)
            .log()
            .map(i -> i * 10)
            .zipWith(Flux.range(0, Integer.MAX_VALUE), 
                (one, two) -> String.format("First Flux: %d, Second Flux: %d", 
                one, two))
            .subscribe(eles::add);

        Assertions.assertIterableEquals(eles, List.of("First Flux: 10, Second Flux: 0",
        "First Flux: 20, Second Flux: 1",
        "First Flux: 30, Second Flux: 2",
        "First Flux: 40, Second Flux: 3"));
    }
```