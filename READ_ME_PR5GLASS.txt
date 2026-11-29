Rinske Alkemade
r.m.alkemade@uu.nl

[1] Alkemade, Rinske M., Frank Smallenburg, and Laura Filion. "Improving the prediction of glassy dynamics by pinpointing the local cage."
*******************************
DATA
*******************************
This folder contains the data for the three different glass sytems: binary hard-sphere mixture (HS), the binary Kob-Andersen mixture (KA) and the binary harmonic mixture (harmonic).

For each system we have considered the following statepoints, see also Ref. [1]:

HS: 
	- Number of particles = 2000
	- Number of A particles = 600
	- Number of B particles = 1400
	- Sigma_A:sigma_B = 1:0.85
	- Packing fraction = 0.58

harmonic:
	- Number of particles = 2000
	- Number of A particles = 1000
	- Number of B particles = 1000
	- Sigma_A:sigma_B = 1:1.4
	- Density = 0.82/sigma_A^3
	- k_B T/epsilon = 0.0045 // with T temperature


KA: 
	- Number of particles = 2000
	- Number of A particles = 1600
	- Number of B particles = 400
	- Sigma_AA:sigma_AB:sigma_BB = 1 :0.80 : 0.88
	- epsilon_AA:epsilon_AB:epsilon_BB = 1 : 1.5 : 0.5 
	- Density = 1.203/sigma_A^3
	- k_B T/epsilon = 0.44// With T temperature


///Data 
Each system folder contains two datasets with each 50 folders (named 'run_...'). Each of these folders contains all the data associated with one configuration (i.e. in total there are a 100 configurations per glassy system). Note that the datasets are split such that one can easily use on for training and one for testing of the ML algorithms, but other than that there is no difference between them. 

Each 'run_...' folder contains the following files:
	- snap.sph /// Intial configuration snapshot
	- snap_quenched.sph /// Snapshot that contains the inherent state configuration (where the system is quenched using the FIRE algorithm, code can be found in CODES/code_FIRE)
	- snap_vor.sph /// Snapshot that contains cage state, i.e. the average position of particles in their cage (Obtained with a restricted MC algorithm, code can be found in CODES/code_Voronoi)
	- parameters.dat /// Structural parameters associated with the initial state (code can be found in CODES/code_BOPS )
	- parameters_quenched.dat /// Structural parameters associated with the inherent state (code can be found in CODES/code_BOPS )
	- parameters_vor.dat /// Structural parameters associated with the cage state (code can be found in CODES/code_BOPS )
	- meandistdata.dat /// Code that contains the propensity for all the particles. Each row is associated with a time step, while each collumn is associated with a particle. i.e. the intersection of row n and collumn m contain the propensity for particle m at times step n.
	- writetimes.dat contains the times for which we measured the propensity (i.e. propensities in row n in 'meandistdata.dat' are associated with the time in the nth row in the 'writetimes.dat' file). Note that time is measured in units of sqrt(m*\sigma_A^2/(k_B T)), with m the mass of a particle, sigma_A the diameter of the A particles, k_B the Boltzmann constant and T the temperature. 
		Note that the writetimes file might have more rows than the meandistdata.dat file, that means that we measured for a shorter time than the times in the 'writetimes.dat file' 

Finally the KA dataset contains one extra file, 'netforce_init.dat' that contains the absolute total force that each particle experiences at t=0. 

/// Data file structure

The .sph files that contain particle configurations are structured in the following wat

Number of particles N
xsize, ysize, zsize
particle_type x y z radius
....

Where xsize/ysize/zsize is the boxsize in respectively x, y and z direction, and particle type is 'a' or 'b' 

The structure of the parameter files is explained in detail in CODES/code_BOPS/READ_ME
