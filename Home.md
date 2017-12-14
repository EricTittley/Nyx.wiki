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
