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
34            this.sensor=new Sensor(this)         // reference to car sensor
35            this.brain=new NeuralNetwork(        // creates the brain for the car
36                [this.sensor.rayCount,6,4]
37            )
38        }
```

## Providing the car with a brain
At this point, the car can move and sense the environment to detect an obstacle but it has yet no "brain" that allows it to act autonomously. The brain of the car is a simple feedforward artificial neural network with a single perceptron layer.

A car object can be either _parked_ or _moving_ looking for a parking spot. The cars looking for a parking spot are controlled by the _brain_ (i.e., the neural network). This is accomplished during the construction of the `Car` object:

```
30     this.useBrain = controlType === 'AI'
```

and 

```
35     this.brain=new NeuralNetwork(          // creates the brain
36         [this.sensor.rayCount,6,4]
37       )
```

Then, in the `update()` method, the car reads the _brain_ outputs:

```
74     const outputs=NeuralNetwork.feedForward(offsets, this.brain)
```

Initially, the car move in a straight direction and uses its sensor to find a parking spot. The car starts making autonomous decisions only when it finds a parking spot (`this.spotFound = true`). Only when this happens, the outputs of the neural networks (i.e., the brain) are connected to the car controls.

```
76    if (this.useBrain && this.spotFound) {
77         this.controls.forward=outputs[0]
78         this.controls.left=outputs[1]
79         this.controls.right=outputs[2]
80         this.controls.backward=outputs[3]
```

The car has to decide if the decision made are correct. This is accomplished by computing a _loss function_ equal to the average of the euclidean distances of the car corners from the corresponding corners of the target parking spot. Also a _penalty is computed_ if the next car decision worsens the loss function:

```
77    if (this.loss && this.loss !== 0) {      // if decisions have already been maken  
78       const loss = this.loss                // the old loss
79       this.loss= this.#getLoss()            // the new loss
80       if (this.loss > loss) {
81           penalty = this.loss - loss        // bad decision: penalty
82       } else {
83           penalty = 0                       // good decision: no penalty
84       }
85    } else {
86      this.loss= this.#getLoss()             // first decision, still no penalty
87      penalty = 0
88    }
```

The _loss_ is used to calculate the car _fitness_ as follows:

```
94    this.fitness = (1 /(this.loss + 1)) - (penalty * 0.05)
```

Namely, the _fitness_ is inversely proportional to the car _loss_:

$$ fitness = \frac{1}{loss + 1} - 0.05 \times penalty $$

Observe that I add $+1$ to the loss to avoid divisions by zeros because ideally (for the ideal car) the loss function can be $0$. Also, the penalty is multiplied by a _damping factor_ of $0.05$ (i.e., a model _hyperparameter_) to avoid the possibility of having a negative fitness if the penalty is too big.
   
## Genetic algorithm
Now, the car can move, can sense the environment and has a brain to make autonomous decisions and to detect if the decision was either good or bad. But, how can the car learn? Namely, how can the car correctly configure its brain to perform the correct action for a given sensors input?

Learning is equivalent to compute the neural network weights and biases that lead to the fittest model (i.e., the best parking). Normally, a machine learning model is trained using a training dataset relative to a known behaviour, but that is not the case. When no training dataset is available a **genetic algorithm** must be used.

The idea is very simple and the implementation goes through the following steps:
1. first an initial population of cars with random brains is created. If the population is sufficiently high, with luck we could have also generated the best car.
2. if the fitnesses of the generated cars are not high enough, the best car (with the highest fitness) is used to evolve and create a new generation of cars. The evolution is implemented through a mutation process in which a given percentage of weights and biases (this is another model _hyperparameter_) are randomly changed to create a new brain.

The algorithm iterates several times through step 2 until a satisfactory solution is reached.

The genetic algorithm is implemented in the `main.js` file in the simulator folder (not the `main.js` file of the `Electron` application). First a population of cars is generated:

```
25    const N = 300                // 300 cars generated
26    const cars = generateCars(N)
```

Function `generateCars()` is defined in `main.js` as follows:

```
56    function generateCars (N) {
57        const cars = []
58
59        for (let i=1; i<=N; i++) {
60            /** 
61             * create car instance at (x, y, w, h)
62             * (x, y): car position on canvas (x is the center of lane #1)
63             * (w, h): car width and height in pixels
64             */
65            cars.push(new Car(road.getLaneCenter(1), 100, 30, 50, 'AI'))
66        }
67        return cars
68    }
```

It is assumed that `cars[0]` (i.e., the first car of our population) is the best one:

```
28    let bestCar=cars[0]
```

So far the iteration process is not automatic. After each simulation, the user may decide whether saving or not the generated brain in the **browser localStorage**. Thus the algorithm tries to retrieve the best brain generated so far from the _localStorage_:

```
35    if (window.localStorage.getItem('bestBrain')) {
36        for (let i=0;i<cars.length;i++){
37            cars[i].brain=JSON.parse (
38                window.localStorage.getItem('bestBrain'))
39            if(i!=0) {                                                                                       //if not the best car
40                NeuralNetwork.mutate(cars[i].brain, Number(document.getElementById('mutationAmount').value)) // mutate
41            }
42        }
43    }
```

Note that initially (code not shown). The algorithm tries to fetch from _localStorage_ the best brain and if the database is empty sets the best brain to a default value.

The best car is updated in the `animate()`function (namely, the function used to animate the cars in the HTML canvas):

```
83    bestCar = cars.find(
84        c => c.fitness === Math.max(...cars.map(c=>c.fitness))
85    )
```