Here, the main concepts of section 5 (**Case Studies**) are mentioned in order to give an idea about what is technically implemented. 
Questions are added on the end of the Page. 


## Game of Life 

As explained in the paper, the Game of Life algorithm enables to visualize different patterns based on simple rules. These rules were as follows. 

1. A live cell with 2 or 3 live neighbors lives.
2. A live cell with less than 2 live neighbors dies.
3. A live cell with more than 3 live neighbors dies.
4. A dead cell with exactly 3 live neighbors becomes alive.

The objective of implementing Game of Life with Uncertain<T> is to enable the sensors in the algorithm to measure with noisy sensors and still be able to operate as if they have a perfect sensor. 

### Ideal case 

In the ideal situation, a sensor checks the neighboring cells whether they are alive or not simply by sensing the value 1 for alive cells and 0 for dead cells.  

### Naive Life case 

Here, it is assumed that the sensing operation is noisy and gives random value coming from a gaussian distribution with a mean 0 and predefined standard deviation (or variance). In other words, instead of giving 1 to the alive cells, the sensor gives 0.8 or 0.7 or 1.3 depending on how big the variance is (how noisy is the sensor). 


### Sensor Life case 

Similarly to the naive case, the sensor is still noisy. however, instead of taking one noisy measurement from the sensor, multiple noisy measures are taken which forms a distribution (a set of samples). So instead of working with one sample, we work with a whole distribution. 


### Bayes Life case 

The Bayes life case is an improved version of the sensor life case. The idea is as follows: instead of taking all the random samples from the noisy sensor, take the measurements that are only greater than or equal to 0.5. This way we have a more meaningful distribution and enables to tolerate the noises effectively to some extend. 


### Note 

It should be noted that the sampling function implemented in Game of Life (c++) is `Histogram`. While in the c# code and paper the sampling function used is the `Monte Carelo` method. This is to be updated later on after understanding how Monte Carlo Sampling works. 



## GPS (To be updated)

# Questions 




