# Colony genome distribution
If you wish to generate a colony genome distribution chart like the one shown below, follow the instructions  on this page.

![Colizzi et al 2021, Figure 3 (https://doi.org/10.1101/2021.06.04.447040)](https://github.com/SeanCThompson/streptoExt/blob/main/images/Colizzi_fig3.PNG)
(Colizzi et al 2021, Figure 3 (https://doi.org/10.1101/2021.06.04.447040))

1. Run the 'strepto.c' model. Analyze the results and select a genome that you expect can found a colony. This can be found by measuring at the end of a season the largest colony, i.e. the tag with largest nr. of bacteria then picking the genome corresponding to that tag at the beginning of the season.
2. Run 'strepto.c' with -v set to 1 and -init_genome <input genome> <antibiotic bitstrings> for half a season such that a colony can develop.
3. A log file (ab_mut_log_<run_name>.txt) is generated, which can then be supplied as an input argument to the script "correlate_F_and_ABorR_intime.py". N.B. this may generate a number of of useful errors about some extra libraries you should install to display the genome (e.g. dnaplotlib).
4. In the file correlate_F_and_ABorR_intime.py there is a variable called "print_genomes", which is set to false - you should set it to true to generate the dna plot. This same script generates also Fig. 2c, 2d, 3c, 3d in Colizzi et al 2021, Figure 3 (https://doi.org/10.1101/2021.06.04.447040).

It is useful to set all mutation rates to zero when running strepto_oneseason_lotsadata, except for the breaking of the fragile sites - so that you don't get further evolution happening.

Example command: ./strepto -v 1 -name verbose_test -maxtime 2000 -init_genome ABFAAAFAAFABABFABFFFAAAAAFFFBABBFBAABAAABAAFFFFAAFABAA 33852,33852,11582,9534,56669,17726,56665,34364,52668,56669,11551,27935,37948,34219,36284,56653,36348,37948,25918,37948,56657,44319,56645,37950,36348,25910,54605, 0.073872 0.475539


N.B. The 'strepto_oneseason_lotsadata.c' has been depreciated. The additional verbose logging has been included in the 'strepto.c' file, set the -v flag to 1.

# Evolutionary dynamics and division of labor
TODO
Figure 2 from Colizzi et al 2021 (https://doi.org/10.1101/2021.06.04.447040)
