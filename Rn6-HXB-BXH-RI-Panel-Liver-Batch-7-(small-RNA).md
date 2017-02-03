Rn6 RI Panel - Batch 7 (Liver) SmallRNA RNA-Seq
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
| HXB18-1 |  39,774,482 |
| HXB21-1 |  31,052,507 |
| HXB2-1 |  34,860,193 |
| HXB29-1 |  36,650,116 |
| HXB31-1 |  43,112,862 |
| HXB5-1 |  31,430,643 |
 
Total Number of Read Fragments:  216,880,803   
Average Number of Reads Per Sample: 36,146,801       



3. Characterize Trimmed Reads - DONE
---------------

Trimmed Reads/Read Fragments
---------------------------

| sample  | Number of Read Fragments | Average Read Fragment Length After Trimming | Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:-------:|:--------------------------:|:------------------------:|:-----------------------------------------------------------------:|:------------------------------------------------------------------:|
| HXB18-1 |  39,774,482  | 40.4 |  37,401,669  |  94.0 |
| HXB21-1 |  31,052,507  | 32.1 |  24,788,647  |  79.8 |
| HXB2-1 |  34,860,193  | 41.5 |  32,956,327  |  94.5 |
| HXB29-1 |  36,650,116  | 38.7 |  34,310,947  |  93.6 |
| HXB31-1 |  43,112,862  | 39.2 |  39,745,184  |  92.2 |
| HXB5-1 |  31,430,643  | 33.6 |  25,869,567  |  82.3 |

Total Number of Read Fragments After Trimming: 195,072,341     
Average Number of Reads Per Sample After Trimming: 32,512,057   

4. Clean rRNA Reads - running
---------------
``alignBatch.pbs``


Cleaned Reads/Read Fragments
---------------------------


| Sample  | Number of Reads After Trimming | Number of Reads Aligned to rRNA | Percent of Reads Aligned to rRNA | Number of Reads NOT Aligned to rRNA |
|:-------:|:-----------------------------------------:|:---------------------------------------------------------------------:|:-------------------------------------------:|:----------------------------------------------:|