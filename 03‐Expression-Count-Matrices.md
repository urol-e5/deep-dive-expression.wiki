
## _A. pulchra_

RNA-seq: https://github.com/urol-e5/deep-dive-expression/blob/main/D-Apul/output/07-Apul-Hisat/Apul-gene_count_matrix.csv

_see below for code_

miRNA: https://github.com/urol-e5/deep-dive-expression/blob/main/D-Apul/output/03.1-Apul-sRNA-summary/Apul_miRNA_ShortStack_counts_formatted.txt

lncRNA: https://raw.githubusercontent.com/urol-e5/deep-dive-expression/refs/heads/main/D-Apul/output/32-Apul-lncRNA-matrix/Apul-lncRNA-counts.txt 

`489ed4feceaa8a4aa31cfb8bc4423075  ../output/32-Apul-lncRNA-matrix/Apul-lncRNA-counts.txt`

---

## _P. evermanni_


RNA-seq: https://github.com/urol-e5/deep-dive-expression/blob/main/E-Peve/output/06.2-Peve-Hisat/Peve-gene_count_matrix.csv

miRNA: https://github.com/urol-e5/deep-dive-expression/tree/main/E-Peve/output/03.1-Peve-sRNA-summary/Peve_miRNA_ShortStack_counts_formatted.txt

lncRNA: https://raw.githubusercontent.com/urol-e5/deep-dive-expression/refs/heads/main/E-Peve/output/18-Peve-lncRNA-matrix/Peve-lncRNA-counts.txt

`526d9434388c314119248e9347b03e34  ../output/18-Peve-lncRNA-matrix/Peve-lncRNA-counts.txt`


---

## _P. tuh_

RNA-seq: https://github.com/urol-e5/deep-dive-expression/blob/main/F-Ptuh/output/06.2-Ptuh-Hisat/Ptuh-gene_count_matrix.csv

miRNA: https://github.com/urol-e5/deep-dive-expression/tree/main/F-Ptuh/output/03.1-Ptuh-sRNA-summary/Ptuh_miRNA_ShortStack_counts_formatted.txt

lncRNA: https://raw.githubusercontent.com/urol-e5/deep-dive-expression/refs/heads/main/F-Ptuh/output/18-Ptuh-lncRNA-matrix/Ptuh-lncRNA-counts.txt

`7e8bcec0027fef9d50efa68d0eedf927  ../output/18-Ptuh-lncRNA-matrix/Ptuh-lncRNA-counts.txt`




---
Specific example of how gene count matrix was determined:


```{r, engine='bash'}
/home/shared/hisat2-2.2.1/hisat2-build \
../data/Apulcra-genome.fa \
../output/07-Apul-Hisat/Apulcra-genome.index \
-p 24 \
2> ../output/07-Apul-Hisat/hisat2-build_stats.txt
```

```{r, engine='bash'}
find ../data/fastq/*R2_001.fastp-trim.20230519.fastq.gz \
| xargs basename -s -S1-TP2_R2_001.fastp-trim.20230519.fastq.gz | xargs -I{} \
/home/shared/hisat2-2.2.1/hisat2 \
-x ../output/07-Apul-Hisat/Apulcra-genome.index \
-p 48 \
-1 ../data/fastq/{}-S1-TP2_R1_001.fastp-trim.20230519.fastq.gz \
-2 ../data/fastq/{}-S1-TP2_R2_001.fastp-trim.20230519.fastq.gz \
-S ../output/07-Apul-Hisat/{}.sam \
2> ../output/07-Apul-Hisat/hisat.out
```

```{r, engine='bash'}
for samfile in ../output/07-Apul-Hisat/*.sam; do
  bamfile="${samfile%.sam}.bam"
  sorted_bamfile="${samfile%.sam}.sorted.bam"
  
  # Convert SAM to BAM
  /home/shared/samtools-1.12/samtools view -bS -@ 20 "$samfile" > "$bamfile"
  
  # Sort BAM
  /home/shared/samtools-1.12/samtools sort -@ 20 "$bamfile" -o "$sorted_bamfile"
  
  # Index sorted BAM
  /home/shared/samtools-1.12/samtools index -@ 20 "$sorted_bamfile"
done
```

```{r, engine='bash'}
find ../output/07-Apul-Hisat/*sorted.bam \
| xargs basename -s .sorted.bam | xargs -I{} \
/home/shared/stringtie-2.2.1.Linux_x86_64/stringtie \
-p 32 \
-eB \
-G ../data/Apulcra-genome.gff \
-o ../output/07-Apul-Hisat/{}.gtf \
../output/07-Apul-Hisat/{}.sorted.bam
```

```{r, engine='bash'}
python /home/shared/stringtie-2.2.1.Linux_x86_64/prepDE.py \
-i ../output/07-Apul-Hisat/list01.txt \
-g ../output/07-Apul-Hisat/gene_count_matrix.csv \
-t ../output/07-Apul-Hisat/transcript_count_matrix.csv
```

```{bash}
cp ../output/07-Apul-Hisat/gene_count_matrix.csv ../output/07-Apul-Hisat/Apul-gene_count_matrix.csv
```



