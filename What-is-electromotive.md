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
<img src="https://latex.codecogs.com/gif.latex?d\Phi" /> is the magnetic flux of the inter-linkage on the coil.

The meaning of the given formula is that the electromotive force can be obtained when the inter-linkage magnetic field changes the time increment.

## What is electromotive useful for?

Our research purpose is to investigate the acoustic characteristics of rhodes pianos and electric guitars.
We have developed this program to simulate a magnetic pickup.

[![IMAGE ALT TEXT HERE](http://img.youtube.com/vi/Gx9OkBIjx-E/0.jpg)](http://www.youtube.com/watch?v=Gx9OkBIjx-E)

Many solutions have been published that can calculate induced electromotive force.
Our solution uses the finite element analysis to calculate the induced electromotive force of the solenoid coil.

This calculation method is unique.
Our method calculates the inter-linkage magnetic field directly.
Our method is characterized by being able to calculate faster than usual.

## How to use electromotive?

System requirements.
* Python 3.6 <=
* Newer Anaconda, numpy, scipy, numba

And, using system.
* Abaqus 2016 <=

And, you are CAE engineer (optional).

"electromotive" is command line tools. It can output CSV and WAV.

```
python electromotive.py [options] [config json file]
```

See help `python electromotive.py -h`.

### Inputs

* Configuration JSON File
* Abaqus .inp file
* Abaqus .rpt file
* ("electromotive" converts .rpt to original binary file)

### Outputs

Calculate the induced electromotive force of each coil.

* .csv file
* .wav file
