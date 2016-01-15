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
/storage/mahaffey/BNLx.SHR.Heart.smallRNA/trimCutAdapt.pbs
```

Trimmed Reads/Read Fragments
---------------------------

| sample  | Number of Read Fragments | Average Read Fragment Length After Trimming| Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:-------:|:------------------------:|:------------------------------------------:|:----------------------------------------------:|:---------------------------------------:|
| BNLx1 |  34,453,707  | 33.29 |  31,887,443  |  92.6 |
| BNLx2 |  39,522,215  | 35.43 |  35,360,348  |  89.5 |
| BNLx3 |  42,963,408  | 37.53 |  38,417,590  |  89.4 |
| BNLx4 |  31,742,668  | 36.74 |  24,845,651  |  78.3 |
| SHR1 |  36,157,840  | 35.46 |  33,864,695  |  93.7 |
| SHR2 |  31,249,257  | 36.18 |  28,831,677  |  92.3 |
| SHR3 |  36,320,213  | 33.15 |  28,339,451  |  78.0 |
| SHR4 |  47,431,045  | 34.77 |  28,473,921  |  60.0 |

Total Number of Read Fragments After Trimming:   250,020,776    
Average Number of Paired End Reads Per Sample After Trimming:  31,252,597  

3. Align rRNA - DONE
--------------------
```
/storage/mahaffey/BNLx.SHR.Heart.smallRNA/alignBatch.sh
```

rRNA Aligned Reads/Read Fragments
---------------------------

| Sample  | Number of fragments After Trimming | Number of read fragments aligned to rRNA | Percent of read fragments aligned to rRNA | Number of read fragments NOT Aligned to rRNA |
|:-------:|:-----------------------------------------:|:---------------------------------------------------------------------:|:-------------------------------------------:|:----------------------------------------------:|
| BNLx1 |  31,887,443  |  864,262  | 2.71 |  31,023,181 |
| BNLx2 |  35,360,348  |  695,745  | 1.97 |  34,664,603 |
| BNLx3 |  38,417,590  |  1,077,017  | 2.80 |  37,340,573 |
| BNLx4 |  24,845,651  |  596,778  | 2.40 |  24,248,873 |
| SHR1 |  33,864,695  |  729,901  | 2.16 |  33,134,794 |
| SHR2 |  28,831,677  |  715,029  | 2.48 |  28,116,648 |
| SHR3 |  28,339,451  |  785,661  | 2.77 |  27,553,790 |
| SHR4 |  28,473,921  |  505,390  | 1.77 |  27,968,531 |


4. Align Genome - DONE
--------------------

5. MirDeep - DONE
--------------------

6. Align to Novel/Known unified list of miRNA Precursors - DONE
--------------------


