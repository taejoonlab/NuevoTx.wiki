# MODtree based on ensembl-compara (version 100)

## Procedures
1. Download ensembl-compara data files (/MODtree/download-ens_compara.sh). 
```
ENS_VERSION="100"

wget http://ftp.ensembl.org/pub/release-$ENS_VERSION/compara/species_trees/vertebrates_species-tree_Ensembl.nh
wget -O "vertebrates_species-tree_NCBI_Taxonomy.nh" http://ftp.ensembl.org/pub/release-$ENS_VERSION/compara/species_trees/vertebrates_species-tree_NCBI%20Taxonomy.nh
wget http://ftp.ensembl.org/pub/release-$ENS_VERSION/emf/ensembl-compara/homologies/Compara.$ENS_VERSION.protein_default.aa.fasta.gz
wget http://ftp.ensembl.org/pub/release-$ENS_VERSION/emf/ensembl-compara/homologies/Compara.$ENS_VERSION.protein_default.cds.fasta.gz
wget http://ftp.ensembl.org/pub/release-$ENS_VERSION/emf/ensembl-compara/homologies/Compara.$ENS_VERSION.protein_default.nh.emf.gz
```
2. Extract sequences for MODtree species (/MODtree/ens_compara-to-MODtree.py). It should be noted that the family ID is re-assigned (different to EnsEMBL gene family ID). 
3. Map GENCODE longest protein sequences (R37 for human, v26 for mouse) against this database using DIAMOND. 
4. Assign GENCODE sequences into EnsEMBL MODtree family. If there is identical human/mouse proteins, a redundant sequence is removed.
5. Run all-against-all search using DIAMOND. 
6. Assign gene family features.
> * 'trv': a gene family composed of genes starting with 'TRAV', 'TRBV', 'TRDV', 'TRGV'
> * 'igv': a gene family composed of genes starting with 'IGHV', 'IGLV'
> * 'or': a gene family composed of genes starting with 'OLFR', 'VMN1R', 'VMN2R', 'OLFC', 'OLFM'
> * 'single': a gene family composed of genes from a single species. 
> * 'noname': a gene family without a gene with annotation (gene name).
> * 'many': a gene family composed of more than 100 genes. 
> * All other remaining gene families are called as 'good'. 

## Statistics for species
<pre>  24977 DANRE
  23468 ORYLA
  22446 MOUSE
  21966 RAT
  20209 HUMAN
  19588 XENTR
  19395 LATCH
  19310 TETNI
  18394 CALMI
  18240 ANOCA
  16770 CHICK
  13536 CAEEL
  12034 CIOIN
  10095 DROME
   9971 PETMA
   3754 YEAST</pre>