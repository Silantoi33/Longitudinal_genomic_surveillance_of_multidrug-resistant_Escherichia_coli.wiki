Using the accession number provided in the paper for the reference genome go to NCBI Website and check the SRA reference number which is `ERR718783`

On our terminal activate `sra` environment.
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
