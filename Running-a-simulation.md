The main execution shell (for now at least) is `demo_sim`. Run `demo_sim` with the `-h` option to get help text (as of version 0.0.1):

````
Usage: demo_sim [OPTION] [model-file]
  -m MODEL    Load the model named MODEL
  -n N        Run simulation N steps
  -t TIME     Run simulation for TIME simulated seconds
  -d N/TIME   Sample simulation every N steps or TIME seconds
  -v          Verbose output
  -B          Batch output

  -h          Print usage information
  -V          Print version information

One of -n or -t must be specified.
````

Model files are specified in a [[YAML document|rdmini YAML format]]. If a file is not given on the `demo_sim` command line, it will attempt to read the specification from standard input. By default, the first model in the the file will be used, but a specific model can be selected with the `-m` flag.

Simulations are run for a set (simulation) time with the `-t` option or for a set number of simulated events with the `-n` option:

1.  Run the simulation for _TIME_ seconds: `demo_sim -t TIME [-d DT] [...]`

    State will be written to standard output at the beginning of the simulation and at the end, but can be emitted every DT simulated seconds with the `-d` option.
2.  Run the simulation for _N_ SSA events: `demo_sim -n N [-d DN] [...]`

    State will be written to standard output at every SSA step, or every _DN_ steps if specified with the `-d`option.

By default, output is written to standard output as the simulation is running. If `-B` is given, the simulation results are saved in memory and presented only at the end.

Verbose output currently prints detailed internal state information at each sample point.