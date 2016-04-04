# Node benchmarks

### Vanilla
```
Summary:
  Total:        7.9484 secs
  Slowest:      2.9260 secs
  Fastest:      0.0000 secs
  Average:      0.2081 secs
  Requests/sec: 11311.4558
  Total data:   269724 bytes
  Size/request: 3 bytes

Status code distribution:
  [200] 89908 responses

Response time histogram:
  0.000 [5]     |
  0.293 [80314] |????????????????????????????????????????
  0.585 [2334]  |?
  0.878 [1822]  |
  1.170 [1145]  |
  1.463 [1760]  |
  1.756 [920]   |
  2.048 [328]   |
  2.341 [515]   |
  2.633 [644]   |
  2.926 [121]   |

Latency distribution:
  10% in 0.0155 secs
  25% in 0.0256 secs
  50% in 0.1271 secs
  75% in 0.1729 secs
  90% in 0.4510 secs
  95% in 1.1225 secs
  99% in 2.1780 secs
```

### Express
```
Summary:
  Total:        12.4488 secs
  Slowest:      3.5801 secs
  Fastest:      0.0000 secs
  Average:      0.2787 secs
  Requests/sec: 6162.3572
  Total data:   230142 bytes
  Size/request: 3 bytes

Status code distribution:
  [200] 76714 responses

Response time histogram:
  0.000 [3]     |
  0.358 [65473] |????????????????????????????????????????
  0.716 [3690]  |??
  1.074 [989]   |
  1.432 [2000]  |?
  1.790 [2379]  |?
  2.148 [817]   |
  2.506 [919]   |
  2.864 [144]   |
  3.222 [142]   |
  3.580 [158]   |

Latency distribution:
  10% in 0.0230 secs
  25% in 0.0320 secs
  50% in 0.0870 secs
  75% in 0.2590 secs
  90% in 0.7052 secs
  95% in 1.5850 secs
  99% in 2.2660 secs
```

### Koa
```
Summary:
  Total:        11.3190 secs
  Slowest:      3.6445 secs
  Fastest:      0.0000 secs
  Average:      0.2490 secs
  Requests/sec: 7093.7637
  Total data:   240882 bytes
  Size/request: 3 bytes

Status code distribution:
  [200] 80294 responses

Response time histogram:
  0.000 [59]    |
  0.364 [71260] |????????????????????????????????????????
  0.729 [857]   |
  1.093 [1354]  |
  1.458 [1592]  |
  1.822 [2276]  |?
  2.187 [970]   |
  2.551 [1302]  |
  2.916 [559]   |
  3.280 [53]    |
  3.645 [12]    |

Latency distribution:
  10% in 0.0245 secs
  25% in 0.0324 secs
  50% in 0.0861 secs
  75% in 0.1495 secs
  90% in 0.7480 secs
  95% in 1.6218 secs
  99% in 2.4988 secs
```