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
My script for assembling raw reads using spades didnt work. I used wildcards to involve all the reads and even tried for two reads but it did not worked. Therefore i decided to take my time and named all the reads in the spades command and it worked.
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

**To check the no of sequences in Fasta File use the following command** `grep -c '^>' contigs.fasta`
> Output
```
29982
```

# Genome Assembly Evaluation using Quast
Quast (QUality ASsessment Tool) is a genome assembly evaluation tool. After assembling raw reads quast assess the quality of the assembly. Results are in two format; html and pdf format. For pdf version install Matplotlip in your terminal for visualization.

To install `conda create -n quast -c bioconda quast`

To run quast `cd` to the directory where your assembled file is or add path to where your assembled files are and execute the command.

Command used
```
quast.py contigs.fasta
```
or 
```
quast.py /home/sequser/SILANTOI/miniproject/ecoli-project/spades-assembled contigs.fasta
````
> Output results
```
asic_stats  
icarus.html  
icarus_viewers  
quast.log  
report.html  
report.pdf  
report.tex  
report.tsv  
report.txt  
transposed_report.tex  
transposed_report.tsv  
transposed_report.txt
```
If you `less report.txt` you will find a summary of basic assembly statistics. 
> Quast report
`less report.txt`
>> Output
```
All statistics are based on contigs of size >= 500 bp, unless otherwise noted (e.g., "# contigs (>= 0 bp)" and "Total length (>= 0 bp)" include all contigs).

Assembly                    contigs 
# contigs (>= 0 bp)         31109   
# contigs (>= 1000 bp)      1790    
# contigs (>= 5000 bp)      160     
# contigs (>= 10000 bp)     54      
# contigs (>= 25000 bp)     11      
# contigs (>= 50000 bp)     0       
Total length (>= 0 bp)      10864108
Total length (>= 1000 bp)   4553045 
Total length (>= 5000 bp)   1751723 
Total length (>= 10000 bp)  998395  
Total length (>= 25000 bp)  355651  
Total length (>= 50000 bp)  0       
# contigs                   4566    
Largest contig              42886   
Total length                6470264 
GC (%)                      49.51   
N50                         1658    
N90                         626     
auN                         5389.6  
L50                         747     
L90                         3410    
# N's per 100 kbp           0.00
```
Other files have graphs and histogram showing the distibution of contig lengths in the assembly.
