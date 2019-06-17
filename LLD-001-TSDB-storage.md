# Introducing
To store the metrics, it was decided to use the time series database. After analyzing the available tsdb, it was decided to use [prometheus tsdb](https://prometheus.io/docs/prometheus/latest/storage/)

# Storage highlights
## Write
We have a mesurement when save data to store, for example:
```protobuf
message Measurement {
    google.protobuf.Timestamp observed_at = 1;
    repeated Location locations = 2;
}
```
for save data we have timestamp and locations, each location have memory usage info and callstack:
```protobuf
message Location {
    MemoryUsage memory_usage = 1;
    Callstack callstack = 2;
}
```
It should be noted that the _MemoryUsage_ structure contains a set of dimensions (_alloc_objects_, _alloc_bytes_, _free_objects_, _free_bytes_).

We iterates over locations and write each memory usage data separately.

In order to distinguish who owns the measurements, we use a set of prometheus labels when write data:
1. SessionLabel - stores session id;
2. MetadataLabel - stores serialized Callstack structure;
3. MetricTypeLabel - stores info about memory usage type.

So we we can accurately get any data, if necessary.

## Read
While reading the data, we need to return the location set for the given time.

To solve this problem, an iterator is created for each dimension in the session.