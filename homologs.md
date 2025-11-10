# File format primer
An annotarium `homologs` file is tab-separated, headerless, and consists of two columns which pair identifiers (e.g., for genes) to one another. It does not enforce any particular ordering or uniqueness. It can be used to indicate homologs across or within species, or just generally any two genetic *things* that relate to each other.

# homologs

`annotarium.py homologs` mode has two sub commands.

```
positional arguments:
  {annotate,to}
    annotate     Annotate a homologs file with GFF3 details
    to           Homologs conversion
```

## homologs annotate
The `homologs annotate` mode will receive an existing `homologs` file and incorporate additional detail columns into the file. Specifically, it will reformat the file as:

- left_id
    - The original identifier in the first (left) column.
- left_contig
    - The contig the left gene is found on.
- left_start
    - The start position (in basepairs) of the left gene model.
- left_end
    - The end position (in basepairs) of the left gene model.
- right_id
    - The original identifier in the second (right) column.

And so on...

```
usage: annotarium.py homologs annotate [-h] [-v] -i HOMOLOGSFILE -g1 GFF3FILE1 -g2 GFF3FILE2 -o OUTPUTFILENAME

options:
  -h, --help         show this help message and exit
  -v, --version      show program's version number and exit
  -i HOMOLOGSFILE    Location of homologs file
  -g1 GFF3FILE1      Location of GFF3 file (first column of homologs)
  -g2 GFF3FILE2      Location of GFF3 file (second column of homologs)
  -o OUTPUTFILENAME  Location to write statistics output
```

`-i` should receive a `homologs` file.

`-o` will dicate where the modified, annotated file will be written.

`-g1` and `-g2` should indicate the location of GFF3 files within which each left (`g1`) and right (`g2`) gene identifier is annotated.

## homologs to

The `homologs to` mode has no immediate functions. It syntactically bridges the `homologs` mode to one of several output file types that you can convert a `homologs` file in***to***.

```
usage: annotarium.py homologs to [-h] [-v] {bedpe} ...

positional arguments:
  {bedpe}
    bedpe        Homologs to BEDPE conversion
```

### homologs to bedpe


The `homologs to bedpe` mode will reformat a `homologs` file into a `BEDPE` file format, which can be used in genome browsers or other bioinformatic systems.

```
usage: annotarium.py homologs to bedpe [-h] [-v] -i HOMOLOGSFILE -g1 GFF3FILE1 -g2 GFF3FILE2 -o OUTPUTFILENAME

options:
  -h, --help         show this help message and exit
  -v, --version      show program's version number and exit
  -i HOMOLOGSFILE    Location of homologs file
  -g1 GFF3FILE1      Location of GFF3 file (first column of homologs)
  -g2 GFF3FILE2      Location of GFF3 file (second column of homologs)
  -o OUTPUTFILENAME  Location to write BEDPE output
```

The command-line arguments here are the same as seen in [homologs annotate](https://github.com/zkstewart/annotarium/wiki/homologs#homologs-annotate) above; the only difference is the output format.
