# P6 - Adaptive Monte Carlo Laser Localization (AMCL)

![Initialized Particles Image](recursos/particulas.png)

In this practice, I implemented the **Adaptive Monte Carlo Localization (AMCL)** algorithm to estimate a robot's pose within a known domestic map using laser sensor data and odometry. The algorithm employs a dynamic particle filter to maintain multiple pose hypotheses, iteratively refining them based on probabilistic sensor observations and incremental motion model predictions.

This system enables the robot to localize reliably in a simulated environment while dynamically adapting the number of particles to balance accuracy and computational cost. Notable features include free-space initialization, relative odometry propagation with noise, Gaussian-based laser observation likelihood, automatic recovery from particle degeneration, and continuous pose estimation.

## Implementation
For the implementation, I followed these steps:

### Particle Initialization:
Particles are randomly generated **only in free cells** (`FREE_VALUE = 255`) of the occupancy grid map to avoid placing hypotheses on obstacles. Their map coordinates are then transformed into the world coordinate system using `WebGUI.mapToPose`.

### Laser Data Processing:
- **Real Laser**: Real laser measurements are read using `HAL.getLaserData()`, cleaned of `inf`/`nan` values and clipped to `MAX_LASER_DISTANCE`, and subsampled to match `LASER_NUM_BEAMS`.
- **Virtual Laser**: Virtual laser beams are generated for each particle using ray tracing with a bounds-checked Digital Differential Analyzer **(DDA)** algorithm.

### Prediction Step (Probabilistic Motion Model):
Particles are propagated using the robot's incremental odometry (`HAL.getOdom`) decomposed into relative motion components: **$\Delta\text{rot}_1$, $\Delta\text{trans}$, and $\Delta\text{rot}_2$**. Gaussian noise is added to each component so that every particle moves according to its own heading rather than global odometry deltas.

### Weight Calculation (Probabilistic Observation Model):
Each particle's weight is computed by comparing its theoretical laser measurements (via ray tracing) with the real laser readings using a **Gaussian likelihood function based on the Mean Squared Error (MSE)**:
$$w_i = \exp\left(-\frac{\text{MSE}}{2\sigma^2}\right)$$
Particles outside the map bounds or located on obstacle cells are assigned a weight of `0.0`.

### Degeneration Detection & Recovery:
In each iteration, the algorithm monitors the mean weight (`mean_weight`) and the effective sample size ($N_{\text{eff}} = 1 / \sum \hat{w}_i^2$). If the population degenerates or loses track of the robot, particles are automatically reinitialized across free areas of the map at `MAX_PARTICLES`.

### Adaptive Population & Resampling (AMCL):
The population size dynamically scales between `MIN_PARTICLES` (**80**) and `MAX_PARTICLES` (**600**) based on the spatial spread of the cloud and the mean particle weight. When the robot is well localized, the particle count drops to save computation; when uncertainty increases, more particles are allocated. Particles are then redistributed using the **roulette wheel method** with a small amount of jitter to prevent sample collapse.

### Pose Estimation:
At every iteration, the robot's estimated pose $(x, y, \text{yaw})$ is computed as the weighted average of the particle population (using `sin` and `cos` for the yaw angle to avoid wrap-around issues) and printed clearly alongside the active particle count and mean weight.

## Iterative Development and Progress

The final AMCL implementation evolved through several iterations to solve practical issues observed during simulation:

1. **From Fixed MCL to Proper Probabilistic Weighting:**  
   In the initial version, particle weights were computed from the signed mean difference (`np.mean(laser_real - laser_theoretical)`), which caused positive and negative errors to cancel out and penalized particles with negative mean differences. Replacing this with an **MSE-based Gaussian model** made weight evaluation symmetric, smooth, and much more reliable.

2. **Relative Motion Model & Map Safety:**  
   The first prediction step added raw global deltas (`dx`, `dy`, `dyaw`) directly to every particle, which only worked when particles shared the odometry frame's orientation. Upgrading to the relative **($\Delta\text{rot}_1, \Delta\text{trans}, \Delta\text{rot}_2$)** model, filtering initial particles to free cells only, and adding bounds checking in `virtual_laser_beam` eliminated invalid movements and out-of-bounds crashes.

3. **Tuning Degeneration Thresholds & Adaptive Recovery:**  
   After adding automatic reset and dynamic population sizing, the initial thresholds (`LASER_SIGMA = 0.6` and `NEFF_RATIO_THRESHOLD = 0.2`) proved too strict during global localization, causing repeated false resets before the cloud could converge. Widening `LASER_SIGMA`, relaxing `NEFF_RATIO_THRESHOLD`, and lowering `MIN_MEAN_WEIGHT_THRESHOLD` allowed the filter to converge smoothly, drop from **600** to around **140–190 particles** once localized, and keep tracking the robot accurately.

## Demonstration
Here, the algorithm initializes with **600 particles** (`MAX_PARTICLES`), dynamically adapts down to a minimum of **80 particles** (`MIN_PARTICLES`), and uses **12 laser beams** for ray tracing and pose estimation.

<video width="600" controls>
  <source src="recursos/video-P5.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

<style>
  body {
    background-color: #121212; /* Fondo oscuro */
    color: #E0E0E0; /* Texto claro */
  }

  h1, h2, h3 {
    color: #BB86FC; /* Púrpura para encabezados */
  }

  a {
    color: #03DAC6; /* Verde azulado para enlaces */
  }

  video {
    border: 2px solid #BB86FC; /* Borde púrpura alrededor del video */
  }
</style>
