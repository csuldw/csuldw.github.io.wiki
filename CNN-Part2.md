
## Pooling层

Pooling层位于卷积层之后，用于压缩数据和参数数量量，在一定程度上减小过拟合。简而言之，如果输入是一张图像，那么Pooling层的最主要作用就是压缩图像。总的来说，Pooling层的作用如下：

1. 特征不变性；
2. 特征降维；
3. 在一定程度上减小过拟合，方便优化。


### 梯度推导

已知卷积层的误差项$\delta^{l}$，下面来计算卷积层各个参数的梯度。首先，我们知道Pooling层$a^{l-1}$的输出与下一层卷积层的输入$net^{l}$的关系如下：

$$
net^{l}=a^{l-1} \ast W^{l}+b^{l}
$$

因此，输出层总误差对$l$层权值的偏导数，等于总误差对$l$层输入的偏导数乘以$l$层的输入对$l$层权值的偏导数。总误差对$l$层输入的偏导数刚好等于$l$层的误差项，而$l$层的输入对$l$层权值的偏导数可根据上面的公式来计算出（参考$net^{l}$对$a^{l-1}的偏导数$，旋转180度），最后的表达式如下：

$$
\frac{\partial E\_{total}}{\partial W^{l}} 
= \frac{\partial E\_{total}}{\partial net^{l}}\frac{\partial net^{l}}{\partial W^{l}} 
=\delta^l*\color{green}{rot180(a^{l-1})}
$$

针对误差对卷积$l$层参数$b$的梯度，由于$l$层的每个输入$net^{l}$都携带一个偏置，因此在计算$b^{l}$的梯度时，需要先计算总误差对$l$层各个输入$net^{l}$的偏导数，然后计算各个$net^{l}$与$b^{l}$的偏导数，整个推导过程如下：

$$
\begin{align}
\frac{\partial E\_{total}}{\partial b^{l}} 
&= \sum\_{u} \sum\_{v} \frac{\partial E\_{total}}{\partial net\_{uv}^{l}} \frac{\partial net\_{uv}^{l}}{\partial b^{l}} \\\\
&=\sum\_{u} \sum\_{v} \color{red}{\delta^l\_{uv}}
\end{align}
$$



## FAQ

1. 为什么需要零居中？
2. 归一化的目的？减少各维度数据取值范围的差异而带来的干扰


制作动图：https://cs231n.github.io/assets/conv-demo/index.html