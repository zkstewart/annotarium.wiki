# cluster
The `cluster` mode breaks down into `1` submode at this time.

```
usage: annotarium.py cluster [-h] [-v] {reformat} ...

positional arguments:
  {reformat}
    reformat     Reformat and/or filter clustering predictions

options:
  -h, --help     show this help message and exit
  -v, --version  show program's version number and exit
```

## cluster reformat

The `cluster reformat` mode is used to convert a clustering output from one program (e.g., MMseqs2) into the format produced by another program (e.g., CD-HIT).

```
usage: annotarium.py cluster reformat [-h] [-v] -i CLUSTERFILE
                                      -if {binge,cdhit,corset,mmseqs,pantools,2columnleft,2columnright}
                                      [-o OUTPUTFILENAME]
                                      -of {binge,cdhit,corset,mmseqs,pantools,2columnleft,2columnright}
                                      [--fasta FASTAFILES [FASTAFILES ...]] [--list LISTFILES [LISTFILES ...]]

options:
  -h, --help            show this help message and exit
  -v, --version         show program's version number and exit
  -i CLUSTERFILE        Location of any compatible clusterer's result file
  -if {binge,cdhit,corset,mmseqs,pantools,2columnleft,2columnright}
                        File format/program results being input; '2columnleft' means cluster IDs/keys are in the left
                        column and member IDs in the right column
  -o OUTPUTFILENAME     Write reformatted file to this location
  -of {binge,cdhit,corset,mmseqs,pantools,2columnleft,2columnright}
                        File format to write outputs to; note that certain formats e.g., 'binge' can only be produced
                        if the input format was also 'binge'
  --fasta FASTAFILES [FASTAFILES ...]
                        Optionally, filter down to clusters that contain a sequence in one or more FASTA files
  --list LISTFILES [LISTFILES ...]
                        Optionally, filter down to clusters that contain a sequence listed in one or more 1-column
                        text files
```

`-i` is used to specify an input clustering result file.

`-if` is used to specify the format of the input clustering file. This allows the script to know how to handle the input file.

`-of` indicates the output format to produce. Most formats are interchangeable except that non-BINge outputs cannot be converted into a BINge clustering file, as the information is not available to do so.

`--fasta` allows one or more FASTA files to be provided. Their sequence IDs will be extracted, and used to control which clusters will be output i.e., only clusters containing a sequence found in the FASTA file(s) will be output.

`--list` allows one or more list files to be provided. The behaviour is equivalent to that of `--fasta`.
