# gRPC Benchmarks

Checkout the opencensus-benchmarks branch of https://github.com/rakyll/grpc-go.

## OpenCensus enabled

```
$ go run benchmark/benchmain/main.go -benchtime=10s -workloads=all \
  -compression=on -maxConcurrentCalls=1 -trace=off \
  -reqSizeBytes=1,1048576 -respSizeBytes=1,1048576 -networkMode=Local \
  -opencensus=true -resultFile=enabled


Unary-traceMode_false-latency_0s-kbps_0-MTU_0-maxConcurrentCalls_1-reqSize_1B-respSize_1B-Compressor_true:
50_Latency: 210.2550 µs 	90_Latency: 317.8960 µs 	99_Latency: 523.8590 µs 	Avg latency: 236.1550 µs 	Count: 42304 	17931 Bytes/op	307 Allocs/op
Histogram (unit: µs)
Count: 42304  Min: 147.2  Max: 2476.7  Avg: 236.16
------------------------------------------------------------
[    147.247000,     147.248000)      1    0.0%    0.0%
[    147.248000,     147.252099)      0    0.0%    0.0%
[    147.252099,     147.272998)      0    0.0%    0.0%
[    147.272998,     147.379561)      0    0.0%    0.0%
[    147.379561,     147.922911)      0    0.0%    0.0%
[    147.922911,     150.693370)      3    0.0%    0.0%
[    150.693370,     164.819527)    159    0.4%    0.4%
[    164.819527,     236.846709)  27385   64.7%   65.1%  ######
[    236.846709,     604.102619)  14538   34.4%   99.5%  ###
[    604.102619,    2476.686000)    217    0.5%  100.0%
[   2476.686000,            inf)      1    0.0%  100.0%

Stream-traceMode_false-latency_0s-kbps_0-MTU_0-maxConcurrentCalls_1-reqSize_1B-respSize_1B-Compressor_true:
50_Latency: 322.2630 µs 	90_Latency: 655.4830 µs 	99_Latency: 878.2890 µs 	Avg latency: 386.9530 µs 	Count: 25823 	1006025 Bytes/op	146 Allocs/op
Histogram (unit: µs)
Count: 25823  Min: 153.6  Max: 2498.0  Avg: 386.95
------------------------------------------------------------
[    153.645000,     153.646000)      1    0.0%    0.0%
[    153.646000,     153.650102)      0    0.0%    0.0%
[    153.650102,     153.671035)      0    0.0%    0.0%
[    153.671035,     153.777844)      0    0.0%    0.0%
[    153.777844,     154.322830)      1    0.0%    0.0%
[    154.322830,     157.103602)      9    0.0%    0.0%
[    157.103602,     171.292402)    403    1.6%    1.6%
[    171.292402,     243.690268)   7697   29.8%   31.4%  ###
[    243.690268,     613.097930)  13717   53.1%   84.5%  #####
[    613.097930,    2497.988000)   3994   15.5%  100.0%  ##
[   2497.988000,            inf)      1    0.0%  100.0%

Unary-traceMode_false-latency_0s-kbps_0-MTU_0-maxConcurrentCalls_1-reqSize_1B-respSize_1048576B-Compressor_true:
50_Latency: 3.0410 ms 	90_Latency: 5.1421 ms 	99_Latency: 105.6839 ms 	Avg latency: 13.3895 ms 	Count: 752 	10556425 Bytes/op	730 Allocs/op
Histogram (unit: ms)
Count: 752  Min:   2.4  Max: 109.0  Avg: 13.39
------------------------------------------------------------
[        2.441510,         2.441511)    1    0.1%    0.1%
[        2.441511,         2.441518)    0    0.0%    0.1%
[        2.441518,         2.441571)    0    0.0%    0.1%
[        2.441571,         2.441984)    0    0.0%    0.1%
[        2.441984,         2.445207)    1    0.1%    0.3%
[        2.445207,         2.470342)    2    0.3%    0.5%
[        2.470342,         2.666336)   36    4.8%    5.3%
[        2.666336,         4.194671)  622   82.7%   88.0%  ########
[        4.194671,        16.112390)   14    1.9%   89.9%
[       16.112390,       109.044900)   75   10.0%   99.9%  #
[      109.044900,              inf)    1    0.1%  100.0%

Stream-traceMode_false-latency_0s-kbps_0-MTU_0-maxConcurrentCalls_1-reqSize_1B-respSize_1048576B-Compressor_true:
50_Latency: 7.7245 ms 	90_Latency: 8.4416 ms 	99_Latency: 10.4162 ms 	Avg latency: 7.8556 ms 	Count: 1273 	9066055 Bytes/op	187 Allocs/op
Histogram (unit: ms)
Count: 1273  Min:   7.0  Max:  14.5  Avg: 7.86
------------------------------------------------------------
[       7.025903,        7.025904)     1    0.1%    0.1%
[       7.025904,        7.025909)     0    0.0%    0.1%
[       7.025909,        7.025937)     0    0.0%    0.1%
[       7.025937,        7.026098)     0    0.0%    0.1%
[       7.026098,        7.027037)     0    0.0%    0.1%
[       7.027037,        7.032486)     1    0.1%    0.2%
[       7.032486,        7.064104)     1    0.1%    0.2%
[       7.064104,        7.247597)    53    4.2%    4.4%
[       7.247597,        8.312474)  1050   82.5%   86.9%  ########
[       8.312474,       14.492330)   166   13.0%   99.9%  #
[      14.492330,             inf)     1    0.1%  100.0%

Unary-traceMode_false-latency_0s-kbps_0-MTU_0-maxConcurrentCalls_1-reqSize_1048576B-respSize_1B-Compressor_true:
50_Latency: 2.9924 ms 	90_Latency: 104.0085 ms 	99_Latency: 106.1890 ms 	Avg latency: 14.1549 ms 	Count: 707 10556758 Bytes/op	755 Allocs/op
Histogram (unit: ms)
Count: 707  Min:   2.3  Max: 109.5  Avg: 14.15
------------------------------------------------------------
[        2.333440,         2.333441)    1    0.1%    0.1%
[        2.333441,         2.333448)    0    0.0%    0.1%
[        2.333448,         2.333501)    0    0.0%    0.1%
[        2.333501,         2.333915)    0    0.0%    0.1%
[        2.333915,         2.337146)    0    0.0%    0.1%
[        2.337146,         2.362352)    0    0.0%    0.1%
[        2.362352,         2.559019)   37    5.2%    5.4%  #
[        2.559019,         4.093448)  581   82.2%   87.6%  ########
[        4.093448,        16.065352)   11    1.6%   89.1%
[       16.065352,       109.472394)   76   10.7%   99.9%  #
[      109.472394,              inf)    1    0.1%  100.0%

Stream-traceMode_false-latency_0s-kbps_0-MTU_0-maxConcurrentCalls_1-reqSize_1048576B-respSize_1B-Compressor_true:
50_Latency: 7.6283 ms 	90_Latency: 8.2047 ms 	99_Latency: 9.4721 ms 	Avg latency: 7.7236 ms 	Count: 1295 	9067411 Bytes/op	188 Allocs/op
Histogram (unit: ms)
Count: 1295  Min:   6.9  Max:  12.8  Avg: 7.72
------------------------------------------------------------
[       6.908322,        6.908323)     1    0.1%    0.1%
[       6.908323,        6.908328)     0    0.0%    0.1%
[       6.908328,        6.908354)     0    0.0%    0.1%
[       6.908354,        6.908502)     0    0.0%    0.1%
[       6.908502,        6.909341)     0    0.0%    0.1%
[       6.909341,        6.914081)     0    0.0%    0.1%
[       6.914081,        6.940862)     2    0.2%    0.2%
[       6.940862,        7.092182)    20    1.5%    1.8%
[       7.092182,        7.947184)  1001   77.3%   79.1%  ########
[       7.947184,       12.778181)   270   20.8%   99.9%  ##
[      12.778181,             inf)     1    0.1%  100.0%

Unary-traceMode_false-latency_0s-kbps_0-MTU_0-maxConcurrentCalls_1-reqSize_1048576B-respSize_1048576B-Compressor_true:
50_Latency: 5.1426 ms 	90_Latency: 5.4233 ms 	99_Latency: 5.8349 ms 	Avg latency: 5.2135 ms 	Count: 1918 	21105772 Bytes/op	1185 Allocs/op
Histogram (unit: ms)
Count: 1918  Min:   4.5  Max: 107.7  Avg: 5.21
------------------------------------------------------------
[        4.455784,         4.455785)     1    0.1%    0.1%
[        4.455785,         4.455792)     0    0.0%    0.1%
[        4.455792,         4.455844)     0    0.0%    0.1%
[        4.455844,         4.456253)     0    0.0%    0.1%
[        4.456253,         4.459429)     0    0.0%    0.1%
[        4.459429,         4.484110)     0    0.0%    0.1%
[        4.484110,         4.675889)    16    0.8%    0.9%
[        4.675889,         6.166068)  1887   98.4%   99.3%  ##########
[        6.166068,        17.745223)    13    0.7%   99.9%
[       17.745223,       107.718839)     0    0.0%   99.9%
[      107.718839,              inf)     1    0.1%  100.0%

Stream-traceMode_false-latency_0s-kbps_0-MTU_0-maxConcurrentCalls_1-reqSize_1048576B-respSize_1048576B-Compressor_true:
50_Latency: 14.6393 ms 	90_Latency: 15.7613 ms 	99_Latency: 18.0964 ms 	Avg latency: 14.8370 ms 	Count: 674 	16897321 Bytes/op	204 Allocs/op
Histogram (unit: ms)
Count: 674  Min:  13.7  Max:  20.5  Avg: 14.84
------------------------------------------------------------
[      13.742415,       13.742416)    1    0.1%    0.1%
[      13.742416,       13.742421)    0    0.0%    0.1%
[      13.742421,       13.742448)    0    0.0%    0.1%
[      13.742448,       13.742604)    0    0.0%    0.1%
[      13.742604,       13.743502)    0    0.0%    0.1%
[      13.743502,       13.748656)    0    0.0%    0.1%
[      13.748656,       13.778250)    1    0.1%    0.3%
[      13.778250,       13.948177)   19    2.8%    3.1%
[      13.948177,       14.923870)  444   65.9%   69.0%  #######
[      14.923870,       20.526155)  208   30.9%   99.9%  ###
[      20.526155,             inf)    1    0.1%  100.0%
```

## OpenCensus disabled

```
$ go run benchmark/benchmain/main.go -benchtime=10s -workloads=all \
  -compression=on -maxConcurrentCalls=1 -trace=off \
  -reqSizeBytes=1,1048576 -respSizeBytes=1,1048576 -networkMode=Local \
  -opencensus=false -resultFile=disabled
```
