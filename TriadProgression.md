##TriadProgression##

This the most advanced program of this package since it can compute both two-chord and three-chord triad progression profiles and maps, respectively.  The program should be called with the -t option, which places a *TriadProgression.template* file in the current folder.  Rename the file so that it has extension .nml and edit the following contents:

```fortran
 &TriadProgression
! semitone increments for triad chord 1
 triad1 = 0 4 7,
! chord 2
 triad2 = 0 3 7, 
! chord 3; if set to 0 0 0, then the program will generate a 2D plot (postscript) of the two-chord progression,
! with the first chord fixed and the second one sliding from 2 octaves below to 2 octaves above the 
! fixed chord.  If triad3 is not equal to 0 0 0, then a three-chord progression will be computed, in 
! which case the output will be in the form of tiff/bmp color maps.
 triad3 = 0 0 0,
! output file name (used for debugging purposes only)
 outname = 'undefined',
!
!#######
!####### parameters for three-chord progression
!#######
!
 ! number of pixels per interval 
 scale = 40,
! range of plot along horizontal axis (in units of intervals)
 interval_range = 24,
! back ground color outside of hexagon ('b'=black, 'w'=white)
 bg = 'w',
! perform background subtraction with 3rd order polynomial fit ? ('y', 'n')
 bgsubtract = 'y',
! three-chord dissonance color map (tiff/bmp)
 dissonance_file = 'undefined',
! three-chord tension color map (tiff/bmp)
 tension_file = 'undefined',
!
!#######
!####### parameters for two-chord progression
!#######
!
! two-chord sonority plot (.eps)
 sonority_file = 'undefined',
 /
```

The first three entries in this file represent the triad chord interval structures for the first (*triad1*), second (*triad2*), and (optionally) the third (*triad3*) chord.  Each triad is labeled by integers that represent the note numbers on the chromatic scale.  A major chord starting with the funamental frequency f1 is thus represented by the triplet (0, 4, 7), a minor chord by (0, 3, 7), and so on.  If only the first two triads are defined, and *triad3* is kept at the default values of (0, 0, 0), then the program will compute a two-chord progression plot which will be exported as an .eps file (encapsulated PostScript).  If *triad3* is set to a chord, then the program will generate three-chord progression maps on a hexagonal grid; those are exported as .tiff files.

The *outname* parameter is not really needed and is only used for debugging purposes.

The remaining parameters are specialized for either two-chord or three-chord progressions.  For the two-chord progression, all that is required is the name of the output .eps file using the *sonority_file* parameter.  This file can subsequetly be converted into .pdf format by meaans of (for instance) the ps2pdf progran in the GhostScript package.

The parameters for the three-chord progression define the numver of pixels per interval (*scale*) in the hexagonal representation; the number of intervals along the horizontal axis (*interval_range*); the background color for the segments outside of the hexagonal plot (*bg*); an option to perform a background subtraction using a degree 3 polynomial fit (*bgsubtract*); and the names of the output tiff files for dissonance (*dissonance_file*) and tension (*tension_file*) plots. 

#Example for a Two-Chord Progression#
to be added 

#Example for a Three-Chord Progression#
to be added

