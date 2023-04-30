Whenever we attempt to solve a problem by parallel computation, we split it into the sequential and concurrent parts. Then we distribute the concurrent part for computation, in our case using threads. 

Our expectation is that [the performance of the concurrent part will improve](https://en.wikipedia.org/wiki/Amdahl%27s_law) as we add processors, that is, we expect our system to scale when we increase computational power. 

Another expectation is that the distribution method itself will not create excessive overhead. The goal of this benchmark suite is to verify that the use of the command executor thread pool is scalable and to find workload size where the distribution overhead cancels the benefits of the parallel computation.

# Design

# Analysis

## Scalability

## Below the Break Even Point

# Next steps
 