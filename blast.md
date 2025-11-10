# blast
The `blast` mode breaks down into `1` submode at this time.

```
usage: annotarium.py blast [-h] [-v] {to} ...

positional arguments:
  {to}
    to           Blast results file conversion

options:
  -h, --help     show this help message and exit
  -v, --version  show program's version number and exit
```

## blast to

The `blast to` mode has no immediate functions. It syntactically bridges the `blast` mode to one of several output file types that you can convert a BLAST results file in***to***.

```
usage: annotarium.py blast to [-h] [-v] {homologs} ...

positional arguments:
  {homologs}
    homologs     Blast to homologs TSV (reciprocal best) conversion

options:
  -h, --help     show this help message and exit
  -v, --version  show program's version number and exit
```

### blast to homologs

The `blast to homologs` mode is used to convert a BLAST outfmt6 file into an annotarium `homologs` file format as detailed at the [homologs](https://github.com/zkstewart/annotarium/wiki/homologs#file-format-primer) Wiki page.

In short: this is a way of quickly identifying reciprocal best BLAST results as being putative homologs.

```
usage: annotarium.py blast to homologs [-h] [-v] -i1 INPUTFILE1 -i2 INPUTFILE2 -o OUTPUTFILENAME [--evalue EVALUE]

options:
  -h, --help         show this help message and exit
  -v, --version      show program's version number and exit
  -i1 INPUTFILE1     Location of first outfmt6 file
  -i2 INPUTFILE2     Location of second outfmt6 file
  -o OUTPUTFILENAME  Output TSV (2 columns; queryid targetid) file name
  --evalue EVALUE    Optionally ignore hits with worse than this evalue
```

`-i1` and `-i2` are used to specify two BLAST outfmt6 files. These two files should have been generated from a reciprocal BLAST process.

`-o` is to specify the output file name for the `homologs` file format.

`--evalue` can optionally set the E-value threshold for considering a hit as being significant.
