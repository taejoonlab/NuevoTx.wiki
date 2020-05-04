MODtree (Model Organism Database phylogeny tree) is a concise version of gene tree, used in NuevoTx for annotation. The goal of MODtree is to construct the reference based on high-quality model-organism gene annotation, for transcriptome-based gene annotation like AmphiBase. 
***
                     /------------------------------------------------------+ DROME*
             /-------+ Ecdysozoa
             |       \------------------------------------------------------+ CAEEL*
             |
             |       /------------------------------------------------------+ CIOIN
     /-------+ Bilateria
     |       |       |                      /-------------------------------+ ORYLA*
     |       |       |               /------+ Euteleosteomorpha
     |       |       |       /-------+ Neopterygii--------------------------+ TETNG*
     |       \-------+ Chordata      |
     |               |       |       \--------------------------------------+ DANRE*
     |               |       |
     |               |       |                              /---------------+ ANOCA*
     |               |       |                      /-------+ Sauria
     |               |       |                      |       \---------------+ CHICK
     |               \-------+ Vertebrata           |
    =+ Opisthokonta          |              /-------+ Amniota       /-------+ MOUSE*
     |                       |              |       |       /-------+ Rodentia
     |                       |              |       \-------+ Mammalia------+ RAT*
     |                       |       /------+ Tetrapoda     |
     |                       |       |      |               \---------------+ HUMAN*
     |                       \-------+ Sarcopterygii
     |                               |      \-------------------------------+ XENTR
     |                               |
     |                               \--------------------------------------+ LATCH
     |
     \----------------------------------------------------------------------+ YEAST*
***
# Gene Name Assignment

# Gene Ontology Annotation
1. Download GOA files using [MODtree/download-GOA.sh](https://github.com/taejoonlab/NuevoTx/blob/master/MODtree/download-GOA.sh)

# MODtree Construction from EggNOG 5.0

## Preparation
1. Download EggNOG (version 5.0) data using [MODtree/eggnog/download-ENOG50.sh](https://github.com/taejoonlab/NuevoTx/blob/master/MODtree/eggnog/download-ENOG50.sh). For animal species, I use '33208_Metazoa' group. 
1. Extract '.raw_alg.tar' file
1. Install the following program. I highly recommend to use [Bioconda](https://bioconda.github.io/) platform. 
   - diamond https://anaconda.org/bioconda/diamond
   - fasttree https://anaconda.org/bioconda/fasttree

## Extract MOD species data from EggNOG 5.0
1. Prepare [MODtree/eggnog/MODtree_ENOG50.gene_names.tsv.gz](https://github.com/taejoonlab/NuevoTx/blob/master/MODtree/eggnog/MODtree_ENOG50.gene_names.tsv.gz)
    - It is based on '33208_Metazoa' tax group of EggNOG 5.0. You can create your own by `$ grep 'BLAST_UniProt_GN' e5.sequence_aliases.tsv` if you use different tax group.
    - The `ENOG50-to-MODtree.py` script will use this file, so if you have your own, make sure that you move yours to the same path/filename.
1. Run [MODtree/eggnog/ENOG50-to-MODtree.py](https://github.com/taejoonlab/NuevoTx/blob/master/MODtree/eggnog/ENOG50-to-MODtree.py). 
    - 

## Add GENCODE and UniProt sequences
1. Download UniProt reference proteomes using [MODtree/eggnog/download-ENOG50.sh](https://github.com/taejoonlab/NuevoTx/blob/master/MODtree/download-uniprot.sh).
    - [MODtree/MODtree_species.txt](https://github.com/taejoonlab/NuevoTx/blob/master/MODtree/download-uniprot.sh)/MODtree_species.txt) file is also required.
## Revised gene tree