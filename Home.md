NuevoTx is a collection of scripts for post processing of de novo assembled transcripts. 

### (Optional) _De Novo_ Transcriptome Assembly

I prefer to use velvet + oases. I developed NuevoTx as a part of the genome project of _Xenopus laevis_, which has several thousands of duplicated genes from allotetraploidy. I tested Abyss-Trans, SOAPdenovo and Trinity, together with velvet+oases, and velvet+oases performed better than the others. So I keep using this pipeline for initial de novo assembly. But NuevoTx is mainly focusing on the step after the assembly, so other de novo transcriptome assembly results can be used. 

See [[VelvetOasesAssembly]] more details.

### Reducing the redundancy of assembled transcriptome

Combine all transcripts from the same sample (library), and remove all redundant sequences. 

### 6-frame translation and reference mapping

Translate non-redundant transcript sequences to 6-frame peptide sequences. 

### Make Final sequences

### Assign gene name from orthologous gene family
 
