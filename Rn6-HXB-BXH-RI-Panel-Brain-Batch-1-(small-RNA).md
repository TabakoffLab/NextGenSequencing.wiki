Rn6 RI Panel - Batch 1 (Brain) Small RNA RNA-Seq
========================================================

1. Prep Files 
---------------
```
gunzip -dc filepart_001.fastq.gz >> ../sample_L_R1.fastq
gunzip -dc filepart_002.fastq.gz >> ../sample_L_R1.fastq
...
gzip sample_L_R1.fastq
scp cherry-creek
```
2.
```
qsub trim.pbs
```

3. Summarize number of reads sent for each sample - computed by trim.pbs
-------------------------------------------------

Raw Reads/Read Fragments
---------------------------

| sample  | Number of Read Fragments |
|:-------:|:------------------------:|
| HXB2_1 |  25,255,454 |
| HXB2_2 |  22,320,696 |
| HXB2_3 |  18,502,047 |
| HXB25_1 |  19,437,929 |
| HXB25_2 |  28,123,526 |
| HXB25_3 |  23,206,335 |

 
Total Number of Read Fragments:    136,845,987   
Average Number of Reads Per Sample:  22,807,665   



4. Characterize Trimmed Reads - DONE
---------------

Trimmed Reads/Read Fragments
---------------------------

| sample  | Number of Read Fragments | Average Read Fragment Length After Trimming | Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:-------:|:--------------------------:|:------------------------:|:-----------------------------------------------------------------:|:------------------------------------------------------------------:|
| HXB2_1 |  25,255,454  | 37.4 |  20,031,884  | 79.3 |
| HXB2_2 |  22,320,696  | 44.9 |  19,884,056  | 89.1 |
| HXB2_3 |  18,502,047  | 44.2 |  17,213,314  | 93.0 |
| HXB25_1 |  19,437,929  | 44.5 |  17,772,113  | 91.4 |
| HXB25_2 |  28,123,526  | 44.3 |  24,043,373  | 85.5 |
| HXB25_3 |  23,206,335  | 44.8 |  20,728,137  | 89.3 |


Total Number of Read Fragments After Trimming:  119,672,877  
Average Number of Reads Per Sample After Trimming:  19,945,480   