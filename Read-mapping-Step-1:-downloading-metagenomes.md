## Downloading metagenomes with fastq-dump

### The inputs

All you need is the accession of the metagenome you wanna download from SRA.

### Here's the command I used:

```
/home/alainarw/Tools/sratoolkit.2.9.2-centos_linux64/bin/fastq-dump -I ERX250271 -O ERX250271 --split-3 --gzip
/home/alainarw/Tools/sratoolkit.2.9.2-centos_linux64/bin/fastq-dump -I ERX552261 -O ERX552261 --split-3 --gzip
/home/alainarw/Tools/sratoolkit.2.9.2-centos_linux64/bin/fastq-dump -I ERX552279 -O ERX552279 --split-3 --gzip
```

### The arguments/options
* `-I` : input accession number
* `-O` : name of output direction. call it whatever you want. i called mine the name of the accession
* `--split-3` : breaks things up into the forward and reverse reads, rather than downloaded interleaved, paired reads.
* `--gzip` : downloads the files compressed as a `.qz` file