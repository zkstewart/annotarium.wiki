# fasta
The `fasta` mode breaks down into `2` submodes at this time.

```
usage: annotarium.py fasta [-h] [-v] {stats} ...

positional arguments:
  {stats}
    stats        Report FASTA statistics

options:
  -h, --help     show this help message and exit
  -v, --version  show program's version number and exit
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

