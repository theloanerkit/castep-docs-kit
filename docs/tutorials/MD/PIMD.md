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
