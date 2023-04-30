Whenever we attempt to solve a problem by parallel computation, we split it into the sequential and concurrent parts. Then we distribute the concurrent part for computation, in our case using threads. 

Our expectation is that [the performance of the concurrent part will improve](https://en.wikipedia.org/wiki/Amdahl%27s_law) as we add processors, that is, we expect our system to scale when we increase computational power. 

Another expectation is that the distribution method itself will not create excessive overhead. The goal of this benchmark suite is to verify that the use of the command executor thread pool is scalable and to find workload size where the distribution overhead cancels the benefits of the parallel computation.

# Design
The benchmark is designed around and implemented with [benchmark-rs](https://crates.io/crates/benchmark-rs), which creates a series of measurements for increasing workloads. The workload unit is all tests is a generation of a vector of `N` random strings and sorting it. 
Each benchmark runs the same computation for the same range of workloads with number of threads doubled in each consecutive benchmark. The baseline benchmark performs inline computation in the calling thread without any synchronization overhead.

To find the break even point, that is the point where there is no improvement of performance when using the command executor, the suite is to be run for workload where `N` is of different order of magnitude. 

# Analysis

## Scalability

## Below the Break Even Point

# Next steps
 