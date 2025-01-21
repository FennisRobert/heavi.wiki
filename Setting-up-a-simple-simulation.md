# The goal of this tutorial is to setup a basic simulation.
This tutorial assumes that you have Heavi installed properly. Out of convenience we will import heavi as following:
```python
import heavi as hv
```
There are two classes that you can use to start your electrical circuit, the Network and Model class. Model inherits from Network and offers more features so we will use the Model class for now.
```python
mymodel = hv.Model()
```
All components are connected between nodes. Each node is represented with a Node object. It is however not intended for a user to manually create node objects. Instead you have to use the `.node()` method of the Network or model class. Lets see a simple example.
```python
node1 = mymodel.node()
node2 = mymodel.node('MyName')
```
Nodes get a name assigned to them. By default the Model will name each node as `Node0` and then counting up `Node1` to `Node12` etc. 
Node names are currently not used directly other than for displaying purposes but they might get a purpose later.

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

