# Hybrid variational–perturbational interaction-energy decomposition

EDS combines a variational HF interaction-energy partition with correlation
contributions identified through intermolecular perturbation theory. This wiki
describes the maintained GAMESS integration, its public helpers and examples.

- [Theory](Theory): HF, MP2, many-body definitions, SCS and RI.
- [Tutorial](Tutorial): a water-dimer calculation and table extraction.
- [User manual](Manual): inputs, controls, environment conventions and validation.
- [Installation and patch access](Installation): prerequisites, patching and compilation.
- [References](References): method papers and selected applications.

## Patch availability

The integration patch for **GAMESS US 15 JUL 2024 R2 Patch 1** is available on
request from [Robert W. Góra](mailto:robert.gora@pwr.edu.pl) to users holding a
valid GAMESS licence. Obtain the matching source separately through the
[official GAMESS registration process](https://www.msg.chem.iastate.edu/GAMESS/download/register/).
The patch requires that source; a binary installation is insufficient. Specify
whether the SCS/RI update is needed when requesting the patch.

Public release is pending a response from the GAMESS maintainers. GAMESS source
and the integration patch are not distributed in this public project. See the
[installation guide](Installation) for applying a received patch and rebuilding.

The [public repository](https://github.com/rgora/HVPT-EDS) contains the helpers,
illustrative examples and a versioned copy of this documentation. The historical
wiki versions remain available through page history.

## Finite-field properties

[FF.py](https://github.com/rgora/FF.py) generates separate field jobs and
aggregates energies/dipoles for numerical derivatives, including interaction-induced
properties. See the [workflow](Tutorial#independent-finite-field-calculations-with-ffpy)
and [FF.py theory](https://github.com/rgora/FF.py/blob/master/Theory.md) for formulas
and current implementation limitations.
