Welcome to the coincidence_measurements wiki!

How to run the program - A step by step guide:

**Day to day use**

_This section assumes you have already found the calibration._

1) Type "guide main" into matlab

Look at the "Common Parameters" section.

2) Input the filename of the data you wish to analyze.  _If you already prepared data, you can skip steps 2 and 3._

3) Press "Load".  An estimated load time will appear.

4) Input the values for x0, y0, t0, V1, VM, and s.  You can enter "1" for the default values.

Move to the "Prepare" section.  This is where you tell the program which species you're interested in.

5) Enter in all the species you're interested in, and also indicate what maximum kinetic energy you expect each ion will have.  You can reduce this limit later, so it is a good idea to make it a bit large.

6) If you would like to save the prepared data for later, check the "save data" box.

7) If you would like to use data you have already prepared, enter the location of the file into "filename", then check the "include prepared data".

8) If you would like a time estimate as to how long the process will take, check the "generate time estimate" box.  This process will take a minute or two, so it is not worth it for smaller files.

9) Once you have selected everything you want, press "prepare".

Move to the "Cut and Plot" section.  This section will generate some simple plots that are useful for figuring out what is happening.  As well, you can save the data in coincidence form here to be used in your own plotting scripts later.

10) Enter the coincidence you want to find into the matrix.  For the coincidence you want, make sure to enter "1" in the "include" row.

You can also include extra particles in a particular shot that are not included in the coincidence you're looking for.  For example, from a C2H2+2 ion, you might look for a CH+/CH+ coincidence with an extra C2H2+ ion in the background.  You can also leave the extra ion unspecified.  Each of these options will now be explained.

11) a) Enter in specific extra ions into additional columns.  Leave the "include" row as 0 for those ions.

11) b) The program can combine all of the possible combinations of coincidences with extra ions you specify by clicking either the "singles" or "doubles" box.  Examples of each option are as follows.  Consider the case where you have asked for CH+/CH+ coincidences with C2H2+ and C2H2+2 in the background.  If neither "singles" nor "doubles" is checked, then the program will look for exactly that case.  If you check "singles" the program will look for CH+/CH+ coincidences on their own, CH+/CH+ with C2H2+ in the background, and CH+/CH+ with C2H2+2 in the background.  If you check "doubles" the program will look for CH+/CH+ coincidences on their own, CH+/CH+ with C2H2+ in the background, CH+/CH+ with C2H2+2 in background, and CH+/CH+ with C2H2+ and C2H2+2 in the background.  Many files will be saved during this process.  If you are worried about memory space on your hard drive, check the "delete intermediate files?" box.

12) If you are not concerned with exactly what particle is in the background, you can enter a maximum number of background particles into the "number of extra particles" area.  The program will find coincidences with 0 to N numer of extra particles.

13) If you would like to constrain the energy of the particles, then check the "constrain eV" box.  If you do not check this, then your statistics will just count the number of shots with the number of hits you're looking for.  However, entries with energy outside of the range set in the prepare step are just labeled "NaN" and will not be plotted.

14) If you would like to constrain the momentum, then you can enter this in the "constrain mom sums" section.  It is recommended that when you export your data for making plots, you leave this empty and implement this in your script.

15) The various plots you might want can also be checked.

16) Once you have all of your constraints and plots checked, press "cut and plot" and wait for the plots to be generated.

17) Once you are satisfied with how things look, you can click "save data" and it will export all of the data generated, not just the data used for the plots.