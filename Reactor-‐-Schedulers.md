
|Scheduler|of threads|Usage|
|---|---|---|
|boundedElastic|10 * number of cpu|Netwok/time-consuming/blocking operations|
|parallel|Number of CPU|CPU intensive tasks|
|single|1|A single dedicated thread for one-off tasks|
|immediate|N/A|Current thread|

Operator for Scheduling

|Operator|Usage|
|---|---|
|subscribeOn|for upstream|
|publishOn|for downstream|

[vinsguru | reactor-schedulers-publishon-vs-subscribeon](https://www.vinsguru.com/reactor-schedulers-publishon-vs-subscribeon/)

[dzone | spring-webflux-publishon-vs-subscribeon](https://dzone.com/articles/spring-webflux-publishon-vs-subscribeon)