# What is electromotive?

"electromotive" is the command line tools for the computational electromagnetics.
"electromotive" for obtaining the induced electromotive force of coils.

## Summary

When a magnetic material passes through the magnetic field, an electromotive force is generated in the coil.

"electromotive" simulates the induced electromotive force.

<img src="https://latex.codecogs.com/gif.latex?V&space;=&space;N&space;\frac{d\Phi}{dt}" />

<img src="https://latex.codecogs.com/gif.latex?V" /> is the induced electromotive.
<img src="https://latex.codecogs.com/gif.latex?N" /> is the number of coil turns.
<img src="https://latex.codecogs.com/gif.latex?dt" /> is the time increment.
<img src="https://latex.codecogs.com/gif.latex?d\Phi" /> is the magnetic flux of the interlinkage on the coil.

The meaning of the given formula is that the electromotive force can be obtained when the interlinkage magnetic field changes the time increment.

## How to use electromotive?

System requirements.
* Python 3.6 <=
* Newer Anaconda, numpy, scipy, numba

And, using system.
* Abaqus 2016 <=

And, you are CAE engineer, requirement.

"electromotive" is command line tools. It can output CSV and WAV.