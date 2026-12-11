# Setting Up A PIMD Simulation
PIMD (path integral molecular dynamics) is an extension on top of AIMD (*ab initio* molecular dynamics) where both the electrons and the nuclei are treated with quantum mechanics. It is assumed that the nuclei and electrons still operate on different timescales, allowing them to remain decoupled; and Feynman's path integral formalism of quantum mechanics[@feynman-path-integral] is used to model the nuclei.

## Is PIMD Necessary?
As PIMD simulations can be significantly more computationally expensive than AIMD simulations, it is worth making sure PIMD is required to capture the behaviour of the system. Quantum effects of nuclei have the most effect on light nuclei at low temperatures.

One way to determine whether PIMD will have a noticeable affect on any results or not is to run a small calculation and look at the delocalisation of the nuclei that CASTEP predicts in the form of the radius of gyration. For this test, use the smallest representative cell for your system, and the temperature and pressure you plan to use for your production calculations. Then choose a small number of path integral beads (4 or 8 should give enough of an idea) and run a PIMD simulation for 100 or so steps.

```
md_ensemble        : NVT      # use NPT if specifying a pressure
md_temperature     : 10 K     # use the relevant temperature for your system
md_use_pathint     : true
md_num_beads       : 4
md_pathint_staging : true
md_num_iter        : 100
```

Once this simulation has run, first check that it has reached approximately the correct pressure and temperature (it doesn't need to be fully equilibrated, just roughly). Then look in the `.castep` file for the block about the radius of gyration:
<!-- TODO write tutorial/docs on radius of gyration -->
```
   xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
   x  Element  Atom    RGY value                  RGY Eigenvector              x
   x          Number   (user units)              X          Y          Z       x
   x---------------------------------------------------------------------------x
   x   Si      1     0.00597058     0.22426350  -0.31187743   0.92327588 <-RGY x
   x   Si      1     0.01789700     0.00796168   0.94796247   0.31828253 <-RGY x
   x   Si      1     0.03527265    -0.97449602  -0.06402833   0.21507644 <-RGY x
   x   Si      2     0.01781037    -0.20611679  -0.33154752   0.92064766 <-RGY x
   x   Si      2     0.02858098     0.33866621   0.85853367   0.38500017 <-RGY x
   x   Si      2     0.04825682    -0.91805287   0.39114726  -0.06467426 <-RGY x
   xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```
The `RGY value` column in this block tells us how delocalised each nuclei is, along three orthogonal directions (in angstroms, unless specified otherwise in the `.param` file). In this case, the amount of delocalisation is somewhere between 0.01 $\mathring{A}$ and 0.05 $\mathring{A}$.

!!! warning
	This is likely **not** the actual delocalisation of the nuclei in the system, as we picked a small number of beads just to test the system. If you continue using PIMD for your simulations, you should run convergence tests for the number of beads to ensure you are sufficiently sampling the path integral ring.

Here, in a system of heavier elements at a higher temperature, the `RGY value` is consistently smaller *and* the covalent radius of the atoms is much larger. This suggests that any effects from the delocalisation of the nuclei will be much smaller, therefore using PIMD is unlikely to be necessary to accurately model the system.
```
   xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
   x  Element  Atom    RGY value                  RGY Eigenvector              x
   x          Number   (user units)              X          Y          Z       x
   x---------------------------------------------------------------------------x
   x   Mn      1     0.00314401     0.51891961   0.10397954   0.84847551 <-RGY x
   x   Mn      1     0.00375257    -0.82632970  -0.19311695   0.52904166 <-RGY x
   x   Mn      1     0.00884647     0.21886451  -0.97565060  -0.01429079 <-RGY x
   x   Mn      2     0.00077496     0.38759611  -0.37488364   0.84215884 <-RGY x
   x   Mn      2     0.00542023    -0.69495806   0.48138619   0.53413540 <-RGY x
   x   Mn      2     0.00647829    -0.60564226  -0.79229388  -0.07394499 <-RGY x
   x   Pt      1     0.00036698     0.60190505   0.79810620   0.02714420 <-RGY x
   x   Pt      1     0.00182571    -0.49040602   0.34259397   0.80133096 <-RGY x
   x   Pt      1     0.00634771     0.63024777  -0.49563683   0.59760512 <-RGY x
   x   Pt      2     0.00057747    -0.77719804   0.34806505   0.52422699 <-RGY x
   x   Pt      2     0.00190725     0.55314848   0.77505826   0.30546924 <-RGY x
   x   Pt      2     0.00884618     0.29998329  -0.52738545   0.79490541 <-RGY x
   xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```
