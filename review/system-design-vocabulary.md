# System Design Vocabulary

Review target: Security Detection Engineer screening. For each concept, explain the problem it solves, when to use it, and its trade-offs. Coverage is not yet assessed.

## Scalability
- [ ] **Horizontal scaling:** Add instances to increase capacity.
- [ ] **Vertical scaling:** Increase resources on an existing instance.
- [ ] **Load balancing:** Distribute incoming work across instances.
- [ ] **Partitioning:** Divide data or workloads into subsets.
- [ ] **Sharding:** Distribute data partitions across storage nodes.

## Data collection
- [ ] **Push-based collection:** Sources send events continuously or in batches; reduces polling overhead but requires delivery and buffering controls.
- [ ] **Polling (pull-based collection):** Collectors periodically request new events, tracking checkpoints to avoid gaps and duplicates; interval and API limits affect latency.

## Data processing
- [ ] **Streaming:** Process events continuously as they arrive.
- [ ] **Batching:** Process accumulated events together.
- [ ] **Micro-batching:** Process small, frequent batches to balance efficiency and latency.
- [ ] **Message queues:** Buffer work and decouple producers from consumers.

## Reliability
- [ ] **Replication:** Maintain copies of data across nodes.
- [ ] **Redundancy:** Provide spare or duplicate components to reduce single points of failure.
- [ ] **Failover:** Switch to a healthy component when another fails.
- [ ] **Retries:** Reattempt failed operations, ideally with bounded backoff.
- [ ] **Idempotency:** Repeating an operation has the same intended effect as performing it once.

## Performance
- [ ] **Throughput:** Work completed per unit of time, e.g. events per second.
- [ ] **Latency:** Time taken for an operation or end-to-end pipeline.
- [ ] **Caching:** Reuse previously retrieved or computed data, with freshness trade-offs.
- [ ] **Backpressure:** Regulate upstream work when downstream capacity is insufficient.

## Data storage
- [ ] **Indexing:** Create structures that accelerate queries at a storage and write cost.
- [ ] **Retention:** Define how long data is kept.
- [ ] **Consistency:** Define what readers can observe after writes, including across replicas.
- [ ] **Durability:** Preserve acknowledged data despite failures within the system's guarantees.

## OpenSearch architecture
- [ ] **Cluster:** A group of OpenSearch nodes working together as one logical system.
- [ ] **Node:** An individual OpenSearch instance within a cluster.
- [ ] **Shard:** A portion of an index that can be distributed across nodes.

Example: Add data nodes to the same OpenSearch cluster to increase capacity. OpenSearch can distribute shards and indexing/search workloads across those nodes. The ingestion pipeline still communicates with one logical cluster.

## Related concept discussed
- [ ] **Latency budgeting:** Allocate the end-to-end latency target across pipeline stages, including queueing, processing and delivery, with headroom for peak load.

## Practice scenario
Design an authentication detection pipeline for 10,000 machines and a centralized identity provider, averaging 5,000 events/s and peaking at 20,000 events/s. Target alerts within 30 seconds after detection criteria are satisfied; SOC capacity is 100 alerts/day. Compare streaming and micro-batching at endpoints and collectors, and validate latency under peak load. Explain how each relevant concept applies without assuming a particular vendor.
