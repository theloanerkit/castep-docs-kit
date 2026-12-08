# Time Correlation Functions
Correlation functions give access to many useful properties from an MD simulation, include diffusion coefficients and velocity autocorrelation functions/vibrational density of states.

For an equilibrium system, the time correlation function of two properties $A$ and $B$ is
$$
\begin{equation}\tag{1}
C_{AB}(\tau) = \langle A(0)B(\tau)\rangle = \lim_{t\rightarrow\infty}\frac{1}{t}\int_0^{t-\tau}A(t')B(t'+\tau)\;\text{d}t'
\end{equation}
$$
This can be discretised to allow for computation from an MD trajectory, giving
$$
\begin{equation}\tag{2}
C_{AB}(\tau) = \frac{1}{t_{\text{max}}}\sum_{t_0=0}^{t_{\text{max}}}A(t_0)B(t_0+\tau)
\end{equation}
$$
where the correlation coefficient $C_{AB}$ is calculated for a given time delay $\tau$. Calculating this for all possible time delays (restricted by the total length of the simulation) gives the time correlation function of $A$ and $B$.

For small datasets, or where only one time delay $\tau$ is required, computing the correlation via equation 2 is often sufficient, however for long trajectories this method can become slow. In these cases, FFTs (Fast Fourier Transforms) provide a much quicker route to calculating the correlation function.
## Using FFTs


## Diffusion Coefficients

## Velocity Autocorrelation Functions
