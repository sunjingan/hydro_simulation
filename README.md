# hydro_simulation

This repository collects code for relativistic heavy-ion hydrodynamic
simulations.

## Included Packages

- `iEBE-MUSIC/`: event-by-event simulation framework. Its workflow generates
  per-event job folders, prepares initial conditions, runs optional KoMPoST
  pre-equilibrium evolution, runs MUSIC hydrodynamics, performs particlization
  with iSS, optionally runs UrQMD, analyzes final hadrons, and stores event
  outputs in HDF5.
- `trento3d-2.0/`: TRENTo-3D initial-condition generator. It can produce 3D
  initial energy-density profiles as text directories or HDF5 files with event
  metadata such as impact parameter, participant count, and multiplicity.

## Current Integration Notes

iEBE-MUSIC currently recognizes `IPGlasma`, `IPGlasma+KoMPoST`, and
`3DMCGlauber_*` initial-condition modes in `generate_jobs.py` and
`codes/hydro_plus_UrQMD_driver.py`. MUSIC input selection is tied to those
initial profile types in the iEBE-MUSIC parameter dictionaries.

Connecting `trento3d-2.0` to the full hydro chain will require adding a new
initial-condition mode, generating or converting TRENTo-3D output into the
format expected by MUSIC, and wiring that mode through job generation, event
folder preparation, and result archival.
