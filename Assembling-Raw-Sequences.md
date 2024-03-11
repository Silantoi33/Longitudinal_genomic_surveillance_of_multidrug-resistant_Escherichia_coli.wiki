I used both Velvet and Spades tools to assemble the splitted reads (r1 and r2)
Velvet 1.2.10 tool was used in this paper to assemble the reads followed by velvetOptimiser.
I used Spades v3.15.5 for more practicing and comparing the assembled data with that of velvet
### To install Velvet 1.2.10 
```
conda create -n velvet -c bioconda velvet
```
### Assembling using Velvet 1.2.10
I created a script to activate and run all the splitted reads
```
#!/bin/bash

# Activate Conda environment
source activate velvet_environment

# Define input directory and output directory
INPUT_DIR="/home/sequser/SILANTOI/miniproject/ecoli"
OUTPUT_DIR="ASSEMBLED"
KMER_SIZE=31

# Step 1: Run velveth
echo "Running velveth..."
for file in $INPUT_DIR/*_1.fastq.gz; do
    base_name=$(basename $file _1.fastq.gz)
    velveth $OUTPUT_DIR $KMER_SIZE -fastq.gz \
        $INPUT_DIR/${base_name}_1.fastq.gz $INPUT_DIR/${base_name}_2.fastq.gz
done

# Step 2: Run velvetg
echo "Running velvetg..."
velvetg $OUTPUT_DIR -scaffolding no

echo "Velvet assembly completed!"

# Deactivate Conda environment
conda deactivate
```
> Output results;
```
contigs.fa
env.sh
Graph
LastGraph
Log
PreGraph
Roadmaps
Sequences
spades-optm.sh
spades_output
stats.txt
```
The `contigs.fa` file has all the assembled sequences