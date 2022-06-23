# Building the model

Installing the custom CASH libraries: TODO

Run 'make strepo'.

# Run the model
To simply run the model with default parameters, run the following command:<br>
`./strepto`<br>

However, it is highly recommended to specify the name of the simulation that you're running:<br>
`./strepto -name my_simulation_run`<br>
This will produce an output data file called data_my_simulation_run.txt and a directory called movie_my_simulation_run.<br>

The model will run each time with a default seed and with the default parameters so it is important to explore these parameters when working with this model otherwise every simulation will produce the exact same result.

## Alternative initialization modes
### Initialise from an input file
The simulation can be partially restarted from some previous state using the -input argument. This requires that the last frame of a simulation data text file be extracted then supplied to the model. The following code gives an example:<br>
```
./strepto -name example # Run the model until it terminates for some reason
tail -n 90000 data_example.txt > last_frame_example.txt # Generate the last frame of the output file. In this case 300 x 300 requires 90000 lines
./strepto -name example_continued -input last_frame_example.txt
```

It is important to note that the antibiotics are not placed in the world when re-initialising from an input, only the cells (along with their genomes and regulation parameters).

### Initialise from a single genome


### Initialise a special test case

# Input Arguments

-seed<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Seeds all of the random number generation. Keep this constant to replicate results.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default = 5431

-c<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Number of columns in the simulation space.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default = 300

-r<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Number of rows in the simulation space.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default = 300

-v<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set this to 1 to log all events in a separate file. N.B. it is recommended that this only be used with a simulation that lasts a single season.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default = 0

-moviedir<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Replaces the default directory location for where the image files are stored.<br>

-datafile<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Replaces the default output file name.<br>

-name<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Required. Gives a common name to all output files, which are then distinguished by extension.<br>

-movie_period<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Sets the frequency at which a new image file is generated.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default = 20

-data_period<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Sets the frequency at which the world state is printed to the output file.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default = 100

-display<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default =

-season<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Number of timesteps in a season.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default = 2500

-breakpoint_inflow<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Probability that a breakpoint is inserted upon mutation. Set to 0 to remove breakpoints from a simulation run.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default = 0.01

-spore_fraction<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default =

-maxtime<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default = 2147483647

-init_genome<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default =

-max_ab_prod_per_unit_time<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default =

-beta_antib_tradeoff<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default =

-antib_with_bitstring<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default =

-antib_bitstring_length<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default =

-prob_mut_antibtype_perbit<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default =

-par_all_vs_all_competition<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default =

-prob_noABspores_fromouterspace<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default =

-mix_between_seasons<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default =

-breakpoint_mut_type<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default =

-beta_birthrate<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default =

-const_tot_ab_mut<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default =

-prob_mut_antibtype_tot<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default =

-nr_Hgenes_to_stay_alive<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default =

-which_regulation<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default =

-input<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default =

-ddrate<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default =

-scramble_genome_btwn_seasons<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default =

-perfectmix<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default =

-breakprob<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default =

-constABprod<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default = 0

-scaling_factor_max_ab_prod_per_unit_time<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default = 1 (changed to 0.1 in removeAbReg branch)
