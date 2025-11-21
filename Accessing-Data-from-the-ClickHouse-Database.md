# ClickHouse Database

Users could access to the benchmark data from ClickHouse through PyTorch HUD API.

## Database Schema

We use the `oss_benchmark_v3` ClickHouse Database schema to store the benchmark results:

https://github.com/pytorch/test-infra/blob/main/clickhouse_db_schema/oss_ci_benchmark_v3_materialized_views/schema.sql

To query the database, we support the following queries:

https://github.com/pytorch/test-infra/tree/main/torchci/clickhouse_queries/tritonbench_benchmark_branches

https://github.com/pytorch/test-infra/tree/main/torchci/clickhouse_queries/tritonbench_benchmark

## An example of ClickHouse REST request

Here is the decoded form:

```
https://hud.pytorch.org/api/clickhouse/tritonbench_benchmark?parameters={"commits":[],"getJobId":false,"granularity":"hour","benchmark_name":"nightly","deviceName":"NVIDIA H100","startTime":"2025-11-14T20:40:20.345","stopTime":"2025-11-21T20:40:20.345","workflowId":0,"repo":"triton-lang/triton","suite":"tritonbench-oss","metric_name":"tflops-avg","branch":"main"}
```

Here is the encoded form:

```
https://hud.pytorch.org/api/clickhouse/tritonbench_benchmark?parameters=%7B%22commits%22%3A%5B%5D%2C%22getJobId%22%3Afalse%2C%22granularity%22%3A%22hour%22%2C%22benchmark_name%22%3A%22nightly%22%2C%22deviceName%22%3A%22NVIDIA%20H100%22%2C%22startTime%22%3A%222025-11-14T20%3A40%3A20.345%22%2C%22stopTime%22%3A%222025-11-21T20%3A40%3A20.345%22%2C%22workflowId%22%3A0%2C%22repo%22%3A%22triton-lang%2Ftriton%22%2C%22suite%22%3A%22tritonbench-oss%22%2C%22metric_name%22%3A%22tflops-avg%22%2C%22branch%22%3A%22main%22%7D
```