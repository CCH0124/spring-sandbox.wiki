## 使用註解定義 Bean
Spring 提供了以下等多個註解，這些註解可以直接標註在 Java 類別上，將它們定義成 Spring Bean。


| Annotation | Description |
| -- | -- |
| @Component | 此註解用於描述 Spring 中的 Bean，它是一個泛化的概念，僅表示容器中的一個元件（Bean），並且可以作用在應用的任何層次，例如 Service、Dao 層等。使用時只需將此註解標註在對應類別上即可。 |
| @Repository | 此註解用於將資料存取層（Dao 層）的類別標識為 Spring 中的 Bean，其功能與 `@Component` 相同。 |
| @Service | 此註解通常作用在業務層（Service 層），用於將業務層的類別標識為 Spring 中的 Bean，其功能與 `@Component` 相同。 |
| @Controller | 此註解通常作用在控制層（如 SpringMVC 的 Controller），用於將控制層的類別標識為 Spring 中的 Bean，其功能與 `@Component` 相同。|





