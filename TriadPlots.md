# TriadPlots #

This program generates a plot of the dissonance, tension, modality, and instability of all single triad chords represented on a hexagonal grid.  The program output is in the form of .tiff images, and the input uses the fortran 2018 name list mechanism. The template .nml file can be generated using the -t command line option; rename the file with the .nml extension and edit the contents:

```fortran
 &TriadPlots
! output file for modality plot (tiff)
 modality_file = 'undefined',
! output file for dissonance plot (tiff)
 dissonance_file = 'undefined',
! output file for tension plot (tiff)
 tension_file = 'undefined',
! output file for instability plot (tiff)
 instability_file = 'undefined',
! data output file (for debugging purposes only)
 data_file = 'undefined',
! number of pixels per interval
 scale = 40,
! range of plot along horizontal axis (in units of intervals)
 interval_range = 24,
! weight factor for tension in the instability calculation 
 delta = 0.2D0,
 /

```

Using the global parameters set in the *TriadConfig.txt* file, this program generates four .tiff files for the modality, dissonance, tension, and instability plots.  The size of the plots is determined by the *scale* and *interval_range* parameters: *scale* sets the number of pixels per interval, and *interval_range* represents the number of intervals on the horizontal axis of the plots. The product of the two is the number of image pixels along the horizontal direction. Finally, the parameter *delta* allows the user to override the default value of *0.2* that is hard-coded in the source code. 

# Example #

Since the program uses the equal-temperament tuning with equal semitone steps or intervals, the plots do not depend on the fundamental frequency at all, so *f1* can be set to any value in the *TriadConfig.txt* file.  The only parameters that affect the appearance of the plots are the number of partials used (*num_partials*), and the timbre type and parameters.  Using the default values for all parameters except for *delta* which was set to 0.5, one can generate the following plots (top row left: dissonance; top-row right: tension; bottom row left: modality; botton row right: instability):

![Output of the TriadPlots program for the default parameter settings.](images/chordplots.jpeg)

The grid lines are one interval apart.