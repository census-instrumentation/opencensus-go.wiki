# Supported metric primitives

This section explains the mapping between OpenCensus views and Prometheus metric primitives.

|Prometheus Metric|OpenCensus Primitive|Available in OpenCensus Go
---|---|---
Counter|[CountAggregation](https://godoc.org/go.opencensus.io/stats#CountAggregation)|Yes
Untyped|[SumAggregation](https://godoc.org/go.opencensus.io/stats#SumAggregation)|Yes
Untyped|[MeanAggregation](https://godoc.org/go.opencensus.io/stats#MeanAggregation)|Yes
Histogram|[DistributionAggregation](https://godoc.org/go.opencensus.io/stats#DistributionAggregation)|Yes