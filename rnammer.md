# rnammer
The `rnammer` mode will accept an [RNAmmer 1.2](https://services.healthtech.dtu.dk/services/RNAmmer-1.2/) output in GFF2 format and convert it into a GFF3 file.

```
usage: annotarium.py rnammer [-h] [-v] -i RNAMMERGFF2 -o OUTPUTFILENAME

options:
  -h, --help         show this help message and exit
  -v, --version      show program's version number and exit
  -i RNAMMERGFF2     Location of RNAmmer GFF2 file
  -o OUTPUTFILENAME  Location to write GFF3 output
```

`-i` and `-o` are given the location of the input and output file names, respectively.
