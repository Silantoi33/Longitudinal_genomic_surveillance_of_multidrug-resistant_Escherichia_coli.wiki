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

### Assembling using Spades v3.15.5
To install Spades
`conda create -n spades -c bioconda spades`
My script for assembling raw reads using spades didnt work. I used wildcards to involve all the reads even tried for two reads but it did not worked. Therefore i decided to take my time and named all the reads in the spades command and i worked.
This is the command that i used.
`conda activate spades`
```
spades.py -1 ERR775888_pass_1.fastq.gz -2 ERR775888_pass_2.fastq.gz -1 ERR775884_pass_1.fastq.gz -2 ERR775884_pass_2.fastq.gz -1 ERR775890_pass_1.fastq.gz -2 ERR775890_pass_2.fastq.gz -1 ERR775891_pass_1.fastq.gz -2 ERR775891_pass_2.fastq.gz -1 ERR775894_pass_1.fastq.gz -2 ERR775894_pass_2.fastq.gz -1 ERR775898_pass_1.fastq.gz -2 ERR775898_pass_2.fastq.gz -1 ERR775999_pass_1.fastq.gz -2 ERR775999_pass_2.fastq.gz -1 ERR775902_pass_1.fastq.gz -2 ERR775902_pass_2.fastq.gz -1 ERR775904_pass_1.fastq.gz -2 ERR775904_pass_2.fastq.gz -1 ERR775906_pass_1.fastq.gz -2 ERR775906_pass_2.fastq.gz -o spades-assembled
```
> Output results
```
assembly_graph_after_simplification.gfa 
assembly_graph_with_scaffolds.gfa  
contigs.fasta  
dataset.info        
K21  
K55   
params.txt 
run_spades.yaml  
scaffolds.paths  
tmp
assembly_graph.fastg                     
before_rr.fasta                    
contigs.paths  
input_dataset.yaml  
K33  misc  
pipeline_state .py           
scaffolds.fasta 
spades.log
```

`contigs.fasta` and `scaffolds.fasta` files has all the assembled sequences.