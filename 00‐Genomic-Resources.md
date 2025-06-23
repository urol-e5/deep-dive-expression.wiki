
Here we will list out key species (corresponding to sub-efforts), describing them briefly and provide links to canonical genomic resources to use for analysis.

**TLDR: This is where we hope to have sequence files and genome feature files.**

D) Acropora pulchra

E) Porites evermanni

F) Pocillopora tuahiniensis


Table denoted samples for D, E, and F

| Sample Name*      | Species/Strain*      |
|-------------------|----------------------|
| POR-71-S1-TP2     | Porites evermanni    |
| POR-73-S1-TP2     | Porites evermanni    |
| POR-76-S1-TP2     | Porites evermanni    |
| POR-79-S1-TP2     | Porites evermanni    |
| POR-82-S1-TP2     | Porites evermanni    |
| POC-47-S1-TP2     | Pocillopora tuahiniensis|
| POC-48-S1-TP2     | Pocillopora tuahiniensis|
| POC-50-S1-TP2     | Pocillopora tuahiniensis|
| POC-53-S1-TP2     | Pocillopora tuahiniensis|
| POC-57-S1-TP2     | Pocillopora tuahiniensis|
| ACR-140-S1-TP2    | Acropora pulchra     |
| ACR-145-S1-TP2    | Acropora pulchra     |
| ACR-150-S1-TP2    | Acropora pulchra     |
| ACR-173-S1-TP2    | Acropora pulchra     |
| ACR-178-S1-TP2    | Acropora pulchra     |


| sRNA-seq Sample Name | Species/Strain        |
|----------------------|-----------------------|
| ACR-140-S1-TP2       | Acropora pulchra      |
| ACR-145-S1-TP2       | Acropora pulchra      |
| ACR-150-S1-TP2       | Acropora pulchra      |
| ACR-173-S1-TP2       | Acropora pulchra      |
| ACR-178-S1-TP2       | Acropora pulchra      |
| POC-47-S1-TP2        | Pocillopora tuahiniensis |
| POC-48-S1-TP2        | Pocillopora tuahiniensis |
| POC-50-S1-TP2        | Pocillopora tuahiniensis |
| POC-53-S1-TP2        | Pocillopora tuahiniensis |
| POC-57-S1-TP2        | Pocillopora tuahiniensis |
| POR-73-S1-TP2        | Porites evermanni     |
| POR-79-S1-TP2        | Porites evermanni     |
| POR-82-S1-TP2        | Porites evermanni     |

- Some samples failed QC and did not get sequenced for sRNA-seq.


---




# _Acropora pulchra_

<img width="260" alt="Screen Shot 2024-02-01 at 8 04 12 PM" src="https://github.com/urol-e5/deep-dive/assets/40968353/fbb36260-ddff-4b86-a1b7-d9ed4a754556">

>Characters: Colonies are arborescent with cylindrical branches but may be corymbose, with horizontally fused basal branches which have upturned ends. They may form stands more than 5 metres across. Branches are smaller than those of the large staghorn Acropora species. Radial corallites are of mixed sizes, with projecting lower lips.
>
>Colour: Pale to dark brown or blue, often with pale blue tips.
>
>Similar Species: May superficially resemble _Acropora muricata_ and _A. yongei_, but radial corallites are distinctive. _Acropora aspera_ has similar radial corallites but these are much larger and more scale-like. See also _A. loisetteae_.
>
>Habitat: Usually restricted to shallow back-reef margins.
>
>Abundance: Usually uncommon but may be a dominant species. 

## Genomic Resources 

see also:

### Genome: 

- `Apulcra-genome.fa`: `https://gannet.fish.washington.edu/seashell/bu-github/deep-dive-expression/D-Apul/data/Apulcra-genome.fa`

```
Number of sequences: 174 
Total base pairs: 518313916 
GC content: 39.05%
Average sequence length: 2978815.61 bp
```

- `Apulcra-genome.gff` -  https://gannet.fish.washington.edu/seashell/bu-github/deep-dive-expression/D-Apul/data/Apulcra-genome.gff

- `Apulchra-genome.gtf` - https://gannet.fish.washington.edu/seashell/bu-github/deep-dive-expression/D-Apul/data/Apulchra-genome.gtf

### UTRs

- `Apul.GFFannotation.3UTR_1kb_corrected.gff` - https://github.com/urol-e5/deep-dive-expression/raw/refs/heads/main/D-Apul/output/15-Apul-annotate-UTRs/Apul.GFFannotation.3UTR_1kb_corrected.gff

- `Apul.GFFannotation.5UTR_1kb_corrected.gff` - https://github.com/urol-e5/deep-dive-expression/raw/refs/heads/main/D-Apul/output/15-Apul-annotate-UTRs/Apul.GFFannotation.5UTR_1kb_corrected.gff

UTR regions defined as 1kb preceding/following the mRNA and manually identified. See details in [`15-Apul-annotate-UTRs.Rmd`](https://github.com/urol-e5/deep-dive-expression/blob/main/D-Apul/code/15-Apul-annotate-UTRs.Rmd)

### Transcripts



### Protein

- `Apulchra-genome.pep.faa` - https://raw.githubusercontent.com/urol-e5/deep-dive-expression/main/D-Apul/data/Apulchra-genome.pep.faa

### miRNA

- `Apul_mature.fasta` - https://github.com/urol-e5/deep-dive-expression/blob/main/D-Apul/output/11-Apul-sRNA-ShortStack_4.1.0-pulchra_genome/Apul_ShortStack_4.1.0_mature.fasta

- `Apul_mature.gff3` - https://github.com/urol-e5/deep-dive-expression/blob/main/D-Apul/output/11-Apul-sRNA-ShortStack_4.1.0-pulchra_genome/Apul_ShortStack_4.1.0_mature.gff3

- `Apul_star.fasta` - https://github.com/urol-e5/deep-dive-expression/blob/main/D-Apul/output/11-Apul-sRNA-ShortStack_4.1.0-pulchra_genome/Apul_ShortStack_4.1.0_star.fasta

- `Apul_star.gff3` - https://github.com/urol-e5/deep-dive-expression/blob/main/D-Apul/output/11-Apul-sRNA-ShortStack_4.1.0-pulchra_genome/Apul_ShortStack_4.1.0_star.gff3

- `Apul_precursor.fasta` - https://github.com/urol-e5/deep-dive-expression/blob/main/D-Apul/output/11-Apul-sRNA-ShortStack_4.1.0-pulchra_genome/Apul_ShortStack_4.1.0_precursor.fasta

- `Apul_precursor.gff3` - https://github.com/urol-e5/deep-dive-expression/blob/main/D-Apul/output/11-Apul-sRNA-ShortStack_4.1.0-pulchra_genome/Apul_ShortStack_4.1.0_precursor.gff3


### lncRNA 



- `Apul-lncRNA.gtf` - https://raw.githubusercontent.com/urol-e5/deep-dive-expression/refs/heads/main/D-Apul/output/31-Apul-lncRNA/Apul-lncRNA.gtf

`9ee2ed68f306e96a50737aa9eed618c4  ../output/31-Apul-lncRNA/Apul-lncRNA.gtf`

- `Apul_lncRNA.fasta` - https://raw.githubusercontent.com/urol-e5/deep-dive-expression/refs/heads/main/D-Apul/output/31-Apul-lncRNA/Apul-lncRNA.fasta

`7e43adb7cd8b3fc34ac062d9cdc8a320  ../output/31-Apul-lncRNA/Apul-lncRNA.fasta`


---

# Porites evermanni

![porites-evermanni](https://github.com/urol-e5/deep-dive/assets/40968353/36e1eefd-0244-456b-8536-9a1d743b3034)

_[from CORALS of the World](http://www.coralsoftheworld.org/species_factsheets/species_factsheet_summary/porites-evermanni/)_

>Characters: Colonies are massive with a tendency to form columns. Tentacles are usually extended during the day.
>
>Colour: Usually mustard, sometimes brown.
>
>Similar Species: Readily distinguished by extended polyps giving colonies a distinctive colour and a furry appearance. Corallites are similar to those of _Porites australiensis_ and _P. columnaris_.
>
>Habitat: Shallow protected reef environments, especially lagoons.
>
>Abundance: Usually uncommon.


## Genomic Resources

see also:

<https://github.com/urol-e5/deep-dive/issues/21>


### Genome:

- Porites_evermanni_v1.fa: https://gannet.fish.washington.edu/seashell/snaps/Porites_evermanni_v1.fa : downloaded https://www.genoscope.cns.fr/corals/genomes.html on 062923

- md5: `8e58bf0417bab85a2882f95fb2e8bb56`


- `Porites_evermanni_validated.gff3`: https://raw.githubusercontent.com/urol-e5/deep-dive-expression/b0290e08af4eaeed30d74a758965debef6111801/E-Peve/data/Porites_evermanni_validated.gff3


  - Code: [`00.00-genome-GFF-formatting.Rmd`](https://github.com/urol-e5/deep-dive-expression/blob/b0290e08af4eaeed30d74a758965debef6111801/E-Peve/code/00.00-genome-GFF-formatting.Rmd) (commit: `b0290e0`)

- `Porites_evermanni_validated.gtf`: https://github.com/urol-e5/deep-dive-expression/blob/b0290e08af4eaeed30d74a758965debef6111801/E-Peve/data/Porites_evermanni_validated.gtf


  - Code [`00.00-genome-GFF-formatting.Rmd`](https://github.com/urol-e5/deep-dive-expression/blob/b0290e08af4eaeed30d74a758965debef6111801/E-Peve/code/00.00-genome-GFF-formatting.Rmd) (commit: `b0290e0`)

### UTRs

- `Peve.GFFannotation.3UTR_1kb_corrected.gff` - https://github.com/urol-e5/deep-dive-expression/raw/refs/heads/main/E-Peve/output/16-Peve-annotate-UTRs/Peve.GFFannotation.3UTR_1kb_corrected.gff

- `Peve.GFFannotation.5UTR_1kb_corrected.gff` - https://github.com/urol-e5/deep-dive-expression/raw/refs/heads/main/E-Peve/output/16-Peve-annotate-UTRs/Peve.GFFannotation.5UTR_1kb_corrected.gff

UTR regions defined as 1kb preceding/following the mRNA and manually identified. See details in [`16-Peve-annotate-UTRs.Rmd`](https://github.com/urol-e5/deep-dive-expression/blob/main/E-Peve/code/16-Peve-annotate-UTRs.Rmd)

### Transcripts 

- `Porites_evermanni_CDS.fasta` - https://gannet.fish.washington.edu/kdurkin1/deep-dive/E-Peve/data/Porites_evermanni_CDS.fasta

Constructed by extracting and aligning all CDS sequences from the gff `Porites_evermanni_v1.annot.gff` (https://gannet.fish.washington.edu/kdurkin1/deep-dive/E-Peve/data/Porites_evermanni_v1.annot.gff, downloaded from https://www.genoscope.cns.fr/corals/genomes.html March 11, 2022) with scaffold `Porites_evermanni_v1.fa` (https://gannet.fish.washington.edu/kdurkin1/deep-dive/E-Peve/data/Porites_evermanni_v1.fa, downloaded from https://www.genoscope.cns.fr/corals/genomes.html March 11, 2022). 
Code for transcripts fasta construction here: https://github.com/urol-e5/deep-dive/blob/main/E-Peve/code/12-Peve-RNAseq-kallisto.md

### miRNA

- `Peve_mature.fasta - https://github.com/urol-e5/deep-dive-expression/blob/main/E-Peve/output/05-Peve-sRNA-ShortStack_4.1.0/Peve_ShortStack_4.1.0_mature.fasta

- `Peve_mature.gff3` - https://github.com/urol-e5/deep-dive-expression/blob/main/E-Peve/output/05-Peve-sRNA-ShortStack_4.1.0/Peve_ShortStack_4.1.0_mature.gff3

- `Peve_star.fasta` - https://github.com/urol-e5/deep-dive-expression/blob/main/E-Peve/output/05-Peve-sRNA-ShortStack_4.1.0/Peve_ShortStack_4.1.0_star.fasta

- `Peve_star.gff3` - https://github.com/urol-e5/deep-dive-expression/blob/main/E-Peve/output/05-Peve-sRNA-ShortStack_4.1.0/Peve_ShortStack_4.1.0_star.gff3

- `Peve_precursor.fasta` - https://github.com/urol-e5/deep-dive-expression/blob/main/E-Peve/output/05-Peve-sRNA-ShortStack_4.1.0/Peve_ShortStack_4.1.0_precursor.fasta

- `Peve_precursor.gff3` - https://github.com/urol-e5/deep-dive-expression/blob/main/E-Peve/output/05-Peve-sRNA-ShortStack_4.1.0/Peve_ShortStack_4.1.0_precursor.gff3


### lncRNA

- `Peve-lncRNAs.fasta` - https://raw.githubusercontent.com/urol-e5/deep-dive-expression/refs/heads/main/E-Peve/output/17-Peve-lncRNA/Peve-lncRNA.fasta

`e059cb62bd600a2ebf9193878a1c6420  ../output/17-Peve-lncRNA/Peve-lncRNA.fasta`

- `Peve-lncRNA.gtf` - https://raw.githubusercontent.com/urol-e5/deep-dive-expression/refs/heads/main/E-Peve/output/17-Peve-lncRNA/Peve-lncRNA.gtf

`91f6bd568f14f5e3705cc83327f65256  ../output/17-Peve-lncRNA/Peve-lncRNA.gtf`

### Proteins

- Porites_evermanni_v1.annot.pep.fa: https://gannet.fish.washington.edu/seashell/snaps/Porites_evermanni_v1.annot.pep.fa : downloaded https://www.genoscope.cns.fr/corals/genomes.html on 062923

- md5: `3fce204309b6bd6fc03370512f1d81a9`

---

# Pocillopora tuahiniensis
<img src="https://github.com/urol-e5/deep-dive/assets/5198996/34a11ec3-51e1-4861-a461-57bfa50149b5" alt="description" width="300"/>

_[Johnston et al 2023](https://www.biotaxa.org/Zootaxa/article/view/zootaxa.5369.1.5)_

>Characters: The corallum is hemispherical and the branches are fairly evenly spaced, separated by ap- proximately 1–2 cm. Branches are straight and robust, and most branches ramify. Verrucae are evenly distributed and are equal in size and shape, approximately 1 mm. Verrucae are not verrucose at their tips, but rather are jagged and crown shaped.
>
>Colour: Colonies may be brown, pink, or pale yellow, and like many Pocil- lopora species, have pigment concentrated in the oral opening of the polyps, forming a dark ring. .
>
>Sister Species: _Pocillopora verrucosa_, which has relatively prominent verrucae.
>
>Habitat: Shallow reef environments to deep forereef.
>
>Abundance: Common on lagoon and forereef.


## Genomic Resources from other Pocillopora species

### Genome
- [https://owl.fish.washington.edu/halfshell/genomic-databank/Pocillopora_meandrina_HIv1.assembly.fasta](https://owl.fish.washington.edu/halfshell/genomic-databank/Pocillopora_meandrina_HIv1.assembly.fasta)
    - Downloaded 20230519: <http://cyanophora.rutgers.edu/Pocillopora_meandrina/>

### Genes

- `Pocillopora_meandrina_HIv1.genes-validated.gff3`: https://github.com/urol-e5/deep-dive-expression/raw/f62c6d01e04ef0007f2f53af84181481d64d29c1/F-Ptuh/data/Pocillopora_meandrina_HIv1.genes-validated.gff3

  - Code: [`00.00-genome-GFF-formatting.Rmd`](https://github.com/urol-e5/deep-dive-expression/blob/616189c93aece1c961ae2212368e80ea8c0cc860/F-Ptuh/code/00.00-genome-GFF-formatting.Rmd) (commit: `616189c`)

- `Pocillopora_meandrina_HIv1.genes-validated.gtf`: https://github.com/urol-e5/deep-dive-expression/raw/f62c6d01e04ef0007f2f53af84181481d64d29c1/F-Ptuh/data/Pocillopora_meandrina_HIv1.genes-validated.gtf

  - Code: [`00.00-genome-GFF-formatting.Rmd`](https://github.com/urol-e5/deep-dive-expression/blob/616189c93aece1c961ae2212368e80ea8c0cc860/F-Ptuh/code/00.00-genome-GFF-formatting.Rmd) (commit: `616189c`)

### UTRs

- `Ptuh.GFFannotation.3UTR_1kb_corrected.gff` - https://github.com/urol-e5/deep-dive-expression/raw/refs/heads/main/F-Ptuh/output/16-Ptuh-annotate-UTRs/Ptuh.GFFannotation.3UTR_1kb_corrected.gff

- `Ptuh.GFFannotation.5UTR_1kb_corrected.gff` - `https://github.com/urol-e5/deep-dive-expression/raw/refs/heads/main/F-Ptuh/output/16-Ptuh-annotate-UTRs/Ptuh.GFFannotation.5UTR_1kb_corrected.gff

UTR regions defined as 1kb preceding/following the mRNA and manually identified. See details in [`16-Ptuh-annotate-UTRs.Rmd`](https://github.com/urol-e5/deep-dive-expression/blob/main/F-Ptuh/code/16-Ptuh-annotate-UTRs.Rmd)

### Transposable Elements via Repeat Masker
(https://github.com/urol-e5/deep-dive/issues/4)

  - https://gannet.fish.washington.edu/Atumefaciens/20230526-pmea-repeatmasker-Pocillopora_meandrina_HIv1.assembly/Pocillopora_meandrina_HIv1.assembly.fasta.out.gff

### Transcripts 

   - `Pocillopora_meandrina_HIv1.genes.cds.fna` - https://gannet.fish.washington.edu/acropora/E5-deep-dive/Transcripts/Pocillopora_meandrina_HIv1.genes.cds.fna; (http://cyanophora.rutgers.edu/Pocillopora_meandrina/)

### miRNA

- `Ptuh_mature.fasta` - https://github.com/urol-e5/deep-dive-expression/blob/main/F-Ptuh/output/05-Ptuh-sRNA-ShortStack_4.1.0/Ptuh_ShortStack_4.1.0_mature.fasta

- `Ptuh_mature.gff3` - https://github.com/urol-e5/deep-dive-expression/blob/main/F-Ptuh/output/05-Ptuh-sRNA-ShortStack_4.1.0/Ptuh_ShortStack_4.1.0_mature.gff3

- `Ptuh_star.fasta` - https://github.com/urol-e5/deep-dive-expression/blob/main/F-Ptuh/output/05-Ptuh-sRNA-ShortStack_4.1.0/Ptuh_ShortStack_4.1.0_star.fasta

- `Ptuh_star.gff3` - https://github.com/urol-e5/deep-dive-expression/blob/main/F-Ptuh/output/05-Ptuh-sRNA-ShortStack_4.1.0/Ptuh_ShortStack_4.1.0_star.gff3

- `Ptuh_precursor.fasta` - https://github.com/urol-e5/deep-dive-expression/blob/main/F-Ptuh/output/05-Ptuh-sRNA-ShortStack_4.1.0/Ptuh_ShortStack_4.1.0_precursor.fasta

- `Ptuh_precursor.gff3` - https://github.com/urol-e5/deep-dive-expression/blob/main/F-Ptuh/output/05-Ptuh-sRNA-ShortStack_4.1.0/Ptuh_ShortStack_4.1.0_precursor.gff3


### lncRNA

- `Ptuh-lncRNA.fasta` - https://raw.githubusercontent.com/urol-e5/deep-dive-expression/refs/heads/main/F-Ptuh/output/17-Ptuh-lncRNA/Ptuh-lncRNA.fasta

`bffa1a25be05ef32860e320a0938da2b  Ptuh-lncRNA.fasta`

- `Ptuh-lncRNA.gtf` - https://raw.githubusercontent.com/urol-e5/deep-dive-expression/refs/heads/main/F-Ptuh/output/17-Ptuh-lncRNA/Ptuh-lncRNA.gtf

`6f4d61da8a2b538802e9f9d450f76460  ../output/17-Ptuh-lncRNA/Ptuh-lncRNA.gtf`




### Protein

- Pocillopora_meandrina_HIv1.genes.pep.faa - https://gannet.fish.washington.edu/seashell/snaps/Pocillopora_meandrina_HIv1.genes.pep.faa
Downloaded 20230623: <http://cyanophora.rutgers.edu/Pocillopora_meandrina/>

- md5 `85109775369ecd9699bd2251e86ca630`




