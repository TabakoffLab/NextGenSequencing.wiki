# RN6 BNLx/SHR Brain Small RNA
## Description

1. Raw Counts - DONE
--------------------
Counted by the trimming script for smallRNA.

Raw Reads/Read Fragments
---------------------------

| sample  | Number of Read Fragments |
|:-------:|:------------------------:|
| BNLx1 |  9,448,818 |
| BNLx2 |  25,103,528 |
| BNLx3 |  25,124,754 |
| SHR1 |  17,444,034 |
| SHR2 |  19,203,563 |
| SHR3 |  5,687 |

Total Number of Read Fragments: 96,330,384  
Average Number of Paired End Reads Per Sample: 16,055,064


2. Trimming - DONE
--------------------
```
/storage/mahaffey/BNLx.SHR.Brain.smallRNA/trimCutAdapt.pbs
```

Trimmed Reads/Read Fragments
---------------------------

| sample  | Number of Read Fragments | Average Read Fragment Length After Trimming| Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:-------:|:------------------------:|:------------------------------------------:|:----------------------------------------------:|:---------------------------------------:|
| BNLx1 |  9,448,818  | 29.4 |  8,499,045  | 89.9 |
| BNLx2 |  25,103,528  | 30.2 |  22,196,552  | 88.4 |
| BNLx3 |  25,124,754  | 28.7 |  22,450,695  | 89.4 |
| SHR1 |  17,444,034  | 30.1 |  15,750,767  | 90.3 |
| SHR2 |  19,203,563  | 33.3 |  17,600,956  | 91.7 |
| SHR3 |  5,687  | 28.5 |  4,711  | 82.8 |

Total Number of Read Fragments After Trimming:  86,502,726  
Average Number of Paired End Reads Per Sample After Trimming: 14,417,121   

3. Align rRNA - DONE
--------------------
| Sample  | Number of fragments After Trimming | Number of read fragments aligned to rRNA | Percent of read fragments aligned to rRNA | Number of read fragments NOT Aligned to rRNA |
|:-------:|:-----------------------------------------:|:---------------------------------------------------------------------:|:-------------------------------------------:|:----------------------------------------------:|
| BNLx1 |  8,499,045  |  158,004  | 1.86 |  8,341,041 |
| BNLx2 |  22,196,552  |  468,867  | 2.11 |  21,727,685 |
| BNLx3 |  22,450,695  |  389,812  | 1.74 |  22,060,883 |
| SHR1 |  15,750,767  |  318,356  | 2.02 |  15,432,411 |
| SHR2 |  17,600,956  |  385,139  | 2.19 |  17,215,817 |
| SHR3 |  4,711  |  40  | 0.85 |  4,671 |


4. Align Genome - DONE
--------------------

5. MirDeep - DONE
--------------------

6. Align to Novel/Known unified list of miRNA Precursors - DONE
--------------------