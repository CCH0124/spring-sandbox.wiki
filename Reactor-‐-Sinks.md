|Sink Type|publisher Type| subscribers|Behavior|
|---|---|---|---|
|one|Mono|N||
|many - unicast|Flux|1|subscriber can join late if required. messages will be stored in the memory.|
|many - multicast|Flux|N|late subscribers can not see the messages|
|many - replay|Flux|N|with replay of all values to late subscribers|


[varunvj | sink](https://medium.com/@varunvj.se/understanding-sink-in-reactive-programming-with-analogies-761cccd37494)