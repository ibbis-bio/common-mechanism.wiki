This page will guide you through the transition to version 1.0 of `commec`. It also contains the command-line reference for version 0.3.

## Transitioning to version 1.0

If you have been using commec already, you may be excited to see the new features offered in the 1.0 release! Here you will find some quick-start information to help orient those who are already familiar with using previous versions of commec.

#### New output formats:
commec now outputs a `.output.json`, an `.html` file, and a `.log`, instead of just a `.screen` text file.
 * `.output.json` is a JSON format text file, which contains the core output data of commec screen, in a human readable, albeit dense, format. It is also handy to pass off to any other custom scripts you may use.
 * `.screen.log` is the formatted log, also printed to console, typcially useful for in depth debugging (with --verbose) or just checking on the final output in a short-form table. This output is the most similar to the previous .screen file, however is more organised at a per-query level.
 * `_summary.html` Provides a graphical output, highlighting which regions of your input queries were flagged, and/or subsequently cleared.

 #### New Input formats:
 As well as familarising yourself with commecs output formats, it is also important to consider potential changes to the input databases setup, as well as input query `.fasta` files.
 * `.fasta` files support multiple queries in a single file. Each query will be treated independantly throughout the commec screen pipeline.
 * The standard commec database folder layout has changed, and the download location of the latest commec biorisk and low-concern databases has switched to github. The databases are easily downloaded to a desired location using the `commec setup` command.
 * The standard input .yaml config file setup has change, invalid keys will result in warnings in commec screen, but it is recommend you regenerate any .yaml config files you use to match the keys in the [defaults example](https://github.com/ibbis-bio/common-mechanism/blob/main/commec/screen-default-config.yaml).
 * The default nucleotide database for commec is now `nt_core`. This database is smaller, and faster than nt, whilst still retaining the sensitivity requirements for commec screen.

 #### Altered wordings
 To better facilitate understanding, several terms in commec have changed. The Benign Step, has been renamed to the Low-concern Step. Similarly the benign databases are databases of Low-concern.

 `--fast-mode` has been rebranded as `--skip-tx`, to better reflect that this is infact a truncated version of the commecs screen pipeline, which skips taxonomy searches.

#### commec flag
the `commec flag` command now parses the new `.output.json` files, instead of the previous `.screen` log files, and forms a single `.csv`. If you need to run flag on `.screen` and `.json` files, there is a helper script: dev_scripts/flag-legacy.py, which can do this for you.