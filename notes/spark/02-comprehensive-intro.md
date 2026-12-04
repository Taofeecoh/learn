#  Why Spark?
Imagine you have a dataset containing 2 billion transaction records. You need to:

- Read the records.
- Remove invalid transactions.
- Group transactions by customer.
- Calculate the total transaction value per customer.
- Write the results into a data warehouse.

You could write a Python script to do this. But there's a problem.
Your Python script runs within the resources available to the machine executing it. If the dataset is larger than the available memory, or processing takes too long, you begin encountering resource and performance limitations.
You could upgrade the machine, but even that has limits.


This is the problem distributed computing addresses.
Instead of making one machine do all the work, what if we could divide the workload across multiple machines and have them process different portions of the dataset simultaneously?
That's the fundamental idea behind distributed data processing.


Apache Spark is an open-source, distributed data processing engine that allows us to process large datasets across multiple machines.


Rather than relying on one machine to process the entire dataset, Spark can:
- Divide the dataset into smaller partitions.
- Distribute those partitions across available computing resources.
- Execute processing tasks in parallel.
- Coordinate the results and produce the final output.


Spark also supports in-memory computation, meaning it can keep intermediate data in memory when beneficial rather than repeatedly writing and reading it from disk.
This is particularly useful for iterative workloads, where the same data is processed multiple times.
An important distinction: Spark does not make a single machine infinitely powerful. It makes it possible to combine the computing resources of multiple machines into one coordinated processing environment.

## How one machine processes work
A computer has a CPU (Central Processing Unit), which executes program instructions.
Within the CPU, we have physical processing cores. Each core can execute instructions independently.

- Single-threaded machines and Multi-threaded machine
    -
    - `Single-threaded processing`

        A thread is an execution path within a program. In a single-threaded program, one thread executes the program's instructions.
        Imagine processing 1 million records: 
        for record in records:
            process(record)
        The records are processed sequentially by this thread. The next iteration follows the previous one. This doesn't mean the CPU is necessarily using only one core for everything else on the machine. It means this particular workload has one execution thread.

    - `Multithreaded processing`

        Now imagine splitting the records into four groups and assigning each group to a different thread.

```
Thread 1 → Records 1–250,000
Thread 2 → Records 250,001–500,000
Thread 3 → Records 500,001–750,000
Thread 4 → Records 750,001–1,000,000
```


If the machine has sufficient CPU cores and the work is suitable for parallel execution, these threads can execute simultaneously.
This is where we distinguish two related concepts:

`Concurrency:` Multiple tasks make progress over overlapping periods.

`Parallelism:` Multiple tasks execute at the same time.
Multithreading can provide concurrency, while multiple CPU cores can enable actual parallel execution.

### Where does Python fit into this?
In standard CPython, the Global Interpreter Lock (GIL) generally allows only one thread at a time to execute Python code within the same interpreter, even when multiple threads exist 
However, threads can still be useful for I/O-bound workloads, such as waiting for API responses or database queries.
CPU-intensive Python workloads often benefit more from multiprocessing or other approaches that enable parallel execution. This distinction becomes important when comparing ordinary Python processing with distributed engines such as Spark.

### Cores, Nodes and Clusters

A machine can have multiple CPU cores, and those cores can support multiple hardware threads. A cluster can contain multiple nodes, each with its own CPU, memory and storage resources.

```
For example:
Imagine a cluster with four nodes, each having:
16 CPU cores.
64 GB RAM.
The cluster has 64 physical CPU cores and 256 GB of RAM in total.
```
This is the computing environment distributed processing engines like Spark can take advantage of. However, remember that the operating system, other applications and cluster-management services also consume resources.

### Horizontal and Vertical Scaling
Scaling refers to increasing the computing capacity available to an application.
There are two primary approaches.
`Vertical scaling (Scale Up):` Increase the resources of an existing machine.
```
Examples:
8 to 32 CPU cores.
32 GB to 128 GB RAM.
```
`Horizontal scaling (Scale Out):` Add more machines to the cluster.

```
Examples:
2 nodes to 4 nodes.
4 nodes to 10 nodes.
```

Spark supports both approaches.
- Vertical scaling gives an individual node more CPU and memory resources.
- Horizontal scaling provides additional nodes and distributes workloads across them.
- Horizontal scaling is particularly important when processing datasets that exceed the practical capacity of a single machine.


However, adding machines does not automatically make a workload proportionally faster. Network communication, data shuffling, storage throughput and task distribution can introduce bottlenecks.
This is why understanding distributed processing matters more than simply adding more machines. 

## Understanding MapReduce
Before Spark, let's understand another important concept in distributed data processing: MapReduce.
MapReduce is a programming model for processing large datasets across multiple machines. It breaks a processing operation into two fundamental stages:

- Map
- Reduce


Suppose we have a customer transaction table with data as illustrated below with the objective to calculate the total transaction value per customer:

| Customer | Transaction |
|:---:|---:|
| A | 100 |
| B | 200 |
| A | 150 |
| C | 300 |
| B | 100 |
| A | 250 |


### Stage 1: Map
The Map operation processes input records and produces key-value pairs.
```
(A, 100)
(B, 200)
(A, 150)
(C, 300)
(B, 100)
(A, 250)
```

### Stage 2: Shuffle and Sort
The intermediate records are grouped by key.

```
A → [100, 150, 250]
B → [200, 100]
C → [300]
```

This involves redistributing data across the cluster where necessary.

### Stage 3: Reduce
The Reduce operation aggregates the values belonging to each key.

```
A → 500
B → 300
C → 300
```

## So, where does Spark come in?
Spark supports similar map, grouping and aggregation operations, but its execution engine is more flexible than the traditional Hadoop MapReduce execution model. One important difference is how intermediate data is handled.
Traditional Hadoop MapReduce commonly writes intermediate results to disk between map and reduce stages. 

Spark can keep intermediate data in memory, where appropriate, reducing repeated disk I/O. It also uses a Directed Acyclic Graph (DAG) execution model, allowing it to optimize and coordinate multiple processing operations. This is particularly beneficial for iterative computations and complex data pipelines.


## Apache Spark internals: How does it actually work? 
Spark Components:

- Driver
- Cluster Manager
- Worker Node
- Executor
- Task
- Partition

- Driver (The control plane)
    -

The Driver is the central coordinating process of a Spark application.
It is responsible for:
- Creating the Spark application context.
- Building and coordinating the execution plan.
- Communicating with the cluster manager.
- Scheduling jobs and tasks.
- Tracking execution progress.

Think of the Driver as the coordinator of the application. It does not process large datasets directly; instead, it compiles, optimizes, schedules, and monitors work.

### Internal Subsystems Inside the Driver
- Catalyst Optimizer & Tungsten: When you write DataFrame or Spark SQL transformations, Spark records them lazily into an Unresolved Logical Plan. Once you trigger an action (such as .write(), .count(), or .collect()), Catalyst validates schemas against the catalog, applies rule-based optimizations and generates physical execution plans.

- DAGScheduler: Converts the physical plan into a Directed Acyclic Graph (DAG) of Stages. Whenever data must move across the network (a shuffle, triggered by wide transformations like groupBy, join, or repartition), DAGScheduler cuts a stage boundary.

- TaskScheduler: Takes a set of runnable tasks for a single stage from DAGScheduler, negotiates slots with active executors, tracks task retries upon failure, and accounts for data locality (preferring to schedule tasks on nodes that already hold the target data).

- BlockManagerMaster & MapOutputTracker: Tracks where cached RDD/DataFrame blocks live in memory/disk across executors and maintains a directory of shuffle map output locations so downstream reduce tasks know which nodes to fetch shuffle blocks from.

### Deployment Modes: Client vs. Cluster
- `Client Mode:` The Driver runs on the machine where you invoked spark-submit (e.g., your laptop, an Airflow worker container, or an edge node). If that host disconnects or runs out of memory, the entire Spark job dies.

- `Cluster Mode:` The Cluster Manager launches the Driver inside a container or pod on one of the cluster's Worker Nodes. This keeps the Driver physically close to the executors on the internal cluster network and decouples job survival from your submitting client.


### Key Production Failure Modes
- `Driver OutOfMemory (OOM):` Triggered by .collect(), .toPandas(), broadcasting an oversized table (spark.sql.autoBroadcastJoinThreshold), or accumulating massive Python objects in driver memory.

- `PySpark Serialization Overhead:` In PySpark, the Driver runs a JVM alongside a local Python process connected via Py4J. Shipping large closures or broadcast variables requires pickling and deserializing across the JVM boundary.


- The Cluster Manager (The Resource Broker)
    -
    The Cluster Manager is an external resource scheduler agnostic to Spark's internal query logic. It knows nothing about DataFrames, stages, or partitions; its sole responsibility is allocating physical CPU and memory containers to applications and monitoring container health.
### Supported Backends
- `Kubernetes:` The modern cloud-native standard. The Driver communicates directly with the Kubernetes API server to request Executor Pods, mounting secrets, ConfigMaps, and ephemeral storage volumes per pod.

- `YARN (Yet Another Resource Negotiator):` Common in legacy Hadoop ecosystems. The Driver registers an ApplicationMaster with the YARN ResourceManager, which negotiates containers from NodeManagers.

- `Spark Standalone:` Spark's built-in lightweight master/worker daemon setup; fast to deploy for dedicated clusters, with simpler queuing and multi-tenancy controls than Kubernetes or YARN.

- The Worker Node (The Compute Host)
    -
    A Worker Node is an underlying physical server, virtual machine (e.g., AWS EC2 instance), or Kubernetes node providing raw hardware resources: CPU cores, system RAM, network interface bandwidth, and local NVMe/SSD scratch disks.

- `Hardware Isolation:` A single Worker Node can host multiple Executors that either belong to the same Spark application or shared across completely different applications running on the cluster.

- `Local Scratch Disk Importance:` Even though Spark is famous for in-memory processing, Worker Node local disks are critical. During wide shuffles, executors write sorted shuffle map files and index files to spark.local.dir on the Worker Node's local disk, and spill intermediate sort/aggregation buffers to disk when execution memory fills up.

- `Common Bottlenecks:` Running out of local disk space (No space left on device) during massive shuffles, or EBS network throttling when cloud instances lack local NVMe scratch storage.

- The Executor (The Distributed Worker Process)
    - 
    An Executor is a dedicated JVM process launched on a Worker Node for the lifetime of a single Spark application. Executors are never shared across different Spark applications, ensuring process-level isolation.

### Inside an Executor's Architecture

- `Thread Pool (CPU Cores):` When you configure spark.executor.cores=5, Spark grants that Executor 5 execution slots. It runs up to 5 Tasks concurrently as threads inside the same JVM process.

- `Unified Memory Management:` Inside the JVM heap (spark.executor.memory), Spark divides usable memory dynamically between two pools:

    - `Execution Memory:` Used for active computation like hash joins, aggregations, sorting, and shuffle buffers.

    -` Storage Memory:` Used for cached DataFrames/RDDs (df.cache() / df.persist()) and broadcast variables.

Because Spark uses a Unified Memory Manager, Execution can borrow idle space from Storage (and vice versa), though Execution can evict cached Storage blocks to disk if a shuffle needs room.

-` Off-Heap & Overhead Memory:` Outside the JVM heap sits spark.executor.memoryOverhead (and optional explicit off-heap memory), used for native memory allocations, Netty shuffle network buffers, JVM thread stacks, and Python worker processes in PySpark.

- `BlockManager:` Manages local cache blocks and serves shuffle files over Netty to other executors when requested during reduce stages.

### Sizing Trade-Offs ("Fat" vs. "Tiny" Executors)

- `Tiny Executors (e.g., 1 core, 4 GB RAM):` Lose the ability to share broadcast variables across multiple concurrent tasks on the same JVM and create excessive JVM overhead per node.

- `Fat Executors (e.g., 32 cores, 128 GB RAM):` Suffer from long JVM Garbage Collection (GC) stop-the-world pauses and HDFS/S3 I/O thread contention.

- `Sweet Spot:` Typically 4 to 5 cores per executor, dividing remaining node RAM evenly after reserving ~1 core and 1–2 GB RAM for the OS and cluster daemons.

- The Partition (The Unit of Data Parallelism)
    - 
    A Partition is an immutable, logical subset of rows in a distributed dataset (RDD, DataFrame, or Dataset) stored on one node at a given moment. Partitions are the fundamental mechanism enabling data parallelism.

### How Partition Counts Are Determined
At Read Time: Controlled by input file splits and spark.sql.files.maxPartitionBytes (default 128 MB). Reading a 1.28 GB Parquet dataset typically produces ~10 initial partitions.
After a Shuffle: Controlled by spark.sql.shuffle.partitions (default 200) unless Adaptive Query Execution (AQE) dynamically coalesces small post-shuffle partitions or splits skewed ones at runtime.
Explicitly: Changed via .repartition(n) (triggers a full network shuffle to evenly redistribute rows) or .coalesce(n) (merges existing partitions on the same nodes without a full shuffle, used only to reduce partition count).
Why Partition Sizing Matters
Too Few Partitions: Idle executor cores sit unused because Spark cannot split a single partition across two tasks, and each partition carries a large memory footprint—increasing disk spill and OOM risk.
Too Many Partitions: Thousands of tiny partitions (the "small files problem") spend more time on Driver task scheduling and file metadata reads than actual computation.
Data Skew

The Task (The Unit of Execution)
A Task is the smallest atomic unit of execution in Spark: a single serialized bundle of stage instructions shipped by the Driver to one Executor thread to process one specific Partition.
TasksperStage=NumberofPartitionsinthatStage

How Tasks Execute Within Stages
Pipelining (Narrow Transformations): Operations where each input partition contributes to at most one output partition, such as filter(), select(), withColumn(), and map(), do not require data movement across nodes. Spark fuses all consecutive narrow transformations into a single Stage, executing them in a single pass over the data in memory without writing intermediate results to disk.
Task Types:
ShuffleMapTask: Runs in any stage preceding a shuffle; processes its partition and writes partitioned, sorted shuffle blocks to local disk.
ResultTask: Runs in the final stage of a job; computes the final output and either writes directly to external storage (S3, Delta/Iceberg, Snowflake) or sends summary results back to the Driver.
Fault Tolerance via Lineage: Because every partition tracks the exact deterministic transformations (lineage) that produced it, if an Executor crashes mid-stage, the Driver simply reschedules the lost Tasks on another Executor to recompute only the missing partitions.
