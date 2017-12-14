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

Set the viscosity parameters `eta` (shear) and `zeta` (bulk) and rebuild.
1. Edit `Nyx/Source/HydroFortran/Nyx_advection_3d.f90`
2. Search for `zeta  =` (around line 1239).
3. Set the values of `eta` and `zeta` appropriately.
4. Rebuild (`cd /Nyx/Exec/Cosmological; make`)

The viscosity parameters should be made into input parameters.  This is on the TODO list.

( the rest is a skeleton to be filled in )

In a separate directory, put `Cosmology.in` and `inputs` files.  The ICs are `InitialGasGrid` and `InitialParticles.bin`. The first is a directory (don't ask me why. It's a AMReX thing.). The particles are in a single file. I used symbolic links.

