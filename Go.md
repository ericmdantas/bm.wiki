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
  Total:        3.6620 secs
  Slowest:      3.1656 secs
  Fastest:      0.0000 secs
  Average:      0.2157 secs
  Requests/sec: 27271.7348
  Total data:   299607 bytes
  Size/request: 3 bytes

Status code distribution:
  [200] 99869 responses

Response time histogram:
  0.000 [398]   |
  0.317 [89687] |????????????????????????????????????????
  0.633 [2057]  |
  0.950 [1422]  |
  1.266 [1358]  |
  1.583 [200]   |
  1.899 [436]   |
  2.216 [661]   |
  2.532 [2346]  |?
  2.849 [633]   |
  3.166 [671]   |

Latency distribution:
  10% in 0.0155 secs
  25% in 0.0490 secs
  50% in 0.0600 secs
  75% in 0.1121 secs
  90% in 0.2822 secs
  95% in 1.2513 secs
  99% in 2.5954 secs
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