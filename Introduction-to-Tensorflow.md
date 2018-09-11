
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
		print(ta) doesn't return the value until
		print(ta.eval())

So It is important to understand how tensorflow works and initializes it's environment

Tensorlow uses session object which enscapulates the environment in which the tensors are evaluated.


