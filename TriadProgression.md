# TriadProgression #

This the most advanced program of this package since it can compute both two-chord and three-chord triad progression profiles and maps, respectively.  The program should be called with the -t option, which places a *TriadProgression.template* file in the current folder.  Rename the file so that it has extension .nml and edit the following content:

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

The remaining parameters are specialized for either two-chord or three-chord progressions.  For the two-chord progression, all that is required is the name of the output .eps file using the *sonority_file* parameter.  This file can subsequently be converted into .pdf format by means of (for instance) the ps2pdf program in the GhostScript package.

The parameters for the three-chord progression define the number of pixels per interval (*scale*) in the hexagonal representation; the number of intervals along the horizontal axis (*interval_range*); the background color for the segments outside of the hexagonal plot (*bg*); an option to perform a background subtraction using a degree 3 polynomial fit (*bgsubtract*); and the names of the output tiff files for dissonance (*dissonance_file*) and tension (*tension_file*) plots. 

# Example for a Two-Chord Progression #

Consider a sequence of two major chords, i.e., *triad1* = (0, 4, 7) and *triad2* = (0,4,7).  We use 7 upper partials and the $0.88^n$ timbre type (type 1). Setting the *sonority_file* parameter to *major-major.eps*, and running the program produces the .eps file which was then converted to major-major.pdf using the GhostScript ps2pdf utility program.  The image below is a screen shot of this program output.

![Output of the TriadProgression program for two consecutive major chords.](images/major-major.jpeg)

The fixed chord is C-major, and the second (sliding) major chord starts two octaves below the fixed chord and slides continuously to two octaves above the fixed chord.  The plot shows sonority curves from 1 partial (yellow) to the maximum number of partials (red), in this case 7.  Note that in addition to the equivalent C-major chords, we also find high sonority for F-major and G-major, both of which belong to the key of C-major [C-major, D-minor, E-minor, F-major, G-major, A-minor, B-diminished].  Repeating this exercise with a minor sliding chord produces all three minor chords with high sonority, and similarly, a sliding diminished chord produces (among others) B-diminished as a high sonority chord.  

# Example for a Three-Chord Progression #

For a three-chord progression, we set the *triad3* chord to a non-zero value; for instance, let's put all three chords to major chords (0, 4, 7).  The parameters *scale* and *interval_range* determine (1) how many intervals there are along the horizontal axis of the hexagonal plot, so that a value of *interval_range*=24 generates two octaves from left to right; (2) the product of the two parameters sets the number of pixels along the horizontal direction of the plot (for *scale*=60 and *interval_range*=24 there are thus 60 $\times$ 24 + 1 = 1,441 horizontal pixels; the vertical direction is scaled by $\sqrt{3}/2$, as expected for a hexagon. The default values of *bw*='w' and *bgsubtract*='y' will ensure that the region outside of the hexagon is white, and the overall background is subtracted by a 2D surface fit.  Finally, dissonance and tension are stored in two separate .tiff maps.  For a three-chord series of major chords, the output is shown below (dissonance on the left, tension on the right).  

![Output of the TriadProgression program for three consecutive major chords.](images/three-chord.jpeg)

The first chord is a fixed chord, whereas the other two are sliding chords; the second chord slides along the horizontal axis, with C-major at the center of the hexagon.  The third chord slides along the line from the hexagon's center to the upper left corner.  The spacing between grid lines is in units of semitones or intervals. Note the triangular regions of low tension in the righthand plot; analyzing the chord sequences for those local minima produces the standard major chord sequences for the key of C-major as well as the neighbouring keys of F-major and G-major (sequences like C-F-G, C-F-Bb, C-G-D, and so on).