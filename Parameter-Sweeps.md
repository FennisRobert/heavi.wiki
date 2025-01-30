# Setting up Parameter Sweeps
Parameter sweeps are very flexibly integrated into Heavi using the `SimParam` class as a basis. First lets look at a basic example and then explain what happens.

### Test Case
We consider a simple two port network with 3 components. A resistor, an inductor and a capacitor.
We want to perform a parameter sweep across two dimensions. First the resistor and inductor value are paired along the same sweep dimension. The resistor will vary in values from 50 to 100 ohms in 10 steps. The inductor will vary from 1nH to 5nH in the same 10 steps (this must be the case). The second dimension considers the capacitor that will vary from 1pF to 20pF in 20 steps. We want to simulate all combinations of the resistor/inductor value pairs with the capacitor values (10 times 20 = 200 variations).

```python
import heavi as hv

M = hv.Model()
f = hv.frange(1e9,2e9,1001)

sweep = hv.ParameterSweep()
Rs = hv.Param.lin(50,100,10)
Ls = hv.Param.lin(1e-9,5e-9,10)
Cs = hv.Param.lin(1e-12,2e-12,20)
sweep.add_dimension(Rs,Ls)
sweep.add_dimension(Cs)

nin = M.port(50)
nout = M.port(50)

nmid = M.node()

M.resistor(nin,nmid,Rs)
M.inductor(nmid,nout,Ls)
M.capacitor(M.gnd,nmid,Cs)

for i in sweep.iterate():
    Sparameters = M.run_sparameter_analysis(f)

```
Lets consider what happens here.
First we create a `ParameterSweep` object which will manage the proper initialization and sweeping of the parameter sweep. Then we create `Param` objects for each parameter. `Param` Inherits from `SimParam` and can be called to 'request' a value for some parameter as a function of frequency. The method `Param.lin(...)` is essentially a alternative constructor equivalent to `hv.Param(np.linspace(start,stop,N))`. 
After creating the `Param` objects we pass them to the parameter sweep object using the `.add_dimension(*Params)` method. This appends the sweep variables to the same dimension. Each `Param` object in the dimension argument must have the same size.

After passing the parameters we use the `.iterate()` method of the `ParameterSweep` class to initiate the parameter sweep. The iterator method will set the `Param` sweep values under water upon each iteration. Underwater it uses the `.set_index(i)` method and `initialize()` on the `Param` object to choose which parameter index is used and then initializes the final value under water.

### Method Chaining
The `ParameterSweep` class also has a convenience method for generating Param objects. For the above example the following would be equivalent.

```python

# Initialize sweep
sweep = hv.ParameterSweep()

# Method 1.
Rs = hv.Param.lin(50,100,10)
Ls = hv.Param.lin(1e-9,5e-9,10)
sweep.add_dimension(Rs,Ls)

# or Method 2

Rs, Ls = sweep.lin(50,100).lin(1e-9,5e-9).add(10)

```
What this notation does is define two linear sweep ranges from some start to end value and then adds them as a dimension in 10 steps. 