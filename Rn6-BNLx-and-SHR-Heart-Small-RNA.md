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


Total Number of Read Fragments After Trimming:       
Average Number of Paired End Reads Per Sample After Trimming:    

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


