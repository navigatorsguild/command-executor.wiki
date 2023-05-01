Whenever we attempt to solve a problem by parallel computation, we split it into the sequential and concurrent parts. Then we distribute the concurrent part for computation, in our case using threads. 

Our expectation is that [the performance of the concurrent part will improve](https://en.wikipedia.org/wiki/Amdahl%27s_law) as we add processors, that is, we expect our system to scale when we increase computational power. 

Another expectation is that the distribution method itself will not create excessive overhead. The goal of this benchmark suite is to verify that the use of the command executor thread pool is scalable and to find workload size where the distribution overhead cancels the benefits of the parallel computation.

# Design
The benchmark is designed around and implemented with [benchmark-rs](https://crates.io/crates/benchmark-rs), which creates a series of measurements for increasing workloads. The workload unit is all tests is a generation of a vector of `N` random strings and sorting it. 
Each benchmark runs the same computation for the same range of workloads with number of threads doubled in each consecutive benchmark. The baseline benchmark performs inline computation in the calling thread without any synchronization overhead.

To find the break even point, that is the point where there is no improvement of performance when using the command executor, the suite is to be run for workload where `N` is of different order of magnitude. 

# Analysis

## Scalability
 
![Blocking Queue - 200 commands - work unit 10000](https://user-images.githubusercontent.com/122003456/235414598-727d804a-b8ad-4520-871b-5fd8be33bf44.png)


![Blocking Queue - 200 commands - work unit 1000](https://user-images.githubusercontent.com/122003456/235414597-bee22451-79f2-467c-b54e-1bea8d52ae52.png)


![Blocking Queue - 200 commands - work unit 100](https://user-images.githubusercontent.com/122003456/235414595-4c821b89-6dbe-415b-8856-34053229cd75.png)

![Blocking Queue - 200 commands - work unit 10](https://user-images.githubusercontent.com/122003456/235414590-2bde55f9-b950-4447-9fba-efa926712857.png)

## Below the Break Even Point

![Blocking Queue - 200 commands - work unit 1](https://user-images.githubusercontent.com/122003456/235414587-52e8d85f-060d-4f5d-9e85-44cd5c45367f.png)

# Next steps


 