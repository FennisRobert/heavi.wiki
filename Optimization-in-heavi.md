# Optimisation
The optimisation features that are being worked on can be found in the `heavi.lib.opt` module. 
Optimisation in heavi is also realised using `SimParam` objects but it does not implement an actual optimisation routine. Instead it offers a set of convenience classes and functions to easily generate the desired options and methods required to use optimisation algorithms in `SciPy'.

## Setting up an optimisation script.
In this example we will show a simple illustration of using the optimisation module (as it is now) to find the component values for a simple LC filter.

```python
import heavi as hv
from heavi.lib import optim

M = hv.Model()

p1 = M.quick_port(50)
p2 = M.quick_port(50)

opt = optim.Optimiser(M)

M.inductor(p1,p2, opt.add_param(-9, (-11,-6), mapping=lambda x: 10**x))
M.capacitor(M.gnd, p2, opt.add_param(-12,(-14,-9), mapping=lambda x: 10**x))

opt.add_freqlevel(0.1e9, 2e9, 21, (1,1), optim.dBbelow(-15,norm=4), weight=5)
opt.add_freqlevel(5e9, 8e9, 21, (2,1), optim.dBbelow(-15,norm=4))

## Starting the optimisation
from scipy.optimize import differential_evolution

x0 = differential_evolution(opt.generate_objective(2,differential_weighting=True), bounds=opt.bounds, popsize=50)

## Seeing the results

fs = hv.frange(1e9,10e9,1001)

S = M.run_sp(fs)

hv.plot_s_parameters(fs,[S.S11,S.S21], labels=['S11','S21'])
```
The first action after initialising the model with two ports is the generate an `Optimiser` object. This class manages all the optimization parameters and abstractions of generating objective functions.

Next two components are added and for the component values the `.add_param()` method of the Optimiser class object is used.

The `add_param` method generates a new optimisation parameter that the optimiser can use. The first argument is the initial component value. Next follows a tuple for its bounds (limits on how small and large they may get. The optional argument `mapping` offers the user the ability to add a function through which the component value is parsed first. In this case, the component value is the exponent instead of the value. This is because you want an equal resolution in very small and very large component values in terms of the sensitivity in the search space. 

After generating the components two optimisation goals are added through the `. opt.add_freqlevel()` method. In this point of the development the functionality here is quite restrictive.

The `opt.add_freqlevel ` method first takes two arguments which are the lower and upper frequency bound at which the goals work. The 3rd argument is the number of sample frequency points in which the objective function will be evaluated. The 4th argument will be the S-parameter index ((2,1) for S21) that will be evaluated for this goal and the 5th argument is the metric. The metric should be a callable function that takes the specified S-parameters in those frequency points as a `np.ndarray` and returns a single positive float. The larger the floating point value, the farther it is away from the desired target performance. The built in `dBbelow` function generates such a metric function based on a decibel level and a P-norm which specifies how the values are added. 
A user can specify a positive float for the P-norm or specify `LpNorm.MIN, LpNorm.MAX, LpNorm.LP1, LpNorm.LP2`. Lastly, one can optionally specify a weight that determines how much the objective counts.

After the optimisation goals are added the `differential_evolution` algorithm is imported from the `SciPy` module. To call it, you can simply generate an objective function through the `.generate_objective()` method. The first argument is again the P-norm used to combine the different objective functions. In this case, the feature `differential-weighting` is added because it sometimes helps with converging in cases of multiple objective functions. Similarly you can use the `.bounds` property to easily get the bounds of the parameters in the right format and the `.x0` property in case you need the initial starting point vector (not used in differential evolution in this case).

Because the generated objective function automatically updates the component values used in during the optimisation you do not need to set the optimisation result as the component values. They are still remaining from the optimisation algorithm.
