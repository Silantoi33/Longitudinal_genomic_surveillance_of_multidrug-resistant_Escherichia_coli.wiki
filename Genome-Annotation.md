Genome annotation is the process of identifying and marking the various features present in a DNA sequence, typically the complete genome of an organism. In this paper they used Prokka (Prokaryotic genome annotation)
## Genome annotation using Prokka 1.11
**N/B** Before annotation renaming your sequences first is important. Since all the assembled sequences are in one file, it is important to first name them due to the following reason;
- Clarity: Renaming contigs with more informative names can improve the clarity and interpretability of the annotation results, especially if you're working with multiple assemblies or need to correlate annotated features with specific contigs.

I used the following script to rename my `contigs.fasta` file
```
#!/usr/bin/env python3

input_file = "contigs.fasta"
output_file = "renamed_contigs.fasta"

with open(input_file, 'r') as f:
    contigs = f.read().split('>')[1:]

with open(output_file, 'w') as f:
    for i, contig in enumerate(contigs, 1):
        lines = contig.split('\n')
        header = lines[0]
        sequence = '\n'.join(lines[1:])
        f.write(f'>contig{i}\n{sequence}\n')

print("Contigs renamed successfully.")
```
After this i now run `prokka`
Command used;
```
prokka --outdir ecoli_annotation --prefix ecoli --kingdom Bacteria contigs.fasta
```
> Output
```
    ecoli_annotation.err
    ecoli_annotation.faa
    ecoli_annotation.ffn
    ecoli_annotation.fna
    ecoli_annotation.fsa
    ecoli_annotation.gbk
    ecoli_annotation.gff
    ecoli_annotation.log
    ecoli_annotation.sqn
    ecoli_annotation.tbl
    ecoli_annotation.txt
```
Summary of the annotation `less ecoli_annotation.txt`
> Output
```
organism: Genus species strain 
contigs: 29926
bases: 6471670
tRNA: 22
CDS: 4885
tmRNA: 1
```
