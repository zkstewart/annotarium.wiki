# gff3
The `gff3` mode breaks down into `2` submodes at this time.

```
usage: annotarium.py gff3 [-h] [-v] {stats,to} ...

positional arguments:
  {stats,to}
    stats        Report GFF3 statistics
    to           GFF3 conversion

options:
  -h, --help     show this help message and exit
  -v, --version  show program's version number and exit
```

## gff3 stats

The `gff3 stats` is not yet implemented.

```
usage: annotarium.py gff3 stats [-h] [-v] -i GFF3FILE -o OUTPUTFILENAME

options:
  -h, --help         show this help message and exit
  -v, --version      show program's version number and exit
  -i GFF3FILE        Location of GFF3 file
  -o OUTPUTFILENAME  Location to write statistics output
```

## gff3 to

The `gff3 to` mode has no immediate functions. It syntactically bridges the `gff3` mode to one of several output file types that you can convert a GFF3 in***to***.

### gff3 to fasta

The `gff3 to fasta` mode is used to generate annotation/model sequences (e.g., genes or mRNAs) from a reference genome annotation (GFF3) and its associated sequence (FASTA).

```
usage: annotarium.py gff3 to fasta [-h] [-v] -i GFF3FILE -f FASTAFILE -o OUTPUTFILEPREFIX
                                   [--features FEATURES [FEATURES ...]]
                                   [--types {exon,cds,protein,all} [{exon,cds,protein,all} ...]]
                                   [--translation TRANSLATIONTABLE]

options:
  -h, --help            show this help message and exit
  -v, --version         show program's version number and exit
  -i GFF3FILE           Location of GFF3 file
  -f FASTAFILE          Location of FASTA (e.g., genome) file
  -o OUTPUTFILEPREFIX   Prefix to output files (suffixes will be set by output type)
  --features FEATURES [FEATURES ...]
                        Specify one or more top level feature types to output sequences for; child features with exons
                        will be found, and if multiple exist only the longest will be output. Hence, specifying 'gene'
                        will output representative mRNAs, whereas specifying 'mRNA' will output each isoform. Default
                        == 'mRNA'
  --types {exon,cds,protein,all} [{exon,cds,protein,all} ...]
                        Specify one or more types of sequence to output; each type will be output into separate files,
                        and only features which have all available types will be emitted e.g., exon-only features will
                        be skipped if any other types are requested. Default == 'all' which is a shortcut to set the
                        three other types.
  --translation TRANSLATIONTABLE
                        Specify the NCBI numeric genetic code to utilise for CDS translation (if relevant); this
                        should be an integer from 1 to 31 (default == 1 i.e., Standard Code)
```

`-i` and `-f` should be the paired genome sequence and annotation files.

`-o` is a prefix for one or more output files. Each file will have a suffix set according to the `--types` of sequence being generated.

`--types` can be used to specify one or more types of annotation/model sequences to generate. `exon` will produce transcript sequences; `cds` will produce coding DNA sequences; `protein` will translate coding sequences into their respective protein according to the specified `--translation` table.
- Note that sequences will only be output if all available `--types` are available for it. For example, if you specify `--types exon cds` then you will only output sequences that have a CDS annotation associated with them; this may omit long non-coding RNAs annotated in the GFF3 file.

`--features` should specify the level of feature(s) that you want to output. For example, in standard GFF3 formatting each protein-coding gene is described by a top-level `gene` with one or more `mRNA` isoform children. If you specify `--features mRNA` you will output each isoform as its own sequence. If you instead specify `--features gene` it will locate all children under it (including `mRNA` or others) and output only the longest child according to CDS or exon length. Multiple inputs can be given e.g., `--features gene lnc_RNA` if you want to intermingle different types of annotation features.

`--translation` allows you to specify the NCBI translation table number, which will be used when translating CDS into protein sequences. By default this is `1` which uses the standard amino acid codon table as found for the majority of plants and animals; refer to the page at [https://www.ncbi.nlm.nih.gov/Taxonomy/Utils/wprintgc.cgi](https://www.ncbi.nlm.nih.gov/Taxonomy/Utils/wprintgc.cgi) for further details. Note that this program will handle ambiguous nucleotides and truncated codons by 1) inferring the amino acid that it encodes where possible or 2) using `X` to denote any codons that cannot be translated.

### gff3 to tsv

The `gff3 to tsv` mode provides a highly flexible method to relate details in a GFF3 file (e.g., gene IDs) to any other detail(s) in the same file (e.g., start and stop values). The output is as a .tsv file.

The named arguments of this mode are modeled as a pseudocode-like instruction for the output you will generate. Hence, you provide values like: `for each <...> map <...> to <...>`

```
usage: annotarium.py gff3 to tsv [-h] [-v] -i GFF3FILE -o OUTPUTFILENAME -forEach FOREACH -map MAP -to TO [TO ...]
                                 [--noHeader] [--null NULLCHAR] [--sep SEPCHAR]

options:
  -h, --help         show this help message and exit
  -v, --version      show program's version number and exit
  -i GFF3FILE        Location of GFF3 file
  -o OUTPUTFILENAME  Location to write TSV output
  -forEach FOREACH   The value here should relate to any feature type in column 3 of the GFF3; examples include 'gene'
                     or 'mRNA'.
  -map MAP           A valid key that will be the left-most column and serve as a unique value to anchor other details
  -to TO [TO ...]    One or more valid keys separated with a space; each key should correspond to a GFF3 column or
                     attribute value, and output columns will be based on the order provided herein
  --noHeader         Set this flag to omit the header row
  --null NULLCHAR    Optionally, specify the character(s) used to denote a lack of 'map' value
  --sep SEPCHAR      Optionally, specify the character(s) used to separate multiple values of the same 'map' key
```

`-i` and `-o` are used to indicate the file input and output values.

`-forEach` is used to denote what type of GFF3 feature you want to iterate over. It can take on any value found in the third column of your GFF3 file.

`-map` is used to denote the left-most column or ***key*** to which your output table will associate values to. `-to` indicates the values you want to map to your `-map` ***keys***. The case-sensitive values that these named arguments can receive are:
- contig
- source
- start
- end
- score
- strand
- frame
- And/or the key to any *attribute* in the ninth column of a GFF3 file. Each *attribute* is provided as a `key=value` pairing with `;` delimiter. You can specify any `key` you are interested in.
  - Most notably, each row in your GFF3 should have an `ID` attribute which is particularly relevant. If it doesn't have any `ID` attribute, one is inferred automatically.
  - All subfeatures will also have a `Parent` attribute which can be relevant.

As a practical example, you can create BED format files like the informal **BED3** format with:

`python /location/to/annotarium/annotarium.py gff3 to tsv -i $GFF3 -o output.bed3 -forEach gene -map ID -to start end`

Alternatively, you can relate mRNA models to their parent gene ID like:

`python /location/to/annotarium/annotarium.py gff3 to tsv -i $GFF3 -o output.tsv -forEach mRNA -map ID -to Parent`

### gff3 to gff3

The `gff3 to gff3` mode seeks to reformat a GFF3 into standardised layout. Many GFF3s available online are formatted non-conventionally (e.g., file does not follow hierarchical order where all parent features preceed their children) or features are not sorted by coordinate. This can cause incompatibility with some software, or make it harder to manually interpret. Reformatting will also set unique `ID` attributes for every feature in your file, deduplicating any duplicated IDs where needed. This may be necessary to prevent errors with other `gff3` mode functions which will not tolerate ID duplication.

```
usage: annotarium.py gff3 to gff3 [-h] [-v] -i GFF3FILE -o OUTPUTFILENAME

options:
  -h, --help         show this help message and exit
  -v, --version      show program's version number and exit
  -i GFF3FILE        Location of GFF3 file
  -o OUTPUTFILENAME  Location to write GFF3 output
```

`-i` and `-o` are used to indicate the file input and output values.
