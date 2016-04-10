# Go benchmarks

### Vanilla

```
Summary:
  Total:	3.3396 secs
  Slowest:	2.7874 secs
  Fastest:	0.0000 secs
  Average:	0.2453 secs
  Requests/sec:	29762.9724
  Total data:	298191 bytes
  Size/request:	3 bytes

Status code distribution:
  [200]	99397 responses

Response time histogram:
  0.000 [136]	|
  0.279 [86093]	|∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
  0.557 [3639]	|∎
  0.836 [2333]	|∎
  1.115 [2704]	|∎
  1.394 [695]	|
  1.672 [1214]	|
  1.951 [1307]	|
  2.230 [806]	|
  2.509 [382]	|
  2.787 [88]	|

Latency distribution:
  10% in 0.0665 secs
  25% in 0.0891 secs
  50% in 0.1196 secs
  75% in 0.2157 secs
  90% in 0.4780 secs
  95% in 1.0684 secs
  99% in 2.1160 secs
```

### Httprouter

```
Summary:
  Total:	3.4736 secs
  Slowest:	2.8316 secs
  Fastest:	0.0000 secs
  Average:	0.2014 secs
  Requests/sec:	28424.4780
  Total data:	296208 bytes
  Size/request:	3 bytes

Status code distribution:
  [200]	98736 responses

Response time histogram:
  0.000 [582]	|
  0.283 [86077]	|∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
  0.566 [3694]	|∎
  0.849 [2100]	|
  1.133 [1564]	|
  1.416 [1105]	|
  1.699 [1044]	|
  1.982 [2134]	|
  2.265 [140]	|
  2.548 [234]	|
  2.832 [62]	|

Latency distribution:
  10% in 0.0055 secs
  25% in 0.0591 secs
  50% in 0.0876 secs
  75% in 0.1321 secs
  90% in 0.3688 secs
  95% in 1.0733 secs
  99% in 1.8699 secs
```

### Negroni

```
Summary:
  Total:        4.3422 secs
  Slowest:      3.2363 secs
  Fastest:      0.0000 secs
  Average:      0.1881 secs
  Requests/sec: 22420.2260
  Total data:   292059 bytes
  Size/request: 3 bytes

Status code distribution:
  [200] 97353 responses

Response time histogram:
  0.000 [1213]  |
  0.324 [86039] |????????????????????????????????????????
  0.647 [2608]  |?
  0.971 [1175]  |
  1.295 [1683]  |
  1.618 [982]   |
  1.942 [1680]  |
  2.265 [950]   |
  2.589 [615]   |
  2.913 [365]   |
  3.236 [43]    |

Latency distribution:
  10% in 0.0015 secs
  25% in 0.0105 secs
  50% in 0.0560 secs
  75% in 0.0951 secs
  90% in 0.3648 secs
  95% in 1.2271 secs
  99% in 2.2781 secs
```