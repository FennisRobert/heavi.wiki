# Creating Libraries
In order to facilitate custom component libraries, heavi uses the `BaseComponent` class as a base class for users to realize behavior around.
The BaseComponent class is intended to offer a convenient way of defining custom component behavior without having to change the Network class itself and safely integrating with the Network compiler.

Lets look at the simplified version of the BaseComponent class.

```python
from __future__ import annotations
from .rfcircuit import Network, Node

class BaseComponent:

    def __init__(self):
        self.network: Network = None
        self.nodes: dict[int, Node] = {}
        self.gnd: Node = None

    def __validate__(self):
        # validation code
        
    def __on_connect__(self):
        raise NotImplementedError("This method must be implemented in the child class.")
    
    def node(self, index: int) -> Node:
        return self.nodes.get(index, None)
    
    def connect(self, *nodes, gnd: Node = None) -> BaseComponent:
        """ Connect the component to the network. 

        Parameters:
        -----------
        *nodes : Node
            The nodes to connect the component to.
        gnd : Node
            The ground node to connect the component to.
        """
        self.gnd = gnd
        for i, node in enumerate(nodes):
            self.nodes[i+1] = node

        for node in self.nodes.values():
            if isinstance(node, Node):
                self.network = node._parent
        
        self.__validate__()
        self.__on_connect__()
        return self
```
In order to implement a custom component the user needs to define two methods: `__init__` and `__on_connect__`. 
The init method may do anything it wants as long as it calls `super().__init__()` method. The rest of the functionality is up to the user.

The `__on_connect__(self):` method is called automatically by the user when they call the `.connect(*nodes)` method. 
The initialization of the BaseComponent class initializes the `.network` attribute. This does not have to be given by the user as it will be extracted from the `Node` objects passed to the `.connect` method. 

The goal of the on_connect dunder method is to actually add the required components to the underlying Network or Model class object. The nodes that were passed to the user can be requested using the `.node(i)` method. The counter starts at 1 in this case corresponding to terminal 1 onwards.

A simple example of a resistor component would look as following.

```python

class CustomResistor(BaseComponent):

    def __init__(self, Rvalue: float):
         super().__init__()
         self.R = Rvalue

    def __on_connect__(self):
        self.network.resistor(self.node(1), self.node(2), self.R)


# in your project this could be used as

M = hv.Model()

n1 = hv.node()
n2 = hv.node()

CustomResistor(50).connect(n1,n2)

```

This would be sufficient to integrate this resistor into the software.

The reason this works is that after calling the `.connect()` method, the BaseComponent wil store the Network associated with either of the nodes internally into the `.network` attribute. The two nodes will be, in order, stored as node 1 and node 2. After the `.connect()` method, the BaseComponent will first validate that all the properties are set correctly and then call the `__on_connect__()` method in which you, the user will add the resistor to the network.
