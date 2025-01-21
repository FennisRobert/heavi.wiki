# Setting up Parameter Sweeps
Parameter sweeps are very flexibly integrated into Heavi using the `SimValue` class as a basis. First lets look at a basic example and then explain what happens.

### Test Case
We consider a simple two port network with 3 components. A resistor, an inductor and a capacitor.
We want to perform a parameter sweep across two dimensions. First the resistor and inductor value are paired along the same sweep dimension. The resistor will vary in values from 50 to 100 ohms in 10 steps. The inductor will vary from 1nH to 5nH in the same 10 steps (this must be the case). The second dimension considers the capacitor that will vary from 1pF to 20pF in 20 steps. We want to simulate all combinations of the resistor/inductor value pairs with the capacitor value pairs (10 times 20 = 200 variations).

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

