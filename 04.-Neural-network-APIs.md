## The basics
A neural network is constructed by stacking several levels one on top of each other. Each level has an input layer of neurons and an output layer of neurons. The output layer is also the input layer of the next level, as depicted in the figure.
<div align="center">
<img src="https://github.com/gcornetta/self-parking-car/blob/main/figures/neuron5.png" alt="The neural network stacked levels" width="70%">
</div>


## The Level class APIs Documentation

###  Class constructor: Level(inputCount: \<number\>,outputCount: \<number\>)
**Description:** This class creates a level of a neural network with `inputCount` input neurons and `outputCount` output neurons with randomised connection weights.

**Parameters:** `inputCount`, type: `number` (the number of input neurons). `outputCounts`, type: `number` (the number of output neurons).

**Usage example:**

```
const level = new Level(4, 6)
```

### feedForward(givenInputs: \<Array\>, level: \<Level\>) (**static method**)
**Description:** Creates a feedforward connection for a given network level and computes the output values for that level.

**Parameters:** `givenInputs`, type: `Array` (the level inputs). `level`, type: `Level Object` (the object with a given network level).

**Returns:** *An array with the neurons output values for that level.* 

**Errors thrown:**  *None*.

**Usage example:**

```
const network = new NeuralNetwork([4, 6, 4])                  // create a network
const inputs = [1, 0, 1, 1]                                   // define inputs for level 0
const outputs = Level.feedForward(inputs, network.levels[0])  // compute outputs of level 0
```


## The NeuralNetwork class
###  Class constructor: NeuralNetwork(neuronCounts: \<Array\>)
**Description:** This class creates a neural network. Array length represents the number of network levels, array elements represents the number of neurons for each level.

**Parameters:** `neuronCount`, type: `Array` (array with the neuron number for each network level).

**Usage example:**

```
const network = new NeuralNetwork([4, 6, 4])
```

### feedForward(givenInputs: \<Array\>, level: \<Level\>) (**static method**)
**Description:** Creates a feedforward connection among all the network levels.

**Parameters:** `givenInputs`, type: `Array` (the level inputs). `level`, type: `Level Object` (the object with a given network level).

**Returns:** *An array with the network output values.* 

**Errors thrown:**  *None*.

**Usage example:**

```
const brain = new NeuralNetwork([4, 6, 4])                   // create a network
const sensorOut = [1, 0, 1, 1]                               // define inputs for level 0
const outputs = NeuralNetwork.feedForward(sensorOut, brain)  // compute outputs of level 0
```


### mutate(network: \<NeuralNetwork\>, amount: \<number\>) (**static method**)
**Description:** Creates a feedforward connection among all the network levels.

**Parameters:** `network`, type: `NeuralNetwork Object` (the network object to mutate). `amount`, type: `number` (the amount of mutation. A number between 0 (no mutation) and 1 (maximum mutation). Default = 1).

**Returns:** *None.* 

**Errors thrown:**  *None*.

**Usage example:**

```
const brain = new NeuralNetwork([4, 6, 4])     // create a network
NeuralNetwork.mutate(brain, 0.2)               // mutate it
```
