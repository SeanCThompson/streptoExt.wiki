# Generate colony genome distribution
If you wish to generate a colony genome distribution chart like the one shown below, follow the instructions  on this page.

![Colizzi et al 2021, Figure 3 (https://doi.org/10.1101/2021.06.04.447040)](https://github.com/SeanCThompson/streptoExt/blob/main/images/Colizzi_fig3.PNG)
(Colizzi et al 2021, Figure 3 (https://doi.org/10.1101/2021.06.04.447040))

1. Run the 'strepto.c' model. Analyze the results and select a genome that you expect can found a colony. This can be found by measuring at the end of a season the largest colony, i.e. the tag with largest nr. of bacteria then picking the genome corresponding to that tag at the beginning of the season.
2. Modify strepto_oneseason_lotsadata.c to match your strepto.c, compile it and start it from that genome.
3. Run strepto_oneseason_lotsadata.c for half a season such that a colony can develop.
4. strepto_oneseason_lotsadata.c generates a log file, which you can then be supplied as an input argument into the script "correlate_F_and_ABorR_intime.py". N.B. this may generate a number of of useful errors about some extra libraries you should install to display the genome (e.g. dnaplotlib).
5.In the file correlate_F_and_ABorR_intime.py there is a variable called "print_genomes", which is set to false - you should set it to true to generate the dna plot. This same script generates also Fig. 2c, 2d, 3c, 3d in Colizzi et al 2021, Figure 3 (https://doi.org/10.1101/2021.06.04.447040).

It is useful to set all mutation rates to zero when running strepto_oneseason_lotsadata, except for the breaking of the fragile sites - so that you don't get further evolution happening.