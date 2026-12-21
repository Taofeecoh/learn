# What problem does Spark solve?

![alt text](../../asset/spark2.png)

## single vs multi threaded

![alt text](../../asset/spark1.png)

## cores : pandas vs polars : instruction

## nodes

## horizontal vs vertical scaling

## mapreduce: the problem with mapreduce
- does things on disk (disk i/o) whereas spark is `in-memory` processing engine

## Interaction with spark (divisions of working with Spark)
    - API
    - Spark house => Spark Architecture
    - Scripts/Jobs in data lake which is prompted to submit to spark architecture

## Spark Architecture
- Cluster Manager
- Driver
- Worker Node
- Executor
- Task

### Application submit workflow
![app submit workflow](../../asset/spark4.png)

- YARN
    - has node manager for allocating resources
    - many other components

- Driver: 
    - usually one per application submitted to the cluster
    - distributes/create the task
    - co-ordinate the executors
- Executors
- Catalyst Optimizer

    ![alt text](../../asset/spark3.png)

- Dag scheduler: Dtermines the stages and task per executor (?verify)
- Task scheduler: 
- DagBackend

## Scoping
![alt text](../../asset/spark5.png)

## Spark Applications
This is the collection of jobs that run within a run.

in descending order
app => job => stage => task

## Cluster Memory Planning

![alt text](../../asset/spark6.png)


- YARN launches the driver first
- However, the driver needs a specified amount of memory that must be met. For instance 2GB
    - The driver memory being enough is dependent on the query. E.g `.collect()`, or `broadcast-join`.
- Which brings us to the fact that the remaining memory on that node some times is not enough for the executor(s)
- Hence, a better practice to allocate the same memory to all nodes while also leaving room for allowance memory for other processes.
 

    - Spark jobs is determined by the number of actions
    - Spark stage is determined by the number of wide transformations.
    - Spark executor and driver run in separate *`jvm container`* of their own.
        - However, the `jvm` needs its indiviual memory allocation (`memory overhead`), a default allocation is `384mb`.
        - `jvm` memory allocation is 10% of the executor memory assigned.
        - The `memory overhead value` changes based on which is more between the `10%` and the default `384mb`.

## Capacity Planning => About the executors
- `Reserved Memory`: When an executor is allocated memory, spark takes `300mb` called `reserved memory` by default. No customizable.
- `User Memory`: Takes a default `40%` of the remaining memory after `reserved memory` but configurable.
- `Unified Memory`: From what's left after `user memory`, this is shared into two: `execution` and `storage` memory; `50%` each: 

![alt text](../../asset/spark7.png)

## EMR Planning
- Memory or Compute Optimized Nodes

- Master/Primary Node configuration


## Spark deployment mode
- ### Client mode
    - The driver is launched on the node that has the spark application.
    - Risky for prodcution set up.

- ### Cluster mode
    - 

### comments

`when submitting: spark-submit 2 executors, 3 cores, 4gb each, `
