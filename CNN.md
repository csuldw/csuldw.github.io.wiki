在神经网络与BP算法一文中介绍了神经网络的原理，可以发现不同层之间是全连接的，当神经网络的深度、节点数变大，会导致过拟合、参数过多等问题。




卷积神经网络通常是由三种层构成：卷积层，Pooling层（一般指Max Pooling）和全连接层（简称FC）。ReLU激活函数也应该算是是一层，它逐元素地进行激活函数操作。在本节中将讨论在卷积神经网络中这些层通常是如何组合在一起的。


一个CNN网络由若干卷积层、Pooling层、全连接层组成。你可以构建各种不同的卷积神经网络，它的常用架构模式为：

	INPUT -> [[CONV -> ReLU] * N -> POOL?]*M -> [FC -> RELU] * K -> FC

	
即N个[卷积层 + ReLU层]叠加，然后叠加一个可选的Pooling 层，重复这个结构M次，最后叠加K个[全连接+Relu]层。通常，

- 当N = M = K = 0时，INPUT -> FC是一个线性分类；
- INPUT -> CONV -> RELU -> FC 
- INPUT -> [CONV -> RELU -> POOL]\*2 -> FC -> RELU -> FC。此处在每个Pooling层之间有一个卷积层;
- INPUT -> [CONV -> RELU -> CONV -> RELU -> POOL]\*3 -> [FC -> RELU]\*2 -> FC。此处每个Pooling层前有两个卷积层，这个思路适用于**更大更深的网络**，因为在执行具有破坏性的Pooling操作前，多重的卷积层可以从输入数据中学习到更多的复杂特征。


CNN特性

1. 局部感知
2. 权值共享


## 理论剖析

### 输入层


### 卷积层

- 滤波器大小
- zero padding（零填充）
- step（步长）



1. 接收一个3D的立体对象：$W\_{1} \times H\_{1} \times D\_{1}$
2. 超参数
	- filter的数量$K$
	- F
	- 步长$S$
	- 补零数$P$
3. 输出一个新的3D对象：$W\_{2}\times H\_{2}\times D\_{2}$
	- $W\_{2} = (W\_{1} - F + 2P)/S + 1$
	- $H\_{2} = (H\_{1} - F + 2P)/S + 1$
	- $D\_{2} = K$（卷积核的个数，对应输出层的深度）
4. 通过参数共享，每个filter共携带$F\cdot F \cdot D\_{1}$个权值，对于整个卷积层，共有$(F\cdot F \cdot D\_{1})\cdot K$个权值，另外还有$K$个偏置bias。




### Relu层

参考:https://github.com/csuldw/csuldw.github.io/wiki/%E6%BF%80%E6%B4%BB%E5%87%BD%E6%95%B0

使用Relu激活函数


权值初始化经验：

- 全0初始化（NO）
- 比较小的随机数（NO）
- 使用高斯分布来初始化，标准差为sqrt(2/n)，其中n为输出神经元的数量（YES）

### Pooling层

- 感受野


1. 接收一个3D的立体对象：$W\_{1} \times H\_{1} \times D\_{1}$
2. 必备超参数
	- 空间范围$F$
	- 步长$S$
3. 输出一个新的3D对象：$W\_{2}\times H\_{2}\times D\_{2}$
	- $W\_{2} = (W\_{1} - F)/S + 1$
	- $H\_{2} = (H\_{1} - F)/S + 1$
	- $D\_{2} = D\_{1}$
4. 将输入导入固定函数，引入0参数



### FC层

## 权值更新推导

对于权值推导，误差使用BP算法由后往前传递，因此可依次分为以下三部分：

1. 输出层
2. Pooling层
3. 池化层


输出层是全连接层，其权值更新规则与上一篇文章介绍的一样，本文不再详细介绍。下面来看Pooling层与卷积层。


### Pooling Layers

克罗内克积(Kronecker product)

$$
\delta\_k^{l-1} = \frac{\partial J(W,b)}{\partial a\_k^{l-1}} \frac{\partial  a\_k^{l-1}}{\partial z\_k^{l-1}} = upsample(\delta\_k^l) \odot \sigma^{'}(z\_k^{l-1})
$$

其中，upsample函数完成了池化误差矩阵放大与误差重新分配的逻辑。


### Convolution Layers 卷积层


前一层的feature map与卷积核进行卷积，然后输入到激活函数中，形成输出层的feature map。每个输出图可与多个输入图进行卷积。整个卷积层的形式如下：

$$
x^{l}\_{j} = f \left ( \sum\_{i \in M\_{j} } x\_{i}^{l-1} \ast k\_{ij}^{l} + b\_{j}^{l}   \right )
$$

其中$M\_{j}$表示选择的输入图，每个输出图都有一个额外的偏置$b$，但是对于一个特定的输出map，卷积每个输入maps的卷积核是不一样的。也就是说，如果输出feature map j和输出feature map k都是从输入map i中卷积求和得到，那么对应的卷积核是不一样的。


已知卷积层的$\delta^{l}$，推导上一层的$\delta^{l-1}$

$$a^l= \sigma(z^l) = \sigma(a^{l-1}*W^l +b^l)$$



### 梯度

$$
\frac{\partial J(W,b)}{\partial W^{l}} = \frac{\partial J(W,b)}{\partial z^{l}}\frac{\partial z^{l}}{\partial W^{l}} =\delta^l*rot180(a^{l-1})
$$




$$
\left( \begin{array}{ccc} a\_{11}&a\_{12}&a\_{13} \\\\
a\_{21}&a\_{22}&a\_{23}\\\\
a\_{31}&a\_{32}&a\_{33} \end{array} \right)    *  \left( \begin{array}{ccc} w\_{11}&w\_{12}\\\\
w\_{21}&w\_{22} \end{array} \right) = \left( \begin{array}{ccc} z\_{11}&z\_{12}\\\\
z\_{21}&z\_{22} \end{array} \right)
$$



$$
z\_{11} = a\_{11}w\_{11} + a\_{12}w\_{12} + a\_{21}w\_{21} +   a\_{22}w\_{22} \\\\
z\_{12} = a\_{12}w\_{11} + a\_{13}w\_{12} + a\_{22}w\_{21} +   a\_{23}w\_{22}\\\\
z\_{21} = a\_{21}w\_{11} + a\_{22}w\_{12} + a\_{31}w\_{21} +   a\_{32}w\_{22}\\\\
z\_{22} = a\_{22}w\_{11} + a\_{23}w\_{12} + a\_{32}w\_{21} +   a\_{33}w\_{22}
$$


模拟反向求导

$$
\nabla a^{l-1} = \frac{\partial J(W,b)}{\partial a^{l-1}} = \frac{\partial J(W,b)}{\partial z^{l}} \frac{\partial z^{l}}{\partial a^{l-1}} = \delta^{l} \frac{\partial z^{l}}{\partial a^{l-1}}
$$



$$\nabla a\_{11} = \delta\_{11}w\_{11}$$

$$\nabla a\_{12} = \delta\_{11}w\_{12} + \delta\_{12}w\_{11}$$

$$\nabla a\_{13} = \delta\_{12}w\_{12}$$

$$\nabla a\_{21} = \delta\_{11}w\_{21} + \delta\_{21}w\_{11}$$

$$\nabla a\_{22} = \delta\_{11}w\_{22} + \delta\_{12}w\_{21} + \delta\_{21}w\_{12} + \delta\_{22}w\_{11}$$

$$\nabla a\_{23} = \delta\_{12}w\_{22} + \delta\_{22}w\_{12}$$

$$\nabla a\_{31} = \delta\_{21}w\_{21}$$

$$\nabla a\_{32} = \delta\_{21}w\_{22} + \delta\_{22}w\_{21}$$

$$\nabla a\_{33} = \delta\_{22}w\_{22}$$


将上面的几个表达式用矩阵的形式转换，形式如下：

$$
\left( \begin{array}{ccc} 0&0&0&0 \\\\
0&\delta\_{11}& \delta\_{12}&0 \\\\
0&\delta\_{21}&\delta\_{22}&0 \\\\
0&0&0&0 \end{array} \right) * \left( \begin{array}{ccc} w\_{22}&w\_{21}\\\\
w\_{12}&w\_{11} \end{array} \right)  = \left( \begin{array}{ccc} \nabla a\_{11}&\nabla a\_{12}&\nabla a\_{13} \\\\
\nabla a\_{21}&\nabla a\_{22}&\nabla a\_{23}\\\\
\nabla a\_{31}&\nabla a\_{32}&\nabla a\_{33} \end{array} \right)
$$


$$
\delta^{l-1} =  \delta^{l}\frac{\partial z^{l}}{\partial z^{l-1}} = \delta^{l}*rot180(W^{l}) \odot  \sigma^{'}(z^{l-1})
$$




## 参考资料


- [CS231n Convolutional Neural Networks for Visual Recognition](http://cs231n.github.io/convolutional-networks/)
- https://project.inria.fr/deeplearning/files/2016/05/session3.pdf
- http://cs231n.stanford.edu/slides/2017/cs231n_2017_lecture5.pdf
- http://cogprints.org/5869/1/cnn_tutorial.pdf
- https://www.cnblogs.com/pinard/p/6494810.html#!comments