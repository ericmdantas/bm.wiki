# Go benchmarks

### Vanilla

```
Summary:
  Total:        3.8404 secs
  Slowest:      3.1720 secs
  Fastest:      0.0000 secs
  Average:      0.1984 secs
  Requests/sec: 25675.9843
  Total data:   295815 bytes
  Size/request: 3 bytes

Status code distribution:
  [200] 98605 responses

Response time histogram:
  0.000 [662]   |
  0.317 [88030] |????????????????????????????????????????
  0.634 [1874]  |
  0.952 [1095]  |
  1.269 [2613]  |?
  1.586 [1098]  |
  1.903 [443]   |
  2.220 [213]   |
  2.538 [1968]  |
  2.855 [470]   |
  3.172 [139]   |

Latency distribution:
  10% in 0.0055 secs
  25% in 0.0160 secs
  50% in 0.0585 secs
  75% in 0.1181 secs
  90% in 0.3236 secs
  95% in 1.1637 secs
  99% in 2.4656 secs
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