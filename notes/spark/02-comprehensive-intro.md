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
