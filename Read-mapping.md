_This read-mapping guide uses the SRA toolkit's fastq-dump to download metagenomes and bowtie2 to perform the read-mapping._


### 1. Downloading metagenomes with fastq-dump

**The inputs**

All you need is the accession of the metagenome you wanna download from SRA.

**Here's the command I used:**

```
/home/alainarw/Tools/sratoolkit.2.9.2-centos_linux64/bin/fastq-dump \
-I ERX250271 -O ERX250271 \
--split-3 --gzip
```

**The arguments/options**
* `-I` : input accession number
* `-O` : name of output directory. call it whatever you want. i called mine the name of the accession
* `--split-3` : breaks things up into the forward and reverse reads, rather than downloaded interleaved, paired reads.
* `--gzip` : downloads the files compressed as a `.qz` file


**The output:**

Metagenomic reads split into forward and reverse read files `fastq.gz`. I.e. `ERX250271_1.fastq.gz` and `ERX250271_2.fastq.gz`

....

### 2. Building a bowtie2 index
To perform the read-mapping, an index must be made of the genomes/sequences you want to map the reads to. In my case, I am mapping to the jumbo phage genomes (`jp_all_contigs.fasta`).

**Input:** 
* reference genomes/sequences in fasta format (i.e. `jp_all_contigs.fasta`)
* index name (i.e. `all_jp`)

**Command:**

```
bowtie2-build jp_all_contigs.fasta all_jp > bowtie2.log
```
**Options:**

To capture the std.out messages, I typed `> bowtie2.log`. But this is not required. Just lets you look at what exactly took place while the index was being built.

**The output:**

An index of the reference genomes/sequences to be mapped in a format that can be used by bowtie2 for mapping.

### 3. Running the mapping
I created a PBS script and submitted this as a job because it is time and resource-intensive. However, I only provided the code to run the mapping locally.

**The inputs:**
* bowtie index (see above)
* metagenomic reads
* name of output file

**The command:**
```
bowtie2 -p 32 -x all_jp \
-1 ERX556021_1.fastq.gz -2 ERX556021_2.fastq.gz \
-S ERX556021_mapped.sam
```

**The options:**
* `-p` corresponds to threads of computer to be used
* `-x` corresponds to the index to be mapped to
* `-1` and `-2` are the forward (1) and reverse (2) reads of the metagenome you are mapping from. can be fasta, fastq, or fastq.gz format
* `S` is the name of the output file which will contain info on the reads mapped as a `.sam` file

**The output:**

a `.sam` file that needs to be processed so you can see how many reads mapped to what. See below


### 4. Processing the sam file with samtools

4.a. Convert the `.sam` to `.bam` 
```
samtools view -bS -F 4 ERX556021_mapped.sam > ERX556021_mapped.bam
```
The options:

* `-bS` signifies convert sam to bam file
* `F 4` for whatever reason, this tells the tool to remove information on unmapped reads from the file.
* `>` is not really an option, it puts the output into a file that you specify (i.e. `> ERX556021_mapped.bam`) like it does for cat and commandline things. If you don't specify where to direct the output, the tool vomits wingdings at you.

4.b. sort the alignment... not really sure why...
```
samtools sort ERX556021_mapped.bam ERX556021_mapped_sorted.bam
```
4.c. index the alignment... idk why again...
```
samtools index ERX556021_mapped_sorted.bam
```
4.d. get the table!!!!
```
samtools idxstats ERX556021_mapped_sorted.bam > ERX556021_mapped.tsv
```
In this final step, you should direct the tab-separated output into a file.

Here's what that table will look like:
```sequence_1 203921 332 0
sequence_2 553202 20 0
...
```
The columns are as follows:
sequence_id sequence_length no_reads_mapped no_unmapped_reads

