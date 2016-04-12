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
  Total:	3.4125 secs
  Slowest:	3.2445 secs
  Fastest:	0.0000 secs
  Average:	0.2122 secs
  Requests/sec:	29300.7232
  Total data:	299964 bytes
  Size/request:	3 bytes

Status code distribution:
  [200]	99988 responses

Response time histogram:
  0.000 [586]	|
  0.324 [89523]	|∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
  0.649 [2285]	|∎
  0.973 [2337]	|∎
  1.298 [1178]	|
  1.622 [920]	|
  1.947 [670]	|
  2.271 [1141]	|
  2.596 [647]	|
  2.920 [455]	|
  3.245 [246]	|

Latency distribution:
  10% in 0.0080 secs
  25% in 0.0551 secs
  50% in 0.1086 secs
  75% in 0.1556 secs
  90% in 0.2690 secs
  95% in 1.0139 secs
  99% in 2.3956 secs
```

### FastHttp

```
Summary:
  Total:	2.8387 secs
  Slowest:	2.1404 secs
  Fastest:	0.0000 secs
  Average:	0.2361 secs
  Requests/sec:	35227.6559
  Total data:	300000 bytes
  Size/request:	3 bytes

Status code distribution:
  [200]	100000 responses

Response time histogram:
  0.000 [1]	|
  0.214 [81113]	|∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
  0.428 [9012]	|∎∎∎∎
  0.642 [1558]	|
  0.856 [3241]	|∎
  1.070 [1017]	|
  1.284 [2411]	|∎
  1.498 [188]	|
  1.712 [16]	|
  1.926 [765]	|
  2.140 [678]	|

Latency distribution:
  10% in 0.0841 secs
  25% in 0.1406 secs
  50% in 0.1496 secs
  75% in 0.1906 secs
  90% in 0.3007 secs
  95% in 0.8667 secs
  99% in 1.8932 secs
```


### Echo - Standard

```
Summary:
  Total:	3.0277 secs
  Slowest:	2.9930 secs
  Fastest:	0.0000 secs
  Average:	0.2324 secs
  Requests/sec:	32881.5493
  Total data:	298665 bytes
  Size/request:	3 bytes

Status code distribution:
  [200]	99555 responses

Response time histogram:
  0.000 [200]	|
  0.299 [85572]	|∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
  0.599 [5203]	|∎∎
  0.898 [3226]	|∎
  1.197 [2367]	|∎
  1.497 [722]	|
  1.796 [1199]	|
  2.095 [216]	|
  2.394 [456]	|
  2.694 [327]	|
  2.993 [67]	|

Latency distribution:
  10% in 0.0160 secs
  25% in 0.0806 secs
  50% in 0.1496 secs
  75% in 0.2031 secs
  90% in 0.3979 secs
  95% in 0.9987 secs
  99% in 1.8658 secs
```

### Echo - FastHttp

```
Summary:
  Total:	2.7980 secs
  Slowest:	1.9671 secs
  Fastest:	0.0000 secs
  Average:	0.2178 secs
  Requests/sec:	35739.7758
  Total data:	300000 bytes
  Size/request:	3 bytes

Status code distribution:
  [200]	100000 responses

Response time histogram:
  0.000 [26]	|
  0.197 [77498]	|∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
  0.393 [13618]	|∎∎∎∎∎∎∎
  0.590 [1388]	|
  0.787 [1378]	|
  0.984 [1118]	|
  1.180 [914]	|
  1.377 [671]	|
  1.574 [792]	|
  1.770 [2454]	|∎
  1.967 [143]	|

Latency distribution:
  10% in 0.0716 secs
  25% in 0.0846 secs
  50% in 0.1261 secs
  75% in 0.1896 secs
  90% in 0.3244 secs
  95% in 0.9492 secs
  99% in 1.6667 secs

```

### Gin

```
Summary:
  Total:	3.3236 secs
  Slowest:	3.2105 secs
  Fastest:	0.0000 secs
  Average:	0.2349 secs
  Requests/sec:	29614.3634
  Total data:	1968540 bytes
  Size/request:	20 bytes

Status code distribution:
  [200]	98427 responses

Response time histogram:
  0.000 [722]	|
  0.321 [84713]	|∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
  0.642 [4201]	|∎
  0.963 [4384]	|∎∎
  1.284 [1705]	|
  1.605 [1283]	|
  1.926 [254]	|
  2.247 [902]	|
  2.568 [246]	|
  2.889 [5]	|
  3.211 [12]	|

Latency distribution:
  10% in 0.0300 secs
  25% in 0.0778 secs
  50% in 0.1351 secs
  75% in 0.2387 secs
  90% in 0.4959 secs
  95% in 0.8404 secs
  99% in 1.9858 secs
```

### Iris

```
Summary:
  Total:	3.5686 secs
  Slowest:	3.0863 secs
  Fastest:	0.0000 secs
  Average:	0.2377 secs
  Requests/sec:	27717.1748
  Total data:	296733 bytes
  Size/request:	3 bytes

Status code distribution:
  [200]	98911 responses

Response time histogram:
  0.000 [430]	|
  0.309 [87129]	|∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
  0.617 [2382]	|∎
  0.926 [3695]	|∎
  1.235 [1856]	|
  1.543 [994]	|
  1.852 [1406]	|
  2.160 [395]	|
  2.469 [417]	|
  2.778 [83]	|
  3.086 [124]	|

Latency distribution:
  10% in 0.0035 secs
  25% in 0.0675 secs
  50% in 0.1581 secs
  75% in 0.2287 secs
  90% in 0.4122 secs
  95% in 0.9333 secs
  99% in 1.8597 secs
```

### Lars

```
Summary:
  Total:	3.4980 secs
  Slowest:	3.2309 secs
  Fastest:	0.0000 secs
  Average:	0.2019 secs
  Requests/sec:	28101.6938
  Total data:	294897 bytes
  Size/request:	3 bytes

Status code distribution:
  [200]	98299 responses

Response time histogram:
  0.000 [707]	|
  0.323 [87528]	|∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
  0.646 [1960]	|
  0.969 [2997]	|∎
  1.292 [1555]	|
  1.615 [1341]	|
  1.939 [1281]	|
  2.262 [294]	|
  2.585 [251]	|
  2.908 [362]	|
  3.231 [23]	|

Latency distribution:
  10% in 0.0110 secs
  25% in 0.0450 secs
  50% in 0.1056 secs
  75% in 0.1451 secs
  90% in 0.4229 secs
  95% in 1.0041 secs
  99% in 1.9152 secs
``` 

### Vanilla Http/2

```
Summary:
  Total:	8.7864 secs
  Slowest:	4.7216 secs
  Fastest:	0.0000 secs
  Average:	0.3033 secs
  Requests/sec:	10312.9473
  Total data:	271842 bytes
  Size/request:	3 bytes

Status code distribution:
  [200]	90614 responses

Response time histogram:
  0.000 [466]	|
  0.472 [79202]	|∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
  0.944 [1694]	|
  1.416 [2339]	|∎
  1.889 [2322]	|∎
  2.361 [2618]	|∎
  2.833 [1007]	|
  3.305 [539]	|
  3.777 [180]	|
  4.249 [183]	|
  4.722 [64]	|

Latency distribution:
  10% in 0.0015 secs
  25% in 0.0435 secs
  50% in 0.1026 secs
  75% in 0.1841 secs
  90% in 0.9972 secs
  95% in 1.8975 secs
  99% in 2.9023 secs
```