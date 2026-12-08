---
permalink: /research/
title: "Research"
---

Since Summer 2025 I have been working with Prof. Benjamin Levine's theoretical
chemistry group to study the response of molecular electronic structure to
strong laser fields using novel ab initio quantum chemistry methods. All work
was done with [TeraChem](https://doi.org/10.1002/wcms.1494), a package for
implementing GPU-accelerated electronic structure calculations, and run on GPUs
provided by the [SeaWulf](https://rci.stonybrook.edu/hpc/clusters/seawulf)
high-performance computing cluster.

Most recently I have worked with an extension to time-dependent density
functional theory (TDDFT), developed by Thomas Knoll of our group, [real-time
Tamm-Dancoff approximation (RT-TDA)](https://doi.org/10.1021/acs.jctc.6c00129).
RT-TDA was developed to address pathologies of (adiabatic) TDDFT descriptions
of nonperturbative dynamics, by propagating linear-response TDDFT amplitudes in
a many-electron basis. I have been using RT-TDA to simulate field-driven
dynamics among the excited states of molecules, in order to benchmark how well
the method captures dynamic Stark effects. 

We have two goals for using RT-TDA to study dynamic Stark effects. One is to
help interpret an ongoing experiment in [Thomas
Weinacht](https://ultrafast.physics.sunysb.edu)'s ultrafast spectroscopy lab,
attempting to use the dynamic Stark effect to manipulate coherence among
excited states of benzene. The other is to quantify the Stark effect in the
fluorescent dye Rhodamine B, attempting to reproduce the intensity response
observed by [Becker et al. (1988)](https://link.aps.org/doi/10.1103/PhysRevLett.60.2462)
and interpret it in terms of interference by off-resonant states.

I have also worked with an extension to time-dependent configuration
interaction (TDCI), where the electronic wave function is expanded in a basis
of light-dressed determinants, previously developed by our group as [Floquet
TDCI](https://doi.org/10.1021/acs.jctc.1c01009). I used this Floquet TDCI to
study multiphoton absorption of thiophene, following our group's [previous
work](https://doi.org/10.1063/5.0270682) interpreting the long-lived electronic
coherences observed after multiphoton excitation of the molecule.


From 2022 to 2023 I worked with Prof. Riccardo Penco to study limitations of
the [classical double copy](https://doi.org/10.1007/JHEP04(2018)028). We
studied a particular matter distribution corresponding to the far field limit
of a monopole configuration of the global O(3) scalar field theory, and found
that despite its nontrivial matter content it corresponds to a trivial
background with no electromagnetic field content.  This led us to study the
general behavior of the double copy with respect to pure gauge fields and flat
spacetimes. But work had to be cut short as I left Carnegie Mellon University.
This work was done with the help of the [Exterior Differential Calculus (EDC) and
Riemannian Geometry & Tensor Calculus (RGTC) packages for
Mathematica](https://inp.demokritos.gr/tools/mathematica-toolbox-for-gr/).

In 2021 I worked in Prof. [Diana
Parno](https://www.cmu.edu/physics/people/faculty/parno.html)'s neutrino physics group in
collaboration with the COHERENT experiment. I upgraded a simulation of SNS
operation to support processing radioactivity events. Using this modified
simulation I studied the contribution of radioactive decay chains to neutrino
production in the facility at energy scales relevant for CEvNS studies. I
presented a poster at the 2021 Fall Meeting of the APS Division for Nuclear
Physics; it can be downloaded [here](/files/pdf/ParnoPoster.pdf).
This work was done using [Geant4](https://geant4.web.cern.ch/) for simulation and [ROOT](https://www.root.cern/) for data analysis.
