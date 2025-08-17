[[logo.png]]

_**TriadChords**_ is an open source package for the computation of quantities related to individual, pairs, and triplets of triad chords. This source code was first developed in the Interactive Data Language around 2009 in an informal and unfunded collaboration with Norman Cook (Kansai University); the code was converted to this Fortran 2018 version in August of 2025.

The side bar includes instructions for configuring the code once it has been compiled, as well as detailed instructions and examples for each of the three currently available programs:

1. _**Triad**_: lists the values of dissonance, tensioon, modality, and instability for all the major, minor, augmented, diminished, and suspended-4th triad chords as well as their inversions.
2. _**TriadPlots**_: produces color maps of the same quantities as a function of the lower and upper interval of the triad chord.
3. _**TriadProgression**_: produces sonority profiles for a two-chord progression (.eps format) or color maps for a three-chord progression.

One notable difference between this package and plots available in the literature is that the maps make use of a hexagonal grid to represent the various quantities.  Doing so highlights an intrinsic symmetry that apparently has not been reported before... The image below shows this relation between the chords as well as which steps need to be taken to resolve say, a diminished chord into either a major or a minor chord (including the setting of these chords).

![Hexagonal arrangement of the basic triad chords.](images/hexagonal.png)





