# Monte-Carlo Simulations
Heavi supports a feature for Monte-Carlo simulations similar to the parameter sweep interface. Just like the parameter sweep class here is also a monte-carlo class. First lets look at how this would work in a simple example.

### Example case
```python
import heavi as hv

M = hv.Model()

mc = hv.MonteCarlo()

Cvalue = mc.gaussian(1e-12,1e-13) # Gaussian distribution with mean=1pF, standard deviation=0.1pF

n1 = M.port(50)
n2 = M.port(50)

M.capacitor(n1,n2,Cvalue)
M.resistor(M.gnd,n2,10_000)

f = hv.frange(1e6,3e9,1001)

for itt in mc.iterate(1000):
    S = M.run_sparameter_analysis(f)

```
In this setup we create a `MonteCarlo` class object. Next we define a `Gaussian` class object which also inherits from `SimValue`. When running the Monte-Carlo simulation we define how many iteration we want to run. Under water, the MonteCarlo class object will generate a new random value for the specific parameter value.