Raw sequence accession number where found in this link "https://www.ebi.ac.uk/ena/browser/view/PRJEB7657"
Sequence data was submitted to the European Nucleotide Archive(ENA). I used sra-tools to download  10 sequences. 
### To install SRA-tool in conda
```
conda create -n sra -c bioconda sra-tools
```
> Next thing i created a file and listed all the 10 accession numbers.
>> **Output**
```
ERR775888
ERR775884
ERR775890
ERR775891
ERR775894
ERR775898
ERR775999
ERR775902
ERR775904
ERR775906
```
### To download and split the sequences
I used both `prefetch` and `fastq-dump` commands to download the files and split them into r1 and r2
I used the following script;
```
#!/bin/bash
#prefetch
#fastq-dump
#use for loop

for a in $(cat /home/sequser/SILANTOI/miniproject/ecoli-project/echo.txt)
do
fastq-dump --gzip --skip-technical --readids --read-filter pass --dumpbase --split-3 --clip $a
done
```
**NB** activate sra environment before bashing the script 
> Output results
```
ERR775888_pass_1.fastq.gz
ERR775888_pass_2.fastq.gz
ERR775884_pass_1.fastq.gz
ERR775884_pass_2.fastq.gz
ERR775890_pass_1.fastq.gz
ERR775890_pass_2.fastq.gz
ERR775891_pass_1.fastq.gz
ERR775891_pass_2.fastq.gz
ERR775894_pass_1.fastq.gz
ERR775894_pass_2.fastq.gz
ERR775898_pass_1.fastq.gz
ERR775898_pass_2.fastq.gz
ERR775999_pass_1.fastq.gz
ERR775999_pass_2.fastq.gz
ERR775902_pass_1.fastq.gz
ERR775902_pass_2.fastq.gz
ERR775904_pass_1.fastq.gz
ERR775904_pass_2.fastq.gz
ERR775906_pass_1.fastq.gz
ERR775906_pass_2.fastq.gz
```