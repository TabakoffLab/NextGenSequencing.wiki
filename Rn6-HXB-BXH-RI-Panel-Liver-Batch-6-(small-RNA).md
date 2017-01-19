Rn6 RI Panel - Batch 6 (Liver) Small RNA RNA-Seq
========================================================

1. Count/Trim/Count Files 
---------------
``trim_hisat.pbs``

2. Summarize number of reads sent for each sample - computed by trim.pbs
-------------------------------------------------

Raw Reads/Read Fragments
---------------------------

| sample  | Number of Read Fragments |
|:-------:|:------------------------:|
| [BN-LX-3 R1] (NextGenSequencing/blob/master/Rat.RI.Liver.totalRNA.batch6/BN-LX-3-liver-total-RNA_S46_L008_R1_001_fastqc.html) | |
| BN-LX-3 R2 | |

 
Total Number of Read Fragments:       
Average Number of Reads Per Sample:     



3. Characterize Trimmed Reads - DONE
---------------

Trimmed Reads/Read Fragments
---------------------------

| sample  | Number of Read Fragments | Average Read Fragment Length After Trimming | Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:-------:|:--------------------------:|:------------------------:|:-----------------------------------------------------------------:|:------------------------------------------------------------------:|



Total Number of Read Fragments After Trimming:    
Average Number of Reads Per Sample After Trimming:  

4. Clean rRNA Reads - DONE
---------------
``alignBatch.pbs``


Cleaned Reads/Read Fragments
---------------------------


| Sample  | Number of Reads After Trimming | Number of Reads Aligned to rRNA | Percent of Reads Aligned to rRNA | Number of Reads NOT Aligned to rRNA |
|:-------:|:-----------------------------------------:|:---------------------------------------------------------------------:|:-------------------------------------------:|:----------------------------------------------:|