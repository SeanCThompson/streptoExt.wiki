If you wish to generate a colony genome distribution chart like the one shown below, follow the instructions  on this page.
![Colizzi et al 2021, Figure 3 (https://doi.org/10.1101/2021.06.04.447040)](https://github.com/SeanCThompson/streptoExt/blob/main/images/Colizzi_fig3.PNG)


choose a genome that you expect can found a colony 


this can be traced by measuring at the end of a sesason the largest colony, i.e. the tag with largest nr. of bacteria


and then picking the genome corresponding to that tag at the beginning of the season


Then modify strepto_oneseason_lotsadata.c to match your strepto.c, compile it and start it from that genome


run it for half a season - so that a colony can develop


strepto_oneseason_lotsadata generates a log file, which you can then feed into the script "correlate_F_and_ABorR_intime.py"


that should give you a bunch of useful errors about some extra libraries you should install to display the genome (I think they are called dnaplotlib)



also, in the file correlate_F_and_ABorR_intime.py there is somewhere a variable called "print_genomes", which is set to false - you should set it to true to generate the dna plot


...the same script generates also Fig. 2c, 2d, 3c, 3d

Ah there is one more thing - it's useful to set all mutation rates to zero when you run strepto_oneseason_lotsadata, except for the breaking of the fragile sites - so that you don't get further evolution happening