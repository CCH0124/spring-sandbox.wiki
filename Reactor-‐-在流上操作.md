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

