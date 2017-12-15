# Nyx-ERT: Nyx fork maintained by Eric Tittley #

## Primary Goal #
Complement work done with Enzo.

## Secondary Goal #
Use hydrodynamic codes to approximate dark matter as a fluid.

See https://bitbucket.org/eric_tittley/enzo-sidm

## Installation #

### Download #

Download AMReX

`git clone https://github.com/AMReX-Codes/amrex.git`

Download Eric Tittley's fork of Nyx

`git clone https://github.com/EricTittley/Nyx.git`

Switch Nyx branch to Viscosity

`cd Nyx`

`git checkout Viscosity`

### Build #
`cd Exec/Cosmological`

`make`

If the build fails, examine where it failed and edit `Make.defs` appropriately. There is a link to is called `EDIT_Make.defs`.

## Usage #
### Set the viscosity parameters #
Set the viscosity parameters `eta` (shear) and `zeta` (bulk) and rebuild.
1. Edit `Nyx/Source/HydroFortran/Nyx_advection_3d.f90`
2. Search for `zeta  =` (around line 1239).
3. Set the values of `eta` and `zeta` appropriately.
4. Rebuild (`cd /Nyx/Exec/Cosmological; make`)

The viscosity parameters should be made into input parameters.  This is on the TODO list.

### Prepare the run directory #
In a **separate** directory, get `Cosmology.in`, `inputs`, and the IC files.

`wget http://www.roe.ac.uk/~ert/DataFiles/Nyx/ICs/Cosmological/064Mpc/OmegaB=OmegaM/0128.tar.bz2`

`tar xjf 0128.tar.bz2`

The ICs are `InitialGasGrid` and `InitialParticles.bin`. The first is a directory (don't ask me why. It's a AMReX thing.).

You should be able to guess from the directory tree that the volume is (64 Mpc)^3 divided into 128^3 grid cells. The cosmology is to model DM as a fluid, which is done by making all the matter be a fluid. Hence, what is normally gas (baryons) is gas+DM so "\Omega_B" is actually "\Omega_M".  Otherwise, the cosmology is bog standard \Lambda CDM with h=0.7 and \Omega_m = 0.28.

### Run #

Copy the executable into your run directory.

`mv /path/to/Nyx/Exec/Cosmological/Nyx3d.gnu.OMP.ex .`

Your executable name may differ from `Nyx3d.gnu.OMP.ex` depending on parameters set during the build process.  It will be of the form `Nyx3d.*.ex`.

Run Nyx.

`./Nyx3d.gnu.OMP.ex inputs`
