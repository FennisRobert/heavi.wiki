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
Rs, Ls = hv.Param.lin(50,100).lin(1e-9,5e-9).add(10)
Cs = hv.Param.lin(1e-12,2e-12).add(20)

nin = M.new_port(50)
nout = M.new_port(50)

nmid = M.node()

M.resistor(nin,nmid,Rs)
M.inductor(nmid,nout,Ls)
M.capacitor(M.gnd,nmid,Cs)

for i in sweep.iterate():
    Sparameters = M.run(f)
    sweep.submit(Sparameters,f)

MdimSparam = sweep.generate_mdim()
```
Lets consider what happens here.
First we create a `ParameterSweep` object which will manage the proper initialization and sweeping of the parameter sweep. Then we create `Param` objects for each parameter. `Param` Inherits from `SimParam` and can be called to 'request' a value for some parameter as a function of frequency. The method `Param.lin(start,stop).add(N)` is essentially a alternative constructor equivalent to `np.linspace(start,stop,N)`. The reason that the number of elements and the start/stop are split is because one may also want to add two parameters that are linked in the same dimension (as with the example).

After creating the parameters we use the `.iterate()` method of the `ParameterSweep` class to initiate the parameter sweep. The iterator method will set the `Param` sweep values under water upon each iteration. Underwater it uses the `.set_index(i)` method and `initialize()` on the `Param` object to choose which parameter index is used and then initializes the final value under water.

After the sweep is done we can submit the resultant S-parameters plus the frequency axis to the sweep parameter. If we do this we may use the `.generate_mdim()` function to generate a multi dimensional S-parameter class object. In this object we can do two things.
First we will now have S-parameter data over multiple axis. For example, an NxM sweep will return an S11 that is of shape `(N,M,Nfreqs)`. 

Second we can interpolate along different axis dimensions. For example, in a 1 dimensional sweep we may look at our Sparameter at a given frequency point as following:

```python
var_axis = np.linspace(val1, val2, 201)
S11_var = SMdim.intS(1,1)(var_axis, 3e9)
```
This will interpolate along the first axis at frequency 3GHz.