The `SimValue` and related classes can be found under: `heavi.numeric`:
```
heavi/
    ...
    numeric.py
```
# SimValue Interface
In order to facilitate custom simulation value handling heavi comes with a base class called `SimValue`. The class definition as of version 0.2.1 is as following:

```python 

class SimValue:

    def __init__(self, value: float):
        self._value = value

    @property
    def value(self) -> float:
        return self(1)
    
    def scalar(self) -> float:
        return self(1)
    
    def initialize(self) -> None:
        pass

    def __call__(self, f: np.ndarray) -> np.ndarray:
        return np.ones_like(f) * self._value
    
    def __repr__(self) -> str:
        return f"SimValue({self._value})"
    
    def negative(self) -> SimValue:
        return SimValue(-self._value)
    
    def inverse(self) -> SimValue:
        return SimValue(1/self._value)

```

Users can inherit from SimValue to implement custom behavior. The rest of this page will be dedicated to discussing what the default methods are and how to use them.

## value property
The value property is called by the interface to acquire a component value for example or parameter value when displaying and outputting things in the terminal. By default the value property will simply try to evaluate its value at 1Hz.

## Scalar method
The scalar method is by default similar to the value property and might be omitted in later versions.

## Initialize method
The initialize method is can be called on SimValue objects to tell the object to initialize or set its values/properties required to be able to evaluate itself. This method is used in the `Random` and `Param` class to set internal attributes for evaluation later on. For example, in the Random class, the initialize method will generate a new random value.

## `__call__` dunder method
The `__call__` dunder method is used to eventually generate a value given an array of frequency points and must therefor always return a frequency array. Be careful when implementing this method for scalar valued function to not return a float:
```python

    # RIGHT IMPLEMENTATION
    def __call__(self, f: np.ndarray) -> np.ndarray:
        return self.some_value * np.ones_like(f)
    
    # WRONG IMPLEMENTATION
    def __call__(self, f: np.ndarray) -> np.ndarray: # Does not return an array!
        return self.some_value
```

## `__repr__` dunder method
Implement the __repr__ method to instruct the class how to display itself in the terminal.

## Negative method
Implementing the negative method is very important for proper functioning of heavi. It may not necessarily be used but it will be used if properties are used to define impedances or admittances. For this reason, the SimValue class object must have a method to return a version of itself that returns the same value but negative. A safe implementation of this that would always work safely could be this:

```python

    def negative(self) -> SimValue:
        return Function(lambda f: -self(f))
```

The `Function` class is a version of the SimValue class that represents functions that are evaluates at each frequency.

The reason that SimValue doesn't default to this implementation is to prevent unneccesary computational overhead when calling various nested functions.

## Inverse method
The inverse method is the exact same as the negative method but instead it returns one divided by the SimValue instead of the negative. This is necessary because this is used when SimValues are used in defining the impedance values as everything is eventually mapped to admittance values.

__important:__ *In later versions of heavi, the SimValue class will be split into a base class implementing this default behavior and a specific class for scalar values. In this case, a user wouldn't have to be forced to implement the negative and inverse function.*


    