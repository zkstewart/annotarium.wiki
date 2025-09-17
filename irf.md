# irf
The `irf` mode will accept an [Inverted Repeats Finder (IRF)](https://tandem.bu.edu/irf/home) output .dat file and, after some optional filtering, convert it into a GFF3 file.

```
usage: annotarium.py irf [-h] [-v] -i IRFDATFILE -o OUTPUTFILENAME [--minLen MINIMUMLENGTH] [--maxLen MAXIMUMLENGTH]
                         [--minGap MINIMUMGAP] [--maxGap MAXIMUMGAP] [--identity IDENTITYCUTOFF]

options:
  -h, --help            show this help message and exit
  -v, --version         show program's version number and exit
  -i IRFDATFILE         Location of IRF .dat file
  -o OUTPUTFILENAME     Location to write GFF3 output
  --minLen MINIMUMLENGTH
                        Optionally filter IRs < this length; set to 0 or -1 for no filtering
  --maxLen MAXIMUMLENGTH
                        Optionally filter IRs > this length; set to 0 or -1 for no filtering
  --minGap MINIMUMGAP   Optionally filter IRs < this length; set to 0 or -1 for no filtering
  --maxGap MAXIMUMGAP   Optionally filter IRs > this length; set to 0 or -1 for no filtering
  --identity IDENTITYCUTOFF
                        Optionally filter IRs < this percentage identity (0-100); set to 0 for no filtering
```

`-i` should receive the `.dat` output of IRF. This script assumes it has been run on an individual contig sequence, and the output format should look something like the below example.

```
Inverted Repeats Finder Program writen by:

Gary Benson
Bioinformatics Program
Boston University
Version 3.09


Sequence: contig1



Parameters: 2 3 5 80 10 20 100000 1000000 -d 


6220 6234 15 6348 6363 16 113 87.5000 6.2500 20 48.3871 51.6129 50.0000 50.0000 0.0000 12582 12583 CAGCAACAACAGAAG CTTCCTGCTGTTGCTG
...
```

`--minLen` will filter out inverted repeats (IRs) if either the left or the right side is shorter than this value. `--maxLen` will filter out IRs if either side is longer than this value.

`--minGap` will filter out IRs if the gap between the repeats (the *loop*) is shorter than this value. `--maxGap` will filter out IRs if the gap is longer than this value.

`--identity` will filter out IRs if the percentage identity is less than this value.
