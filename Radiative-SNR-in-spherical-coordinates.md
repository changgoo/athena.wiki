I put the relevant problem file, input file, and analysis script in `snr` branch. 

Following commands will allow you clone the repository, compile, and run the simulation.

```
git clone git@github.com:changgoo/athena.git athena_sn
cd athena_sn
git checkout snr
./configure.py  --prob=sne --coord=spherical_polar
make clean
make all -j
cd bin
./athena -i ../inputs/athinput.sne_sph 
```

Check out jupyter notebook at `vis/python/snr.ipynb` for the basic visualization.

The key file to understand is the problem generator file. In this case, `pgen/sne.cpp`. This problem generator includes
* supernova energy injection (it is designed for multiple SNe, but you will use a single SN)
* cooling function and cooling solver
* unit definition
* history variables for SNR properties
* thermal conduction
* a toy model for heat diffusion

These are all described in the paper: https://ui.adsabs.harvard.edu/abs/2019MNRAS.490.1961E/abstract

For a generic description of the problem generator, see https://github.com/PrincetonUniversity/athena/wiki/Problem-Generators

Consult Athena Wiki for other details: https://github.com/PrincetonUniversity/athena/wiki