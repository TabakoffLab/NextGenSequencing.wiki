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


2. Trimming - DONE again 18bp cutoff
--------------------
```
/storage/mahaffey/BNLx.SHR.Brain.smallRNA/trimCutAdapt18.pbs
```

Trimmed Reads/Read Fragments
---------------------------

| sample  | Number of Read Fragments | Average Read Fragment Length After Trimming| Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:-------:|:------------------------:|:------------------------------------------:|:----------------------------------------------:|:---------------------------------------:|
| BNLx1 |  9,448,818  | 29.02 |  8,804,779  | 93.2 |
| BNLx2 |  25,103,528  | 29.71 |  23,224,718  | 92.5 |
| BNLx3 |  25,124,754  | 28.39 |  23,121,457  | 92.0 |
| SHR1 |  17,444,034  | 29.79 |  16,197,257  | 92.9 |
| SHR2 |  19,203,563  | 32.99 |  17,987,371  | 93.7 |
| SHR3 |  5,687  | 28.08 |  4,937  | 86.8 |

Total Number of Read Fragments After Trimming:   89,340,519   
Average Number of Reads Per Sample After Trimming:  14,890,087    

3. Align rRNA - DONE
--------------------
| Sample  | Number of fragments After Trimming | Number of read fragments aligned to rRNA | Percent of read fragments aligned to rRNA | Number of read fragments NOT Aligned to rRNA |
|:-------:|:-----------------------------------------:|:---------------------------------------------------------------------:|:-------------------------------------------:|:----------------------------------------------:|
| BNLx1 |  8,804,779  |  169,818  | 1.93 |  8,634,961 |
| BNLx2 |  23,224,718  |  501,898  | 2.16 |  22,722,820 |
| BNLx3 |  23,121,457  |  413,033  | 1.79 |  22,708,424 |
| SHR1 |  16,197,257  |  337,215  | 2.08 |  15,860,042 |
| SHR2 |  17,987,371  |  405,956  | 2.26 |  17,581,415 |
| SHR3 |  4,937  |  43  | 0.87 |  4,894 |

Total Read Fragments: 87,512,556  
Average Reads per sample:  14,585,426  

4. Align Genome - DONE
--------------------

Genome Alignment Summary

| Parameter | BNLx reads | BNLx % | SHR reads | SHR % |
|:-------:|:------------------------:|:------------------------:|:------------------------:|:------------------------:|
| Input |  54,066,205  | 100.0 |  33,446,351  | 100.0 |
| Mapped |  49,177,173  | 91.0 |  30,636,236  | 91.6 |
| Multiple Alignments |  21,134,266  | 39.1 |  13,929,824  | 41.6 |
| >20 Alignments |  -    | 0.0 |  -    | 0.0 |

5. MirDeep - DONE
--------------------

6. Align to Novel/Known unified list of miRNA Precursors - DONE
--------------------

miRNA (Precursor) Alignment Summary

|  | BNLx reads | BNLx % of input | BNLX % of mapped | SHR reads | SHR % of input | SHR % of mapped |
|:-------:|:------------------------:|:------------------------:|:------------------------:|:------------------------:|:------------------------:|:------------------------:|
| Input |  54,066,205  | 100.0 |  |  33,446,351  | 100.0 | 
| Mapped |  27,031,645  | 50.0 | 100.0 |  15,360,307  | 45.9 | 100.0 |
| Multiple Alignments |  12,736,642  | 23.6 | 47.1 |  7,133,308  | 21.3 | 46.4 |
| >20 Alignments |  -    | 0.0 | 0.0 |  -    | 0.0 | 0.0 |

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