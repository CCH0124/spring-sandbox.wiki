1. @RequestMapping

基於 @Controller 類別中請求處理方法。用於應設於哪個 URL 路徑，其還包含以下設定
- method: HTTP methods
- params: 根據 HTTP 參數的存不存在或值過濾請求
- headers: 根據 HTTP 表頭參數的存不存在或值過濾請求
- consumes: 此 HTTP method 可以在 HTTP 請求載體中使用哪些 Media Type
- produces: 此 HTTP method 可以在 HTTP 回應載體中產生哪些 Media Type

`@GetMapping`、`@PostMapping`、`@PutMapping`、`@DeleteMapping` 和 `@PatchMapping` 是 `@RequestMapping` 的不同變體，分別對應不同的 HTTP Method。