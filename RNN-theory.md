---
layout: post
date: 2018-04-12 00:01
title: "循环神经网络RNN理论剖析"
categories: ML
tag: 
	- Machine Learning
	- deep learning
	- RNN
comment: true
---

待整理。

<!--more-->

## 初识RNN

![](http://www.wildml.com/wp-content/uploads/2015/09/rnn.jpg)

$$
s\_{t} = f(Ux\_{t} + Ws\_{t-1})
\label{1}\tag{1}
$$


$$
o\_{t} = softmax(V s\_{t})
\label{2}\tag{2}
$$

其中$x\_{t}$是t时刻的输入；$s\_{t}$是t时刻的隐藏状态，$f$函数通常为`tanh`或者`ReLU`函数；$o\_{t}$是t时刻的输出。

1. 隐藏层$s\_{t}$可以认为是网络的记忆，通过$t$时刻的记忆，我们可以单独计算出它的输出$o\_{t}$。
2. RNN共享三大权值，分别是上述的`U`、`V`、`W`。
3. RNN有多种形式，比如one-to-one、one-to-many、many-to-one、many-tomany、etc，可参考资料[[1]](http://cs231n.stanford.edu/slides/2016/winter1516_lecture10.pdf)。


## Backpropagation Through Time (BPTT)

1. vanishing gradient（梯度消失）：Long Short-Term Memory (LSTM) 和 Gated Recurrent Unit (GRU) 
2. exploding gradient（梯度爆炸）


$$
E\_{t}(y\_{t}, o\_{t}) = -y\_{t}log o\_{t}
$$

$$
\begin{align}
E(y, o) 
&= \sum\_{t} E\_{t}(y\_{t}, o\_{t}) \\\\
&= - \sum\_{t} y\_{t} log o\_{t}
\end{align}
$$

其中$y\_{t}$是t时刻的正确输出，$o\_{t}$是t时刻预测的输出。整个训练过程的误差图如下：

![](http://www.wildml.com/wp-content/uploads/2015/10/rnn-bptt1.png)

我们训练RNN的目的，是学习三大参数U、V、W，使用的方法是SGD。计算偏导数：


$$
\frac{\partial E}{\partial W} = \sum\_{t} \frac{\partial E\_{t}}{\partial W} 
$$


$$

$$

![](http://www.wildml.com/wp-content/uploads/2015/10/rnn-bptt-with-gradients.png)

## 参考资料

1. http://cs231n.stanford.edu/slides/2016/winter1516_lecture10.pdf
2. http://cs231n.stanford.edu/slides/2017/cs231n_2017_lecture10.pdf
3. http://adventuresinmachinelearning.com/recurrent-neural-networks-lstm-tutorial-tensorflow/
4. http://ir.hit.edu.cn/~jguo/docs/notes/bptt.pdf
5. https://zhuanlan.zhihu.com/p/27485750
5. http://www.wildml.com/2015/09/recurrent-neural-networks-tutorial-part-1-introduction-to-rnns/
6. http://jmlr.org/proceedings/papers/v9/glorot10a/glorot10a.pdf
7. http://colah.github.io/posts/2015-08-Backprop/