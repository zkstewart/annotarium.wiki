# gff3
The `gff3` mode breaks down into `7` submodes at this time.

```
usage: annotarium.py gff3 [-h] [-v] {stats,merge,pcr,relabel,filter,annotate,to} ...

positional arguments:
  {stats,merge,pcr,relabel,filter,annotate,to}
    stats               Report GFF3 statistics
    merge               Merge GFF3 files
    pcr                 Extract gene model fragments for e.g., PCR primer design
    relabel             Relabel parts of a GFF3 file
    filter              Filter GFF3 file
    annotate            Annotate attributes into a GFF3 file
    to                  GFF3 conversion
```

## gff3 stats

The `gff3 stats` mode provides a very simple overview of a GFF3 annotation.

```
usage: annotarium.py gff3 stats [-h] [-v] -i GFF3FILE -o OUTPUTFILENAME

options:
  -h, --help         show this help message and exit
  -v, --version      show program's version number and exit
  -i GFF3FILE        Location of GFF3 file
  -o OUTPUTFILENAME  Location to write statistics output
```

`-i` should receive a GFF3 file to assess.

`-o` produces an output TSV file with details as exampled below.

```
## GFF3 statistics ##
# Num contigs with annotations = 269
# Parent features
## Num 'gene' = 23768
# Child features
## Num 'CDS' = 253776
## Num 'exon' = 274636
## Num 'five_prime_UTR' = 39617
## Num 'mRNA' = 42462
## Num 'three_prime_UTR' = 38528
```

In short:
- The number of contigs with annotated features is indicated
- The number and type of parent-level features is indicated
- The number and type of child-level features in indicated

## gff3 merge

The `gff3 merge` mode will incorporate features from one GFF3 file into another. It can handle overlaps by 1) incorporating it as a new feature, 2) incorporating it as a child of an existing feature, or 3) rejecting it.

```
usage: annotarium.py gff3 merge [-h] [-v] -i GFF3FILE -2 GFF3FILE2 -o OUTPUTFILENAME
                                [--outputDetails OUTPUTDETAILSNAME] [--isoformPercent ISOFORMPERCENT]
                                [--duplicatePercent DUPLICATEPERCENT]

options:
  -h, --help            show this help message and exit
  -v, --version         show program's version number and exit
  -i GFF3FILE           Location of first GFF3 file
  -2 GFF3FILE2          Location of second GFF3 file to merge into the first file
  -o OUTPUTFILENAME     Location to write merged GFF3 output
  --outputDetails OUTPUTDETAILSNAME
                        Optional location to write merging details
  --isoformPercent ISOFORMPERCENT
                        Specify the percentage overlap of two models before they are clustered as isoforms; default ==
                        0.3, equivalent to 30 percent.
  --duplicatePercent DUPLICATEPERCENT
                        Specify the percentage overlap of two models before they are considered as duplicates and
                        hence rejected or replaced; default == 0.6; equivalent to 60 percent.
```

`-i` and `-o` are used to indicate the file input and output values.

`-2` is to indicate the second GFF3 file. Features in this file will be merged *into* the first file provided through `-i`.

`--outputDetails` will optionally produce an additional output file listing the new features and isoforms that were merged into the first file.

`--isoformPercent` and `--duplicatePercent` work together to determine how overlapping features will be handled. The following sequence of actions is taken:
- Genes which overlap `> duplicatePercent` will be rejected.
- Genes which overlap `> isoformPercent` will be added as a child of an existing feature.
- Genes which overlap less than either of these two cut-offs will be added as a new feature.

## gff3 pcr
The `gff3 pcr` mode allows you to extract a gene model's genomic sequence, +/- a buffer window surrounding it, in a FASTA format which allows for PCR primer development.

```
usage: annotarium.py gff3 pcr [-h] [-v] -i GFF3FILE -f FASTAFILE -m MODELIDENTIFIER -o OUTPUTFILENAME [--buffer BUFFER]

options:
  -h, --help          show this help message and exit
  -v, --version       show program's version number and exit
  -i GFF3FILE         Location of GFF3 file
  -f FASTAFILE        Location of FASTA (e.g., genome) file
  -m MODELIDENTIFIER  Identifier for GFF3 feature to model
  -o OUTPUTFILENAME   Location to write model output
  --buffer BUFFER     Optionally obtain the provided length of surrounding sequence
```

`-i` and `-o` are used to indicate the input GFF3 file and output FASTA file values.

`-m` is used to indicate a gene model by its identifier. Providing a gene model will result in the longest mRNA model being used.

`--buffer` is used to indicate the length of sequence to the left and right of a gene model that will be obtained.

## gff3 relabel
The `gff3 relabel` mode allows you to update one or more gene feature identifiers. It applies a very simple method of finding any `oldid` values and replacing them with `newid` akin to a more complex bash `sed` operation.

```
usage: annotarium.py gff3 relabel [-h] [-v] -i GFF3FILE -l LISTFILE -o OUTPUTFILENAME

options:
  -h, --help         show this help message and exit
  -v, --version      show program's version number and exit
  -i GFF3FILE        Location of GFF3 file
  -l LISTFILE        Location of 2-column headerless list with oldid:newid values for substitution
  -o OUTPUTFILENAME  Location to write modified GFF3
```
`-i` and `-o` are used to indicate the input GFF3 file and renamed output GFF3 file values.

`-l` is used to indicate the headerless, two-column and tab-separated file with `oldid	newid` value pairs.

## gff3 filter

The `gff3 filter` mode allows you to filter or subset a file to only those in **selected** regions and/or which have specific GFF3 column or attribute values. Alternatively, you may instead reject any features which meet those criteria.

```
usage: annotarium.py gff3 filter [-h] [-v] -i GFF3FILE -r {retrieve,remove} -o OUTPUTFILENAME
                                 [--regions REGIONS [REGIONS ...]] [--list LISTFILE] [--values VALUES [VALUES ...]]

options:
  -h, --help            show this help message and exit
  -v, --version         show program's version number and exit
  -i GFF3FILE           Location of GFF3 file
  -r {retrieve,remove}  Specify whether selected regions are retrieved or removed
  -o OUTPUTFILENAME     Location to write filtered GFF3 output
  --regions REGIONS [REGIONS ...]
                        Optionally, specify one or more regions to select with contig:start-end format (e.g.,
                        'chr1:1000000-2000000') or just with the contig alone
  --list LISTFILE       Optional location of a text file to parse for listed values
  --values VALUES [VALUES ...]
                        Optionally, specify one or more values to select
```

`-i` and `-o` are used to indicate the file input and output values.

`-r` controls whether any features which meet the **selection** criteria are `retrieve`d or `remove`d from the output file.

`--regions` allows you to specify one or more genomic regions in `chr:start-end` format or just as `chr`. Any features in these region(s) will be **selected**.

`--values` allows you to specify one or more GFF3 column or attribute values to **select** features by. The `--list` option allows you to list these values in a simple text file with one value per line. The values given to `--values` and/or `--list` are mixed in with each other.

## gff3 annotate

The `gff3 annotate` mode allows you to annotate additional attributes into a GFF3 file. The values to annotate are expected to come from a .tsv file which has a header row, and for which the leftmost column are sequence identifiers associated with features in the GFF3 file.

```
usage: annotarium.py gff3 annotate [-h] [-v] -i GFF3FILE -t TABLEFILE -c COLUMNATTRIBUTEDELIMITER
                                   [COLUMNATTRIBUTEDELIMITER ...] -o OUTPUTFILENAME

options:
  -h, --help            show this help message and exit
  -v, --version         show program's version number and exit
  -i GFF3FILE           Location of GFF3 file
  -t TABLEFILE          Location of table file
  -c COLUMNATTRIBUTEDELIMITER [COLUMNATTRIBUTEDELIMITER ...]
                        Specify one or more 'tableColumn:attributeKey:delimiter' trios, where the -t column will be
                        mapped as a GFF3 attribute with 'attributeKey=value' format. The delimiter will determine
                        whether multiple values exist in the table column and to only return the first, or if you
                        leave it blank like 'gene_name:Name:' then no splitting will occur and the entire tableColumn
                        value will be used as-is.
  -o OUTPUTFILENAME     Location to write modified GFF3 output
```

`-i` and `-o` are used to indicate the file input and output values.

`-t` is used to specify the .tsv file that contains information to annotate in the GFF3.

`-c` allows you to specify one or more values in `tsv_header_label:attributeKey:delimiter_string` format. The `tsv_header_label` must correspond to a header column value. The `attributeKey` can be any value and will appear in the GFF3 with `attributeKey=value` layout. The `delimiter_string` value can be empty to indicate that the entire table cell is the value, or if you just want the first listed value you can split by the `delimiter_string`.

## gff3 to

The `gff3 to` mode has no immediate functions. It syntactically bridges the `gff3` mode to one of several output file types that you can convert a GFF3 in***to***.

```
usage: annotarium.py gff3 to [-h] [-v] {fasta,tsv,gff3} ...

positional arguments:
  {fasta,tsv,gff3}
    fasta           GFF3 to FASTA conversion
    tsv             GFF3 to TSV conversion
    gff3            GFF3 to GFF3 reformatting
```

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
