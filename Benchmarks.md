# gRPC Benchmarks

Checkout the opencensus-benchmarks branch of https://github.com/rakyll/grpc-go.

```
$ go run benchmark/benchmain/main.go -benchtime=10s -workloads=all \
  -compression=on -maxConcurrentCalls=1 -trace=off \
  -reqSizeBytes=1,1048576 -respSizeBytes=1,1048576 -networkMode=Local \
  -opencensus=true -resultFile=result
```