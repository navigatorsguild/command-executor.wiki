Whenever we attempt to solve a problem by parallel computation, we split it into the sequential and concurrent parts. Then we distribute the concurrent part for computation, in our case using threads. 

Our expectation is that [the performance of the concurrent part will improve](https://en.wikipedia.org/wiki/Amdahl%27s_law) as we add processors, that is, we expect our system to scale when we increase computational power. 

Another expectation is that the distribution method itself will not create excessive overhead. The goal of this benchmark suite is to verify that the use of the command executor thread pool is scalable and to find workload size where the distribution overhead cancels the benefits of the parallel computation.

# Design
The benchmark is designed around and implemented with [benchmark-rs](https://crates.io/crates/benchmark-rs), which creates a series of measurements for increasing workloads. The workload unit is all tests is a generation of a vector of `N` random strings and sorting it. 
Each benchmark runs the same computation for the same range of workloads with number of threads doubled in each consecutive benchmark. The baseline benchmark performs inline computation in the calling thread without any synchronization overhead.

To find the break even point, that is the point where there is no improvement of performance when using the command executor, the suite is to be run for workload where `N` is of different order of magnitude. 

# Analysis
The benchmark was run on a MacBook Pro, without reaching memory or CPU limits. See system details below.

## Software

    System Software Overview:

      System Version: macOS 12.2.1 (21D62)
      Kernel Version: Darwin 21.3.0
      Boot Volume: Macintosh HD
      Boot Mode: Normal
      Computer Name: *****
      User Name: *****
      Secure Virtual Memory: Enabled
      System Integrity Protection: Enabled
      Time since boot: 55 days 21:54

## Hardware

    Hardware Overview:

      Model Name: MacBook Pro
      Model Identifier: MacBookPro18,2
      Chip: Apple M1 Max
      Total Number of Cores: 10 (8 performance and 2 efficiency)
      Memory: 32 GB      
      

## Scalability
### Work unit 10000

We start our tests with a work unit of 10000, that is, we generate 10000 random strings, 100 bytes each and sort them in each command. Each test consists of creating a thread pool and dispatching 200 commands to it. The approximate duration for computation of each command is 0.008 sec. We then increase the work unit size in steps of 10000 leading to duration of 0.2 seconds per command. 

We can see from the charts below that our computation scales to number of threads, although the degradation in the upper end needs more investigation.

#### Time to complete 200 commands as function of work unit size

![Blocking Queue - 200 commands - work unit 10000](https://user-images.githubusercontent.com/122003456/235414598-727d804a-b8ad-4520-871b-5fd8be33bf44.png)

#### Scale factor for 1, 2 and 4 threads respectively as function of work unit size

![Scalability - Blocking Queue - 200 cmd - work unit 10000](https://user-images.githubusercontent.com/122003456/235425990-2dd942e7-5e7d-4a89-a6e6-779f5dc9f4aa.png)

#### Scale factor for 1, 2 and 4 threads respectively as function of work unit execution duration

![Scale - duration - Blocking Queue - 200 cmd - work unit 10000](https://user-images.githubusercontent.com/122003456/235432381-46b9b7d7-0b8c-4e0c-8ba5-7b1532f700e6.png)

### Work unit 1000
Test with work unit of 1000. Time range is from 0.8 to 17 milliseconds per unit of workload execution 

#### Time to complete 200 commands as function of work unit size

![Blocking Queue - 200 commands - work unit 1000](https://user-images.githubusercontent.com/122003456/235414597-bee22451-79f2-467c-b54e-1bea8d52ae52.png)

#### Scale factor for 1, 2 and 4 threads respectively as function of work unit size

![Scalability - Blocking Queue - 200 cmd - work unit 1000](https://user-images.githubusercontent.com/122003456/235425987-d98d1d7a-0413-4b0c-91ad-2ae1637c800a.png)

#### Scale factor for 1, 2 and 4 threads respectively as function of work unit execution duration

![Scale - duration - Blocking Queue - 200 cmd - work unit 1000](https://user-images.githubusercontent.com/122003456/235432379-0de04a00-2bed-4b6e-9a8f-d966e5f4dcfc.png)

### Work unit 100
Test with work unit of 100. Time range is from 0.07 to 1.6 milliseconds per unit of workload execution

#### Time to complete 200 commands as function of work unit size

![Blocking Queue - 200 commands - work unit 100](https://user-images.githubusercontent.com/122003456/235414595-4c821b89-6dbe-415b-8856-34053229cd75.png)

#### Scale factor for 1, 2 and 4 threads respectively as function of work unit size

![Scalability - Blocking Queue - 200 cmd - work unit 100](https://user-images.githubusercontent.com/122003456/235425984-509b2198-a1f7-4fa6-84b9-709def5f33c5.png)

#### Scale factor for 1, 2 and 4 threads respectively as function of work unit execution duration

![Scale - duration - Blocking Queue - 200 cmd - work unit 100](https://user-images.githubusercontent.com/122003456/235432377-fd008708-7af8-4863-b3ac-03c41ff3fae7.png)

### Work unit 10
Test with work unit of 10. Time range is from 19 to 159 microseconds per unit of workload execution


#### Time to complete 200 commands as function of work unit size

![Blocking Queue - 200 commands - work unit 10](https://user-images.githubusercontent.com/122003456/235414590-2bde55f9-b950-4447-9fba-efa926712857.png)

#### Scale factor for 1, 2 and 4 threads respectively as function of work unit size

![Scalability - Blocking Queue - 200 cmd - work unit 10](https://user-images.githubusercontent.com/122003456/235425983-cfd3183d-5805-4974-8bba-f69a0df63537.png)

#### Scale factor for 1, 2 and 4 threads respectively as function of work unit execution duration

![Scale - duration - Blocking Queue - 200 cmd - work unit 10](https://user-images.githubusercontent.com/122003456/235432375-2ed92ae6-3841-44ce-a343-34e1b2d7cca1.png)

## Below the Break Even Point

### Work unit 1
Test with work unit of 1. Time range is from 7 to 15 microseconds per unit of workload execution. In this test we can see clearly that when the execution of the workload unit is smaller than 10 microseconds the distribution overhead, especially lock contention, cancels the benefits of parallel computation.


#### Time to complete 200 commands as function of work unit size

![Blocking Queue - 200 commands - work unit 1](https://user-images.githubusercontent.com/122003456/235414587-52e8d85f-060d-4f5d-9e85-44cd5c45367f.png)

#### Scale factor for 1, 2 and 4 threads respectively as function of work unit size

![Scalability - Blocking Queue - 200 cmd - work unit 1](https://user-images.githubusercontent.com/122003456/235425978-c6dbb2fa-e96e-4739-9300-2a48a88e14d9.png)

#### Scale factor for 1, 2 and 4 threads respectively as function of work unit execution duration
![Scale - duration - Blocking Queue - 200 cmd - work unit 1](https://user-images.githubusercontent.com/122003456/235432373-d8f5aebe-15da-43a0-85e1-2197578e8e7c.png)

# Next steps

* Check how to bring the break even point down to smaller workloads
* Experiment with non blocking queue









 