## The basics
The simulator implements a number of tasks aimed at finding the best car, namely the one that fits best the ideal model and that is capable to park in the target spot with minimal losses. The **loss function** is a measure of how war is the car with respect the parking spot. The lower the losses, the better the car. Conversely, the **fitness function** is defined as the inverse of the losses. Thus, the lower the losses, the better the fitness.

To perform its task, the self parking car must have:
1. the capability to move and steer in order to reach the parking spot.
2. the capability to perceive the surrounding environment and to detect obstacles.
3. the capability to analyse the sensor outputs and to control its movements accordingly.
4. the capability to learn and evolve towards an optimal car that is capable to efficiently execute the parking operation.

## Providing the car with mobility
Car controls are defined in the `Control` class. The constructor of this class behaves differently depending on if the car must be controlled by keyboard or act autonomously. In the former case an event listener on keyboard events is created.

The `Car` class is connected to the controls in the constructor if the `controlType` property of the class constructor is set to `ÀI`:
```
40     this.controls = new Controls(controlType) 
```

The position of the car on the screen is updated by the `update()` method, The position of the car is updated only if the car is not damaged:

```
63        if(!this.damaged) {
64            this.#move()                                            // update car position
65            this.polygon=this.#createPolygon()                      // polygon attribute associated to car
66            this.damaged=this.#assessDamage(roadBorders, parked)    // check if car is damaged
67        }
```

The private method `#move()` updates the car position according to the value of the controls accessible to the `controls` property.

## Providing the car with perception
Car perception is implemented in the `Sensor` class. This class provide methods to draw and update sensor rays and to read the distance from an object or from the sides of the road.

A car is connected to the sensors in the constructor of the `Car` class:

```
33       if (controlType !== 'DUMMY') {
34            this.sensor=new Sensor(this)                             // reference to car sensor
35            this.brain=new NeuralNetwork(                            // creates the brain for the car
36                [this.sensor.rayCount,6,4]
37            )
38        }
```

## Providing the car with a brain
At this point, the car can move and sense the environment to detect an obstacle but it has yet no "brain" that allows it to act autonomously.

The brain of the car is a simple feedforward artificial neural network with a single perceptron layer.

## Genetic algorithm 