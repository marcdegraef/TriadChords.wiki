# Triad #

This is the most basic program in this package.  It will read the **TriadConfig.txt** file and produce a list of values for the basic triad chords that have the f1 value from the configuration file as their root tone.  The program computes the *Dissonance*, *Tension*, *Modality*, and *Instability* of the major, minor, augmented, diminished, and suspended-4th triad chords in each of the three settings (root and 2 inversions).  The computations are performed based on the parameter settings in the configuration file.

#Example#
As an example, let's use the following configuration parameters:

```fortran
 &TriadConfig
 num_partials = 6,
 timbre_type = 1,
 base = 0.88D0,
 f1 = 261.63D0,
 sourcepath = '/home/some/path',
 /
```                     

Note that the frequenccy of 261.63 Hz corresponds to the note C4, so all the chords in this computation have this as the first note in the root setting.  The output of the program is as follows:

```fortran
 Program Name       : Triad.f90
 Program Descriptor : Simple program to compute dissonance, tension, and modality for a single triad chord

 Number of partials   :  7
 Timbre type base^n with base = 0.880
 Timbre values = 1.000  0.880  0.774  0.681  0.600  0.528  0.464  0.409 
 Partial values = 0.000 12.000 19.020 24.000 27.863 31.020 33.688 36.000 

 Major Chords
 ------------

                R        1        2
 Dissonance  :   0.504    0.542    0.502 
 Tension     :   0.454    0.538    0.597 
 Instability :   0.598    0.653    0.626 
 Modality    :   5.581    4.651    6.094 

 Minor Chords
 ------------

                R        1        2
 Dissonance  :   0.504    0.502    0.542 
 Tension     :   0.745    0.705    0.664 
 Instability :   0.658    0.648    0.679 
 Modality    :  -5.844   -4.250   -4.532 

 Augmented Chords
 ----------------

                R        1        2
 Dissonance  :   0.584    0.584    0.584 
 Tension     :   2.049    2.049    2.049 
 Instability :   1.008    1.008    1.008 
 Modality    :   2.546    2.546    2.546 

 Diminished Chords
 -----------------

                R        1        2
 Dissonance  :   0.595    0.567    0.567 
 Tension     :   1.101    0.930    0.997 
 Instability :   0.823    0.759    0.773 
 Modality    :   1.319    0.428   -1.416 

 Suspended 4th Chords
 --------------------

                R        1        2
 Dissonance  :   0.568    0.568    0.506 
 Tension     :   0.965    1.054    1.033 
 Instability :   0.768    0.786    0.719 
 Modality    :   0.471    0.030   -0.062 
```

Note that, in equal temperament tuning, all intervals have equal length, so that the results produced by this program are identical for all values of the fundamental frequency.  The present version of the code does not (yet) allow for other interval structures.