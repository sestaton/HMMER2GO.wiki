The script below will fetch the latest _Arabidopsis thaliana_ coding sequences and run the full analysis. In order, that would be 1) finding the longest ORF for each sequence and translating them, 2) searching the translated ORFs for domain matches, 3) downloading the protein domain to GO term mappings, and finally 4) tabulating the type and number of GO terms for each sequence.

```bash
 #!/bin/bash

cd `pwd`

Athal_cdnacmp=Arabidopsis_thaliana.TAIR10.22.cdna.all.fa.gz
Athal_cdna=$(echo ${Athal_cdnacmp%.*})
Athal_base=$(echo ${Athal_cdna} | sed 's/\.fa//')
Athal_orfs=${Athal_base}_orfs.faa
pfam_out=${Athal_base}_orfs_Pfam-A.tblout
pfam_GO=${Athal_base}_orfs_Pfam-A_GO.tsv
pfam2go=pfam2go
pfam_db=/db/pfam/latest/Pfam-A.hmm # Edit to the location of the models you want to use

wget -O $Athal_cdnacmp http://ftp.gramene.org/release41/data/fasta/arabidopsis_thaliana/cdna/$Athal_cdnacmp
gzip -dc $Athal_cdnacmp | sed 's/\./_/g' > $Athal_cdna

## Get longest ORF for each cDNA
hmmer2go getorf -i $Athal_cdna -o $Athal_orfs

## Find domain matches
hmmer2go search -i $Athal_orfs -d $pfam_db

## Get latest Pfam -> GO mappings
hmmer2go fetchmap -o $pfam2go

## Find Pfam -> GO term mapping
hmmer2go mapterms -i $pfam_out -p $pfam2go -o $pfam_GO --map
```

This script will take about one day to run (more specifically, it took ~17 hours on my machine), so use `nohup` or your queuing system. Note that you will have to edit line 12 above and add the location of the Pfam HMM models you want to use. The expected output should be:

    25876 query sequences with 116227 GO terms mapped in file Arabidopsis_thaliana_GOterm_mapping.tsv.



