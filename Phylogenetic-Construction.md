To perform phylogenetic analysis using **`RAxML`** with your assembled isolates in `contigs.fa` and the reference genome `ERR718783.fasta`, we followed these steps:

**1. Align Sequences:** Align the sequences in `contigs.fa` and `ERR718783.fasta` with **`MAFFT`**

**2. Build Phylogenetic Tree:** Use **`RAxML`** to build a phylogenetic tree from the aligned sequences.

**3. Visualize Tree:** Visualize the resulting tree using tree visualization software like **`FigTree`** or **`iTOL`**.

**1.Sequence Aligning:**
- Install `mafft`
```
conda create -n mafft -c bioconda mafft
```
- Concatenate the sequences into a single file:
```
cat contigs.fa ERR718783.fasta > combined_sequences.fa
```
- Align the combined sequences
```
mafft --auto combined_sequences.fa > aligned_sequences.fa
```