In the current scientific computing world, complex algorithms and rich hardware are able to address the modular demands of computations. Since the development of computer systems, the computing has been faster and efficient with the scaling of hardware to meet the computation goals. A long deficiency of complex hardware for implementation of computationally intensive algorithms was resolved with the current breakthrough of GPU's in high-performance computing for Machine learning and deep learning algorithms. 
Most of the computing strategies can be simplified into basic linear algebra operations such as addition, multiplication, subtraction, inversion and such. Out of the listed operations, matrix multiplication and inversion are the most computationally intensive operations. 

Most of the matrix operations are performed sequentially in the CPU cores. And the computation time scales with the size of the matrix as a factor $$ \theta(n^3) $$. Hence, the complexity is proportional to the size of matrices under the constrained hardware with limited cache memory and RAM. The same problem still exists with multicore systems or distributed systems as there's a threshold on the resources mentioned. On the other hand, GPU is composed of several thousands of core with several gigs of memory. The distributed computing enables parallelism across the cores with a super fast flow of data because of super huge bandwidth. This enables to massively reduce the computation time as the device is able to scale its performance with the data size. This gives us a valid reason to switch from CPUs to GPUs for computationally heavy operations where the CPU based operations don't scale with the data in a constant rate. This will be really benefit for the computationally heavy domains such as machine learning, deep learning, linear algebra, optimization, data structures and such. We've done benchmarking on the intensive linear algebra operations i.e. Matrix multiplication and inverse on CPU vs GPU. The CPU version was deployed on multicore processor with 16 cores and 64GB RAM memory with Numpy arrays in python. 

The GPU Version was deployed on NVIDIA Tesla K40 with 11GB GPU memory with Tensorflow. 

![](https://github.com/ceodspspectrum/CARC_WORK/blob/master/inv.png)

Fig 1. Time for Matrix Inversion vs size of Matrix N  


![](https://github.com/ceodspspectrum/CARC_WORK/blob/master/mul.png)

Fig 2. Time for Matrix Multiplication vs size of Matrix N  

The implementations can be found here. 
`https://github.com/ceodspspectrum/CARC_WORK/tree/master/master`



Tensorflow is a deep learning library which is open sourced by google. It provides primitives for defining functions on tensor and automatically computing their derivatives. Tensorflow uses tensor for data representation which enables them to represent any multidimensional array of numbers. 

**Comparision between Numpy and Tensorflow**

Numpy supports Ndarray as tensorflow does in form of tensors making both of them N-d array libraries.

However Numpy doens't offer method to create tensor functions and automatically compute derivatives and doesn't support GPU implemetations. So for processing data of higher dimensions, 
Tensorflow outperforms Numpy array with its GPU implementations. 

**Numpy vs Tensorflow Implementations**

***Numpy***

		import numpy as np
		a=np.zeros((2,2))
		b=np.zeros((2,2))
		np.sum(b,axis=0)
		a.shape
		np.reshape(b,(1,3))



***Tensorflow***

		import tensorflow as tf 
		tf.InteractiveSession()
		a=tf.zeros((2,2))
		b=tf.ones((2,2))
		tf.reduce_sum(b,reduction_indices=1).eval()
		a.get_shape()
		tf.reshape(b,(1,3)).eval()

It is important to note that tensorflow requires explicit evaluation i.e tensorflow computation 
defines a computational graph which only gets initialized with values after evaluated. 

example. For numpy

		a=np.zeros((2,2)) ; print(a)
	immediately gives value of a .

However for tensorflow

		a=tf.zeros((2,2))
		print(ta) 
   doesn't return the value until
		
               print(ta.eval())

So It is important to understand how tensorflow works and initializes it's environment

Tensorflow uses session object which encapsulates the environment in which the tensors are evaluated.

A tf session for performing multiplication is demonstrated below:

		a= tf.constant(9999999)
		b=tf.constant(111111111)
		c=a*b
		with tf.session() as sess:
		     print(sess.run(c))
		     print(c.eval())


“TensorFlow programs are usually structured into a construction phase, that assembles a graph, and an execution phase that uses a session to execute ops in the graph.”

Tensorflow Variable:
“When you train a model you use variables to hold and update parameters. Variables are in-memory buffers  containing tensors”. TensorFlow variables must be initialized before they have 
values! Contrast with constant tensors
		
		W=tf.Variable(tf.zeros((2,2)), name="weights")
		R=tf.Variable(tf.random_normal((2,2)), name="Random_weights")

		with tf.session() as sess:
		       sess.run(tf.initialize_all_variables())
			print(sess.run(W))
			print(sess.run(R))

Converting numpy data to tensor

		a=np.zeros((3,3))
		t_a=tf.convert_to_tensor(a)
		with tf.session() as sess:
			print(sess.run(t_a))

For scalable variable for performing operations we can use `tf.placeholder` which makes dummy nodes that provide entry points for data to computational graph.  And `feed_dict` can be used to map from tf.placeholder vars to data(np arrays,list,etc)


		input1= tf.placeholder(tf.float32)
		input2 = tf.placeholder(tf.float32)
		output = tf.mul(input1, input2)
		with tf.Session() as sess:
			print(sess.run([output], feed_dict={input1:[7.], input2:[2.]}))