Using the accession number provided in the paper for the reference genome go to NCBI Website and check the SRA reference number which is `ERR718783`

On your terminal activate `sra` environment.
`conda activate sra`

Download the reference genome.
`fastq-dump --fasta ERR718783`

Next install `SMALT tool`
```
conda create -n smalt -c bioconda smalt
```
Smalt aligns DNA sequencing reads with a reference genome.
To run smalts
1. Index the reference genome
2. Align reads to the reference genome
3. Post processing alingment work such as, filtering, sorting, or converting the output format

**1.Indexing:**
Make sure your in the directory where your reference sequence is and isolates sequences
```
conda activate smalt
```
```
smalt index -k 13 ERR718783.fasta_reference_index ERR718783.fasta
```
> Output on the terminal screen
```
# Command line:  smalt index -k 13 ERR718783.fasta_reference_index ERR718783.fasta
# Reading sequences ...
# Writing sequence set ...
# Setting up hash index with collisions ...
# word length = 13 bases, skip step = 13 bases ...
# number of bits for key = 6 with 0 perfect bits
# Counting keys ...
# Counting k-tuples ...
# Allocating k-tuple arrays ...
# Counting k-tuple occurrences ...
# Setting the k-tuple positions in index ...
# Hash table is set up.
# =-=-=-=-= Hash Index Stats =-=-=-=-=
# Hash index with collisions.
# Word length:              13 bases
# Skip step:                13 bases
# Number of hash keys:      64
# Number of word positions: 237
# Number of different words:        237
# Maximum number of words per key:  9
# Number of keys without words:     1
# =-=-= End of Hash Index Stats =-=-=
# Writing table to file ... 
# smalt: Total elapsed wall clock time: 0 seconds
```
SMALT has read the sequences from the ERR718783.fasta file.

It has set up the hash index with collisions.

The word length is specified as 13 bases, and the skip step is also set to 13 bases.

When you list the current directory
> Results
```
contigs.fa  
ERR718783.fasta  
ERR718783.fasta_reference_index.sma  
ERR718783.fasta_reference_index.smi
```
**NB**
- `ERR718783.fasta_reference_index.sma`:
This file likely contains the main index data. It information such as the hash table and other data structures used by SMALT for efficient sequence alignment.

- `ERR718783.fasta_reference_index.smi`:
This file an auxiliary index file used by SMALT. It contain additional information or metadata associated with the main index. 

**2. Aligning reads to reference genome**.
```
smalt map -f sam -o alignment.sam ERR718783.fasta_reference_index contigs.fa
```
The mapping results are in the file `alignment.sam`.

**3. Converting sam file to bam format and sorting it**

After mapping sequencing reads with `smalt`, use `samtools` to process the resulting SAM/BAM files for downstream analyses.

**Converting sam to bam file**
```
samtools view -S -b alignment.sam > alignment.bam
```
**Sorting bam file**
```
samtools sort alignment.bam -o alignment.sorted.bam
```
> Output
```
alignment.bam  
alignment.sam  
alignment.sorted.bam  
contigs.fa  
ERR718783.fasta  
ERR718783.fasta_reference_index.sma  
ERR718783.fasta_reference_index.smi
```
Using the `alignment.sorted.bam` file you can now check variants using `samtools mpileup`

# Checking for Variants
First `sudo apt install bcftools` in your `smalt` environment
- First pileup the sorted BAMFile using `mpileup` and then call the variants.

This is the command used to both sort and call the variants
```
bcftools mpileup -Ou -f ERR718783.fasta alignment.sorted.bam | bcftools call -mv -Ov -o variants.vcf
```
`variants.vcf` file will be generated. 
`less variants.vcf` to check for variants
> Output
```
#CHROM  POS     ID      REF     ALT     QUAL    FILTER  INFO    FORMAT  alignment.sorted.bam
```
In this case there are no variants if they were, they will be in be `#cHROM`
Like this
```
| #CHROM        | POS | ID | REF | ALT | QUAL | FILTER | INFO | FORMAT | alignment.sorted.bam |
|---------------|-----|----|-----|-----|------|--------|------|--------|----------------------|
| ERR718783.1   | 100 | .  | A   | G   | 100  | PASS   | .    | GT     | 0/1                  |
| ...           | ... | ...| ... | ... | ...  | ...    | ...  | ...    | ...                  |
```


