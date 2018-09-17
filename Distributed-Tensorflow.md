>### In this tutorial, we will explore two different distributed methods for using TensorFlow: # 

* Running parallel experiments over many GPUs (and servers) to search for good hyperparameters. (**Model Parallelism**)
* Distributing the training of a single network over many GPUs (and servers), reducing training time.(**Data Parallelism**)

***
>### Model Parallelism
Different layers in a network may be trained in parallel on different GPUs. This training procedure is commonly known as "model parallelism" 

>### Data parallelism
Here, we use the same model for every device, but train the model in each device using different training samples.

>### Tightly Coupled Parallelism
In "data parallelism" , we use the same model for every device, but train the model in each device using different training samples. This contrasts with model parallelism, which uses the same data for every device but partitions the model among the devices. Each device will independently compute the errors between its predictions for its training samples and the labeled outputs (correct values for those training samples). Because each device trains on different samples, it computes different changes to the model (the "gradients"). However, the algorithm depends on using the combined results of all processing for each new iteration, just as if the algorithm ran on a single processor. Therefore, each device has to send all of its changes to all of the models at all the other devices.
![](https://d3ansictanv2wj.cloudfront.net/figure1-1cd2c0441cf54f2237e3d8720180cb45.png)
> Figure 1. In data parallelism, devices train with different subsets of the training data. Image courtesy of Jim Dowling. 
> ![](https://d3ansictanv2wj.cloudfront.net/figure2-f3599b8db486355f7427b3bb860692c3.png)

>Figure 2. Asynchronous and synchronous training with stochastic gradient descent (SGD). Image courtesy of Jim Dowling.
souce : https://www.oreilly.com/ideas/distributed-tensorflow

### Parallel experiments

It’s easy to parallelize parameter sweeps over many GPUs, as we need a central point only to schedule the experiments. 
**TensorFlow does not provide built-in support for starting and stopping TensorFlow servers, so we will use Apache Spark to run each TensorFlow Python program in a PySpark mapper function.** 

Below, we define a launch function that takes as parameters **(1) the Spark session object** , **(2) a map_fun** that names the TensorFlow function to be executed at each Spark executor, and **(3) an args_dict** dictionary containing the hyperparameters. Spark can run many Tensorflow servers in parallel by running them inside a Spark executor. A Spark executor is a distributed service that executes tasks. 