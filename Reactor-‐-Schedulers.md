
|Scheduler|Usage|
|---|---|
|boundedElastic|Netwok/time-consuming/blocking operations|
|parallel|CPU intensive tasks|
|single|A single dedicated thread for one-off tasks|
|immediate|Current thread|

Operator for Scheduling

|Operator|Usage|
|---|---|
|subscribeOn|for upstream|
|publishOn|for downstream|