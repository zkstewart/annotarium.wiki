# Command-line usage
`annotarium.py` provides a command-line interface to a variety of functions capable of handling or representing annotations, either from a GFF3 or a FASTA file. To use it, you must activate different ***modes*** by providing one or more ***positional arguments*** following the initial execution of the Python script like:

`python /location/of/annotarium.py`

The ***modes*** like `fasta` and `gff3` have a second level of ***positional argument*** you access like:

`python /location/of/annotarium.py fasta stats`

Sometimes even more layers of ***positional argument*** are present. For example:

`python /location/of/annotarium.py gff3 to tsv`

Requires that you specify the three arguments in that exact ordering: `gff3 to tsv`. The additional levels of this command allow you to specify what format you want the GFF3 to be converted into.

Other ***named arguments***, like GFF3 or FASTA input (`-i`) and result output (`-o`) locations, are provided with an initial *-name* followed by an appropriate value.

# Details on each mode
See the following pages for details on each annotarium mode in order to run and interpret their outputs.

- [blast](https://github.com/zkstewart/annotarium/wiki/blast)
- [cluster](https://github.com/zkstewart/annotarium/wiki/cluster)
- [domains](https://github.com/zkstewart/annotarium/wiki/blast)
- [fasta](https://github.com/zkstewart/annotarium/wiki/fasta)
- [gff3](https://github.com/zkstewart/annotarium/wiki/gff3)
- [irf](https://github.com/zkstewart/annotarium/wiki/irf)
- [homologs](https://github.com/zkstewart/annotarium/wiki/homologs)
- [rnammer](https://github.com/zkstewart/annotarium/wiki/rnammer)
