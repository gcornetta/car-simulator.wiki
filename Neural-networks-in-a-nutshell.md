## Bio-inspired networks
Neural networks can be considered *bio-inspired* networks whose elements mimic the behaviour of neurons. Neurons are the fundamental units of the brain and nervous system, the cells responsible for receiving sensory input from the external world, for sending motor commands to our muscles, and for transforming and relaying the electrical signals at every step in between. A biological neuron is formed by three parts:
1. The **dendrons**, namely the neurone inputs.
2. The **nucleus** where the information processing happens.
3. The **axons**, namely the output connections with other neighbouring neurons. 
<div align="center">
<img src="https://github.com/gcornetta/self-parking-car/blob/main/figures/neuron2.png" alt="A biological neuron" width="70%">
</div>
Sensory organs transform external stimuli (i.e., the information) into electricity. Now, a biological neuron accumulates all this information and charges itself at a given potential. If this potential is above a certain threshold, the information is considered relevant and the neuron fires and transmits the information (in the form of electrical stimulus) to its neighbours. Similarly, an <b>artificial neuron</b> (also known as <I>perceptron</i>) is a mathematical abstraction of its biological counterpart and has several inputs, a nucleus and an output.
<div align="center">
<img src="https://github.com/gcornetta/self-parking-car/blob/main/figures/neuron3.png" alt="An artificial neuron" width="50%">
</div>
In its, simplest configuration, the nucleus implements a linear transfer function $z(x_1, x_2, \ldots, x_n)$ of the inputs $x_1, \ldots, x_n$:

$$ z(x_1, x_2, \ldots, x_n) = \sum_{i=1}^nw_ix_i + b$$

Where $w_i$ represents the weight (i.e., the relevance) of input $x_i$ and $b$ is the bias of the neuron. Now, consider this equation for the elementary case of a one-input perceptron. The transfer function reduce to:

$$ z(x) = wx + b$$

Where $b$ (i.e., the bias) is an arbitrary constant that can be either positive or negative. Observe this simple liner equation. It is the equation of a **straight line** with slope $w$ and offset $b$. Now, let's assume that the perceptron must fire when $z(x) > 0$; this means that:

$$ wx + b > 0 \longrightarrow wx > b$$

Note that I don't write $-b$ because the bias is an arbitrary constant and can be either positive or negative. Hence, the neuron fires when the weighted inputs is above the bias $b$ (i.e. the *threshold value*).

If the perceptron has two inputs the transfer function $z$ is the equation of a plane. In the general case of $n$ inputs (with $n \ge 3$), $z$ represent an _hyperplane_ in an n-dimensional space.

It is possible to combine several neurons into many layers to implement complex networks as depicted in the figure, forming an **Artificial Neural Network** (ANN).
<div align="center">
<img src="https://github.com/gcornetta/self-parking-car/blob/main/figures/neuron4.png" alt="An artificial neural network" width="50%">
</div>
In its simplest configuration, an artificial neural network is made by three layers: the input layer, the hidden layer, and the output layer. More complex networks may have several hidden layers. The input layer takes raw input from the environment. No computation is performed at this layer. Nodes here just pass on the information (_features_) to the hidden layer. As the name suggests, the nodes of the hidden layer are not exposed. This layer performs the computations on the features entered through the input layer and transfers the result to the output layer. Finally, the output layer brings the information learned through the hidden layer and delivers the final value as a result.

All hidden layers usually use the same activation function. However, the output layer will typically use a different activation function from the hidden layers. The choice usually depends on the application.

Observe that the network is completely connected, namely, each neuron of a given level is connected to all the neurons of the next level. This is not true in biological neural networks; however we can simulate the behaviour of a biological network assigning a low or zero weight to those connections that are not relevant.

Now, if each neuron implements a linear transfer function $z(x_1, x_2, \ldots, x_n)$, the artificial neural network obtained combining several levels will implement still a linear function. This means that such a network could be used only to solve simple linear regression problems. To overcome this limitation, a perceptron has also an **activation function** $y = f(z)$.

Auer, Burgsteiner and Maas have demonstrated in [this paper](https://web.archive.org/web/20110706095227/http://www.igi.tugraz.at/harry/psfiles/biopdelta-07.pdf) that networks of perceptrons whose output values fall in the range $[-1, +1]$ can approximate any continuous function and are hence suitable to solve problems of any complexity.

Thus, in reality, in many practical cases, the neurons of an artificial neural network are continuously firing output real values $y \in [-1, +1]$. This behaviour is accomplished using an activation function. The goals of an activation function are:
1. transform the network into a non linear network.
2. scale the values of $z(x_1, x_2, \ldots, x_n)$ either in the range $[0, 1]$ or $[-1, +1]$ depending on the specific application.

## The self parking car brain
The neural network that controls the behaviour of the self-parking car is very simple. It a simple **feedforward** network with three layers. In such networks the connections between nodes do not form a cycle. the flow of information occurs in the forward direction (i.e., from input to output). The input is used to calculate some intermediate function in the hidden layer, which is then used to calculate an output.

In our specific case the input layer has eight input nodes corresponding the Lidar detection at $0^{\circ}, 45^{\circ}, 90^{\circ}, 135^{\circ}, 180^{\circ}, 225^{\circ}, 270^{\circ}$ and $315^{\circ}$. For the sake of simplicity, the hidden layer has only six nodes, whereas the output layer has four nodes, corresponding to forward, backward, left and right directions.