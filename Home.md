## Hybrid Variational–Perturbational Interaction Energy Decomposition Scheme ##

The hybrid variational–perturbational interaction energy decomposition scheme (VP-EDS) was proposed independently by Gutowski et al.[1] and Sokalski et al.[2] in the late 1980s. Historically the first quantum chemical theory of intermolecular interactions which dates back to 1930s was due to London et al. and was based on the standard Rayleigh–Schrodinger perturbation expansion [3]. Even though its modern reformulation, namely the symmetry–adapted perturbation theory (SAPT) is nowadays probably the most advanced, elegant and successful approach in this field [3-4], the HVP–EDS scheme outlined below may still provide in certain cases a plausible alternative. Particularly in the case of extended systems, since due to its present implementation interfaced with the GAMESS software package [5] and taking advantage of the direct SCF approach and multi-core architecture.

Below is a short outline of the underlying theoretical framework. There is also a Tutorial how to prepare and run the calculations.

### Partitioning of the interaction energy of a dimer ###

The total interaction energy of a dimer, calculated by a supermolecular approach using the second–order Møller–Plesset perturbation theory (MP2), is partitioned into the Hartree–Fock (HF) and the electron correlation interaction energy components [1-4,6-11]:

$$\Delta E^{\rm MP2} = \Delta E^{\rm HF} + \Delta E_{\rm corr}^{\rm MP2}.$$

The HF term can be partitioned into the Heitler--London (HL) and the
delocalization energy components. The former
involves the electrostatic interactions of unperturbed monomer charge
densities, $\epsilon_{\rm el}^{\rm (10)}$, as well as the associated exchange
repulsion $\Delta E_{\rm ex}^{\rm HL}$ and can be calculated after Lowdin
as a difference between the expectation value of
the Hamiltonian, defined as a sum of the free--monomer Hamiltonians
$H_i$ and $H_j$ and the intermolecular perturbation
$V_{ij}$, for the wavefunction given as an antysymmetrized Hartree
product of monomers' wavefunctions and the sum of monomer energies:

$$\Delta E^{\rm HL} = N_{ij}^{\rm HL}\left\langle A\Psi_i\Psi_j\right\rvert H_i + H_j + V_{ij} \left\lvert A\Psi_i\Psi_j\right\rangle - E_i^{\rm HF} - E_j^{\rm HF}$$

where $N_{ij}^{\rm HL}$ is the normalization constant.
The delocalization term is estimated as a difference between the HF and the HL
interaction energies

$$\Delta E^{\rm HF} = \Delta E^{\rm HL} + \Delta E_{\rm DEL}^{\rm HF}$$

and encompasses the induction and the associated exchange
effects due to the Pauli exclusion principle: 

$$\Delta E^{\rm HF} = \epsilon_{\rm el}^{\rm (10)} + \Delta E_{\rm ex}^{\rm HL} + \Delta E^{\rm HF}_{\rm del}$$

The second order electron correlation term ($\Delta E_{\rm corr}^{\rm MP2}$) includes the second order dispersion interaction ($\epsilon_{\rm disp}^{\rm (20)}$) as well as the electron correlation correction to the first order
electrostatic interaction ($\epsilon_{\rm el,r}^{\rm (12)}$) and the remaining electron correlation effects ($\Delta E_{\rm ex}^{\rm (2)}$). The latter term accounts mainly for the uncorrelated exchange--dispersion and electron
correlation corrections to the Hartree--Fock exchange repulsion:

$$\Delta E_{\rm corr}^{\rm MP2} = \epsilon_{\rm el,r}^{\rm (12)} + \epsilon_{\rm disp}^{\rm (20)} + \Delta E_{\rm ex}^{\rm (2)}$$
 
The $\epsilon_{\rm el}^{\rm (10)}$ and the $\epsilon_{\rm disp}^{\rm (20)}$
terms are obtained in the standard polarization perturbation
theory, whereas the $\epsilon_{\rm el,r}^{\rm (12)}$
term is calculated using the formula proposed by Moszyński {\it et
al.} [8]. The indices in parenthesis denote perturbation
orders in intermolecular interaction operator and intramonomer correlation
operator respectively.
In order to account for higher--order electron correlation effects, this scheme
can be extended to higher orders of perturbation theory. However, it is
often augmented instead with the supermolecular electron correlation
corrections estimated using the Coupled--Clusters (CC) approach with singles,
doubles, and noniterative triples i.e. $\Delta E_{\rm corr}^{\rm CCSD}$
and $\Delta E_{\rm corr}^{\rm CCSD(T)}$.

### Partitioning of the interaction energy of many body complexes ###

The above scheme can be generalized also to many body systems [9-12]. In the supermolecular approach the total
interaction energy of an $n$--fragment system can be partitioned into
$2,3,\ldots,n$ body components as follows:

$$\Delta E(12\ldots n) = E(12\ldots n) - \sum_{i=1}^{n} E(i) = \sum_{i=1}^{n-1}\sum_{j>i}^{n} \Delta^2 E(ij) + \sum_{i=1}^{n-2}\sum_{j>i}^{n-1}\sum_{k>j}^{n} \Delta^3 E(ijk) + \ldots + \Delta^n E(12\ldots n).$$

In the above equation $E(i)$, $E(ij)$, $E(ijk)$ denote a given energy of
monomer $i$, dimer $ij$ and trimer $ijk$, respectively. The individual 2- and
3--body contributions are given by:

$$\Delta^2 E(12)  = E(12) - \sum_{i=1}^2 E(i)$$

$$\Delta^3 E(123) = E(123) - \sum_{i=1}^3 E(i) - \sum_{i=1}^2\sum_{j>i}^3 \Delta^2 E(ij).$$

Taking into account that both the electrostatic components and the second
order dispersion energy are pairwise additive the total MP2 interaction
energy, of a complex can be partitioned as follows:

$$\Delta E^{\rm MP2} = \sum_{i=2}^{n}\Delta^i E^{\rm HF} + \sum_{i=2}^{n}\Delta^i E^{\rm MP2}_{\rm corr} = \epsilon_{\rm el}^{(10)} + \sum_{i=2}^{n}\Delta^i E_{\rm ex}^{\rm HL} + \sum_{i=2}^{n}\Delta^i E_{\rm del}^{\rm HF} + \epsilon_{\rm el,r}^{(12)} + \epsilon_{\rm disp}^{(20)} + \sum_{i=2}^{n}\Delta^i E_{\rm ex}^{(2)}$$

In all necessary calculations the complex centered basis set is consistently
used and, therefore, the results are basis set superposition error free due to
the full counterpoise correction [13]. In the case of
many body complexes this procedure is equivalent to the site--site function
counterpoise method.

## References ##

[1] Gutowski, M., Duijneveldt, F.V., Chalasiński, G., Piela, L.: Proper correction for the basis set superposition error in SCF calculations of intermolecular interactions. Mol. Phys. 61, 233–247 (1987)

[2] Sokalski, W.A., Roszak, S., Pecul, K.: An efficient procedure for decomposition of the SCF interaction energy into components with reduced basis set dependence. Chem. Phys. Lett. 153, 153–159 (1988)

[3] Jeziorski, B., Moszyński, R., Szalewicz, K.: Perturbation Theory Approach to Intermolecular Potential Energy Surfaces of van der Waals Complexes. Chem. Rev. 94, 1887–1930 (1994)

[4] Moszyński, R.: Theory of Intermolecular Forces: An Introductory Account. In: Sokalski, W.A. (ed.) Molecular Materials with Specific Interactions - Modeling and Design, pp. 1–152. Springer (2007)

[5] Schmidt, M.W., Baldridge, K.K., Boatz, J.A., Elbert, S.T., Gordon, M.S., Jensen, J.H., Koseki, S., Matsunaga, N., Nguyen, K.A., Su, S., Windus, T.L., Dupuis, M., Montgomery, J.A.: General atomic and molecular electronic structure system. J. Comput. Chem. 14, 1347–1363 (1993)

[6] Chalasiński, G., Szczęsniak, M.M.: On the connection between the super-molecular Møller–Plesset treatment of the interaction energy and the perturbation theory of intermolecular forces. Mol. Phys. 63, 205–224 (1988)

[7] Cybulski, S.M., Chalasiński, G., Moszyński, R.: On decomposition of second-order Møller–Plesset supermolecular interaction energy and basis set effects. J. Chem. Phys. 92, 4357–4363 (1990)

[8] R. Moszyński and S. Rybak and S. Cybulski and G. Chalasiński: Correlation correction to the Hartree-Fock electrostatic energy including orbital relaxation. Chem. Phys. Lett. 166, 609–614 (1990)

[9] Góra, R.W., Bartkowiak, W., Roszak, S., Leszczynski, J.: A new theoretical insight into the nature of intermolecular interactions in the molecular crystal of urea. J. Chem. Phys. 117, 1031–1039 (2002)

[10] Góra, R.W., Sokalski, W.A., Leszczynski, J., Pett, V.B.: The Nature of Interactions in the Ionic Crystal of 3-Pentenenitrile, 2-Nitro-5-oxo, Ion(-1), Sodium. J. Phys. Chem. B 109, 2027–2033 (2005)

[11] Góra, R.W., Bartkowiak, W., Roszak, S., Leszczynski, J.: Intermolecular interactions in solution: Elucidating the influence of the solvent. J. Chem. Phys. 120, 2802–2813 (2004)

[12] Chalasiński, G., Szczęśniak, M.M.: Origins of Structure and Energetics of van der Waals Clusters from ab Initio Calculations. Chem. Rev. 94, 1723– 1765 (1994)

[13] Boys, S.F., Bernardi, F.: The calculation of small molecular interactions by the differences of separate total energies. Some procedures with reduced errors. Mol. Phys. 19, 553–566 (1970)