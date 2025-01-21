# The goal of this tutorial is to setup a basic simulation.
This tutorial assumes that you have Heavi installed properly. Out of convenience we will import heavi as following:
```python
import heavi as hv
```
There are two classes that you can use to start your electrical circuit, the Network and Model class. Model inherits from Network and offers more features so we will use the Model class for now.
```python
mymodel = hv.Model()
```
## Nodes
All components are connected between nodes. Each node is represented with a Node object. It is however not intended for a user to manually create node objects. Instead you have to use the `.node()` method of the Network or model class. Lets see a simple example.
```python
node1 = mymodel.node()
node2 = mymodel.node('MyName')
```
Nodes get a name assigned to them. By default the Model will name each node as `Node0` and then counting up `Node1` to `Node12` etc. 
Node names are currently not used directly other than for displaying purposes but they might get a purpose later.
## Sources
You can add a source to your simulation using the `.terminal()` method of the model class. This method requires a Node object to connect it to and a source impedance. 
```python
my_terminal = mymodel.terminal(node1, 50)
```
Additionally it might be more convenient for you to create a node directly with the terminal using the `.port()` method.
```python
my_port_node = mymodel.port(50)
```
The port method will automatically create a new node and return that for you to start connecting things to.
Terminals will by default connect the other potential to the common ground node `mymodel.gnd` which is automatically generated. You can also specify another node as reference voltage using the `gnd=` keyword argument.

## Components
Heavi comes with some basic components by default. Here are some examples.
```python
import heavi as hv
model = hv.model()
n1 = hv.node()
n2 = hv.node()

R = model.resistor(n1,n2,100) # Creates a 100 Ohm resistor
C = model.capacitor(n1,n2,10e-12) # Creates a 10pF capacitor
L = model.inductor(n1,n2,10e-9) # Creates a 10nH inductor
Z = model.impedance(n1,n2,10+2j) # Creates a complex impedance with a value 10+2j Ohms
Y = model.admittance(n1,n2,5-3j) # Creates a complex admittance with a value of 5-3j Siemens
```
In this example some basic values were assigned to these components. There are however some more in depth options to use here.
For one, impedances dont need to be complex. In fact, resistor, capacitor and inductor use the `.impedance(...)` function under water.
Secondly, you can also use functions for your component values. These functions must be callables that take a frequency axis as only argument in the form of a numpy.ndarray. Please bear in mind that you also have to return a numpy.ndarray!. Here is an example of a proper and bad function

``` python

def good_function(f: np.ndarray) -> np.ndarray:
    return 1/(2*np.pi*f*10e-12)

def bad_function(f: np.ndarray) -> float:
    return 50

def fixed_function(f: np.ndarray) -> np.ndarray:
    return 50*np.ones_like(f)

```
You can simply pass these functions and component values. Underwater, heavi will put these into a so called `SimValue` class object. A characteristic of this class is that the compiler assumes that it can call it with the frequency axis as argument and get the value in return. In another tutorial on parameter sweeps and random modelling you can see that you can do many more things. A general feature of `SimValue` class objects is that you can postpone the evaluation of the actual used value to a later stage to enable things like parameter sweeps. 

## Running Simulations

After setting up a simulation you can simply run the simulation using the `.run_sparameter_analysis()` method by passing a frequency array as your argument.

```python
f = np.linspace(1e9,10e9,1001)
Sparams = model.run_sparameter_analysis(f)
```
__important:__ *Running an S-parameter analysis for the first time after installing takes a lot of time because the simulation code must first compile the solver using Numba. After the first time, the compiled function is cached which will then go much much faster.*

This simulation will return an `SParameter` class object. This is simply a container for the 3 dimensional numpy array plus the frequency axis. It also contains convenient attributes such as `Sparams.S21` to quickly gain access to the S21 parameter.

Plotting is also made easy using the build in `hv.plot_s_parameters()' function:

```python
hf.plot_s_parameters(f, [Sparams.S11, Sparams.S21], labels=["S11","S21"], linestyles=["-","-"], colorcycle=[0,1])
```
