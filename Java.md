Undertow servlet benchmarks:

boom -n 100000 -c 10000 http://localhost:9090

```
Summary:
  Total:	27.4547 secs
  Slowest:	19.4449 secs
  Fastest:	0.0000 secs
  Average:	2.1148 secs
  Requests/sec:	3507.7725
  Total data:	288915 bytes
  Size/request:	3 bytes

Status code distribution:
  [200]	96305 responses

Response time histogram:
  0.000 [33]	|
  1.944 [64290]	|∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
  3.889 [23450]	|∎∎∎∎∎∎∎∎∎∎∎∎∎∎
  5.833 [1550]	|
  7.778 [2192]	|∎
  9.722 [2373]	|∎
  11.667 [1574]	|
  13.611 [352]	|
  15.556 [253]	|
  17.500 [77]	|
  19.445 [161]	|

Latency distribution:
  10% in 0.1540 secs
  25% in 1.0891 secs
  50% in 1.7262 secs
  75% in 2.2982 secs
  90% in 3.4943 secs
  95% in 7.6688 secs
  99% in 11.3971 secs

Error distribution:
  [3695]	Get http://localhost:9090: dial tcp [::1]:9090: connectex: Nenhuma conexão pôde ser feita porque a máquina de destino as recusou ativamente.
```