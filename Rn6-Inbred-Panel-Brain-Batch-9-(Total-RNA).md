Rn6 Inbred Panel - Batch 9 (Brain) Total RNA RNA-Seq
========================================================

1. Determine number of reads sent for each sample - DONE
-------------------------------------------------

Raw Reads/Read Fragments
---------------------------

| sample  | Number of Paired-End Reads | Number of Read Fragments |
|:-------:|:--------------------------:|:------------------------:|
| Cop_1 |  70,984,992  |  141,969,984 |
| F344_1 |  87,973,510  |  175,947,020 |
| LEW_1 |  67,317,860  |  134,635,720 |
| SHRSP_1 |  57,689,486  |  115,378,972 |

Total Number of Paired End Reads: 283,965,848      
Total Number of Read Fragments: 567,931,696       
Average Number of Paired End Reads Per Sample: 70,991,462      

2. Trim reads for adaptors and for quality - DONE
---------------

```
trim_hisat.pbs
```


3. Characterize Trimmed Reads - DONE
---------------

Trimmed Reads/Read Fragments
---------------------------

| sample  | Number of Paired-End Reads | Number of Read Fragments | Average Read Fragment Length After Trimming (first read fragment) | Average Read Fragment Length After Trimming (second read fragment) | Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:-------:|:--------------------------:|:------------------------:|:-----------------------------------------------------------------:|:------------------------------------------------------------------:|:---------------------------------------:|:------------------------------------------------------:|
| Cop_1 |  70,984,992  |  141,969,984  | 98.5 | 98.7 |  141,819,640  | 99.9 |
| F344_1 |  87,973,510  |  175,947,020  | 96.2 | 96.6 |  175,724,430  | 99.9 |
| LEW_1 |  67,317,860  |  134,635,720  | 95.5 | 94.7 |  134,388,582  | 99.8 |
| SHRSP_1 |  57,689,486  |  115,378,972  | 99.3 | 99.2 |  115,181,360  | 99.8 |


Total Number of Paired End Reads After Trimming: 283,557,006       
Total Number of Read Fragments After Trimming: 567,114,012      
Average Number of Paired End Reads Per Sample After Trimming: 70,889,252      

4. Align to ribosomal RNA *- DONE
---------------------------
```
alignBatch.pbs
```
*re-aligned calling alignrRNA_bowtie2.sh instead of alignrRNA_hisat.sh

Proportion of Reads Aligned to rRNA*
-----------------------------------
*alignment with Bowtie2 after problems with Hisat2 alignment to rRNA.

| Sample  | Number of Paired-End Reads After Trimming | Number of Paired-End Reads with at Least One Fragment Aligned to rRNA | Percent of Paired-End Reads Aligned to rRNA | Number of Paired-End Reads NOT Aligned to rRNA |
|:-------:|:-----------------------------------------:|:---------------------------------------------------------------------:|:-------------------------------------------:|:----------------------------------------------:|
| Cop_1 |  70,984,992  |  1,663,978  | 2.3 |  69,321,014 |
| F344_1 |  87,973,510  |  82,135,100  | 93.4 |  5,838,410 |
| LEW_1 |  67,317,860  |  60,632,301  | 90.1 |  6,685,559 |
| SHRSP_1 |  57,689,486  |  43,206,104  | 74.9 |  14,483,382 |
 
  
Total Number of Paired End Reads After Trimming: 96,328,365     
Average Number of Paired End Reads Per Sample After Trimming: 24,082,091       

5. RSEM - Quantitation (Strain Specific Ensembl Transcriptome) - DONE
------------------
6. RSEM - Quantitation (Strain Specific Reconstructed Transcriptome) - DONE
------------------