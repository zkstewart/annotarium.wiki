# fasta
The `fasta` mode breaks down into `5` submodes at this time.

```
usage: annotarium.py fasta [-h] [-v] {explode,rc,rename,softmask,stats} ...

positional arguments:
  {explode,rc,rename,softmask,stats}
    explode             Explode FASTA into contigs
    rc                  Reverse complement FASTA sequence(s)
    rename              Rename FASTA sequences
    softmask            Encode softmasked regions as BED 3-column format
    stats               Report FASTA statistics

options:
  -h, --help            show this help message and exit
  -v, --version         show program's version number and exit
```

## fasta explode

The `fasta explode` mode breaks a FASTA file containing multiple sequences apart into individual files per sequence. Files are named as `${SEQUENCEID}.fasta` and written to the `-o` location.

```
usage: annotarium.py fasta explode [-h] [-v] -i FASTAFILE [-o OUTPUTDIRECTORY]

options:
  -h, --help          show this help message and exit
  -v, --version       show program's version number and exit
  -i FASTAFILE        Location of FASTA file
  -o OUTPUTDIRECTORY  Directory to write contig files to
```

## fasta rc

The `fasta rc` mode allows for an entire FASTA file to be reverse complemented, or just a selection of the sequences.

```
usage: annotarium.py fasta rc [-h] [-v] -i FASTAFILE [-o OUTPUTFILENAME] [--seqs SEQUENCES [SEQUENCES ...]]

options:
  -h, --help            show this help message and exit
  -v, --version         show program's version number and exit
  -i FASTAFILE          Location of FASTA file
  -o OUTPUTFILENAME     Location to write modified FASTA file
  --seqs SEQUENCES [SEQUENCES ...]
                        Optionally, specify one or more sequence IDs to reverse complement and/or one or more files
                        listing sequence IDs. All unspecified contigs will be left as-is; by default if you do not
                        specify any arguments here, ALL contigs will be reverse complemented
```

`--seqs` allows for one or more sequence identifiers to be input to limit reverse complementation to those sequences. These can be intermingled with file locations, where each file is expected to list sequence identifiers with one per line. If no values are given to `--seqs` then the entire file contents will be reverse complemented.

## fasta rename

The `fasta rename` mode allows for sequence identifiers to be modifed.

```
usage: annotarium.py fasta rename [-h] [-v] -i FASTAFILE [-o OUTPUTFILENAME] [--sub SUBSTITUTION [SUBSTITUTION ...]]
                                  [--format FORMATSTRING]

options:
  -h, --help            show this help message and exit
  -v, --version         show program's version number and exit
  -i FASTAFILE          Location of FASTA file
  -o OUTPUTFILENAME     Location to write modified FASTA file
  --sub SUBSTITUTION [SUBSTITUTION ...]
                        Optional old:new pairs for simple string substitutions to apply BEFORE --format is interpreted
  --format FORMATSTRING
                        Format string to use with renaming; {i} for an iterating integer; {seqid} for the original ID
```

`--sub` will run a grep-like substitution on the original sequence identifier where one or more values with `old:new` format e.g., `chromosome_1:chr1` can be given to replace the left side (`chromosome_1`) with the right side (`chr1`).

`--format` is to be provided a value which will be used to rename all sequences. Two format strings are recognised:
- `{i}` will give an iterating integer starting from `1` for each sequence. For example, giving `--format seq{i}` will rename all sequences as `seq1` then `seq2` and so on.
- `{seqid}` will insert the original sequence identifier AFTER any possible `--sub` operations have run. For example, giving `--format {seqid}_{i}` would append an iterating integer suffix to the original sequence identifiers in the file. Or you could do `--format hsapiens_{seqid}` to append a species prefix to the identifiers and prevent duplication of IDs with another file.

## fasta softmask

The `fasta softmask` mode will read in a FASTA file with softmasking (i.e., lowercase characters used to indicate masked regions) and produce a BED file describing the coordinates of masked regions.

```
usage: annotarium.py fasta softmask [-h] [-v] -i FASTAFILE [-o OUTPUTFILENAME]

options:
  -h, --help         show this help message and exit
  -v, --version      show program's version number and exit
  -i FASTAFILE       Location of FASTA file
  -o OUTPUTFILENAME  Write softmasked BED region output to file
```

## fasta stats

The `fasta stats` mode returns an abbreviated overview of sequence lengths to the command-line, and optionally produces a more comprehensive sequence-by-sequence report in .tsv format if you specify the `-o / --out` argument.

```
usage: annotarium.py fasta stats [-h] [-v] -i FASTAFILE [--out OUTPUTFILENAME]

options:
  -h, --help            show this help message and exit
  -v, --version         show program's version number and exit
  -i FASTAFILE          Location of FASTA file
  --out OUTPUTFILENAME, -o OUTPUTFILENAME
                        Optionally, write statistics output to file
```

On the command-line, you will receive an output that looks like:

```
Genome size: 355007359
Number of sequences: 1000
Shortest: 8507
Longest: 50278588
N50: 25750655
Median: 29278
Mean: 355007
Lowercase residues: 374620
N residues: 112850
```

Numbers like `Longest`, `N50`, and `Median` relate to sequence lengths. Additionally, lowercase sequences and `N` (case-insensitive) characters will be counted which can be informative for genome sequences.

The .tsv output file will contain more comprehensive values shown for each sequence. The layout is as detailed below.

```
+---------+------------+-----------------+---------+
|         |   length   |  num_lowercase  |  num_n  |
+---------+------------+-----------------+---------+
| contig1 |  23698902  |      36900      |  69889  |
+---------+------------+-----------------+---------+
| contig2 |  20155977  |      26219      |    0    |
+---------+------------+-----------------+---------+
| contig3 |  11410679  |      24936      |    0    |
+---------+------------+-----------------+---------+
| #Total  |  55265558  |      88055      |  69889  |
+---------+------------+-----------------+---------+
|  #N50   |  20155977  |
+---------+------------+
| #Median |  20155977  |
+---------+------------+
|  #Mean  |  18421852  |
+---------+------------+
```

The `#Total` row shows summed values for each of the three columns. The remaining values are summary statistics as indicated in the command-line output.
