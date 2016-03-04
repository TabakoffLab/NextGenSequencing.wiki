# RN6 BNLx/SHR Heart Small RNA
## Description

1. Raw Counts - DONE
--------------------
Counted by the trimming script for smallRNA.

Raw Reads/Read Fragments
---------------------------

| sample  | Number of Read Fragments |
|:-------:|:------------------------:|
| BNLx1 |  34,453,707 |
| BNLx2 |  39,522,215 |
| BNLx3 |  42,963,408 |
| BNLx4 |  31,742,668 |
| SHR1 |  36,157,840 |
| SHR2 |  31,249,257 |
| SHR3 |  36,320,213 |
| SHR4 |  47,431,045 |


Total Number of Read Fragments:  299,840,353  
Average Number of Paired End Reads Per Sample:  37,480,044  


2. Trimming - DONE
--------------------
```
/storage/mahaffey/BNLx.SHR.Heart.smallRNA/trimCutAdapt18.pbs
```

Trimmed Reads/Read Fragments
---------------------------

| sample  | Number of Read Fragments | Average Read Fragment Length After Trimming| Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:-------:|:------------------------:|:------------------------------------------:|:----------------------------------------------:|:---------------------------------------:|
| BNLx1 |  34,453,707  | 33.10 |  32,309,129  |  93.8 |
| BNLx2 |  39,522,215  | 35.24 |  35,764,375  |  90.5 |
| BNLx3 |  42,963,408  | 37.35 |  38,786,805  |  90.3 |
| BNLx4 |  31,742,668  | 36.56 |  25,097,684  |  79.1 |
| SHR1 |  36,157,840  | 35.29 |  34,214,158  |  94.6 |
| SHR2 |  31,249,257  | 36.01 |  29,118,578  |  93.2 |
| SHR3 |  36,320,213  | 32.96 |  28,716,475  |  79.1 |
| SHR4 |  47,431,045  | 34.52 |  28,923,971  |  61.0 |

Total Number of Read Fragments After Trimming:  252,931,175     
Average Number of Reads Per Sample After Trimming: 31,616,397   

3. Align rRNA - DONE
--------------------
```
/storage/mahaffey/BNLx.SHR.Heart.smallRNA/alignBatch.sh
```

rRNA Aligned Reads/Read Fragments
---------------------------

| Sample  | Number of fragments After Trimming | Number of read fragments aligned to rRNA | Percent of read fragments aligned to rRNA | Number of read fragments NOT Aligned to rRNA |
|:-------:|:-----------------------------------------:|:---------------------------------------------------------------------:|:-------------------------------------------:|:----------------------------------------------:|
| BNLx1 |  32,309,129  |  920,038  | 2.85 |  31,389,091 |
| BNLx2 |  35,764,375  |  733,504  | 2.05 |  35,030,871 |
| BNLx3 |  38,786,805  |  1,128,475  | 2.91 |  37,658,330 |
| BNLx4 |  25,097,684  |  623,876  | 2.49 |  24,473,808 |
| SHR1 |  34,214,158  |  755,823  | 2.21 |  33,458,335 |
| SHR2 |  29,118,578  |  743,546  | 2.55 |  28,375,032 |
| SHR3 |  28,716,475  |  827,571  | 2.88 |  27,888,904 |
| SHR4 |  28,923,971  |  536,445  | 1.85 |  28,387,526 |

Total Number of Read Fragments After removing rRNA:  246,661,897     
Average Number of Reads Per Sample After removing rRNA: 30,832,737  


4. Align Genome - DONE
--------------------

Genome Alignment Summary

| Parameter | BNLx reads | BNLx % | SHR reads | SHR % |
|:-------:|:------------------------:|:------------------------:|:------------------------:|:------------------------:|


5. MirDeep - DONE
--------------------

6. Align to Novel/Known unified list of miRNA Precursors - DONE
--------------------

miRNA (Precursor) Alignment Summary

|  | BNLx reads | BNLx % of input | BNLX % of mapped | SHR reads | SHR % of input | SHR % of mapped |
|:-------:|:------------------------:|:------------------------:|:------------------------:|:------------------------:|:------------------------:|:------------------------:|
| Input |  128,552,100  |  |  |  118,109,797  |  |  |
| Unmapped |  65,273,706  | 50.8 |  |  56,279,943  | 47.7 |  |
| Total Mapped |  63,278,394  | 49.2 | 100.0 |  61,829,854  | 52.3 | 100.0 |
| Mapped Once |  32,016,232  | 24.9 | 50.6 |  31,765,782  | 26.9 | 51.4 |
| Multiple Alignments |  31,262,162  | 24.3 | 49.4 |  30,064,072  | 25.5 | 48.6 |


7. Align to Novel/Known unified list of snoRNAs - DONE
--------------------

snoRNA Alignment Summary

|  | BNLx reads | BNLx % of input | BNLX % of mapped | SHR reads | SHR % of input | SHR % of mapped |
|:-------:|:------------------------:|:------------------------:|:------------------------:|:------------------------:|:------------------------:|:------------------------:|
| Input |  | | | | | |
| Mapped |   | | | | | |
| Multiple Alignments |    | | | | | |
| >20 Alignments |    | | | | | |

8. Align to Known misc small RNAs - waiting on strain specific fasta
------------------------