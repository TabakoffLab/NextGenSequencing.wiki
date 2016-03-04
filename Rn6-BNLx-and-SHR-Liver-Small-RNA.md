# RN6 BNLx/SHR Liver Small RNA
## Description

1. Raw Counts - DONE
--------------------
Counted by the trimming script for smallRNA.

Raw Reads/Read Fragments
---------------------------

| sample  | Lane | Number of Read Fragments |
|:-------:|:-------:|:------------------------:|
| BNLx1 | L002 |  21,284,336 |
| BNLx1 | L003 |  20,988,740 |
| BNLx2 | L002 |  34,613,866 |
| BNLx2 | L003 |  34,059,326 |
| BNLx3 | L002 |  36,700,907 |
| BNLx3 | L003 |  36,182,800 |
| SHR5 | L002 |  37,975,289 |
| SHR5 | L003 |  37,389,130 |
| SHR1 | L002 |  41,537,074 |
| SHR1 | L003 |  40,909,798 |


Total Number of Read Fragments:  341,641,266  
Average Number of Paired End Reads Per Sample:  34,164,127  


2. Trimming - DONE again with cutoff 18bp
--------------------
```
/storage/mahaffey/BNLx.SHR.Liver.smallRNA.UCD/trimCutAdapt18.pbs
```

Trimmed Reads/Read Fragments
---------------------------

| sample  | Number of Read Fragments | Average Read Fragment Length After Trimming| Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:-------:|:------------------------:|:------------------------------------------:|:----------------------------------------------:|:---------------------------------------:|
| BNLx1 | L002 |  21,284,336  | 45.5 |  20,269,418  |  95.2 |
| BNLx1 | L003 |  20,988,740  | 45.5 |  19,995,065  |  95.3 |
| BNLx2 | L002 |  34,613,866  | 32.2 |  29,116,351  |  84.1 |
| BNLx2 | L003 |  34,059,326  | 32.2 |  28,708,953  |  84.3 |
| BNLx3 | L002 |  36,700,907  | 23.3 |  30,265,212  |  82.5 |
| BNLx3 | L003 |  36,182,800  | 23.3 |  29,882,110  |  82.6 |
| SHR1 | L002 |  41,537,074  | 31.2 |  35,796,399  |  86.2 |
| SHR1 | L003 |  40,909,798  | 31.2 |  35,311,169  |  86.3 |
| SHR5 | L002 |  37,975,289  | 30.7 |  30,825,438  |  81.2 |
| SHR5 | L003 |  37,389,130  | 30.7 |  30,413,319  |  81.3 |

Total Number of Read Fragments After Trimming:  290,583,434    
Average Number of Reads Per Sample After Trimming:  29,058,343  

3. Align rRNA - DONE
--------------------
```
/storage/mahaffey/BNLx.SHR.Liver.smallRNA.UCD/alignBatch.sh
```

rRNA Aligned Reads/Read Fragments
---------------------------

| Sample  | Lane | Number of fragments After Trimming | Number of read fragments aligned to rRNA | Percent of read fragments aligned to rRNA | Number of read fragments NOT Aligned to rRNA |
|:-------:|:-------:|:-----------------------------------------:|:---------------------------------------------------------------------:|:-------------------------------------------:|:----------------------------------------------:|
| BNLx1 | L002 |  20,269,418  |  376,768  | 1.9 |  19,892,650 |
| BNLx1 | L003 |  19,995,065  |  369,347  | 1.8 |  19,625,718 |
| BNLx2 | L002 |  29,116,351  |  1,006,176  | 3.5 |  28,110,175 |
| BNLx2 | L003 |  28,708,953  |  984,399  | 3.4 |  27,724,554 |
| BNLx3 | L002 |  30,265,212  |  439,129  | 1.5 |  29,826,083 |
| BNLx3 | L003 |  29,882,110  |  428,436  | 1.4 |  29,453,674 |
| SHR1 | L002 |  35,796,399  |  1,609,974  | 4.5 |  34,186,425 |
| SHR1 | L003 |  35,311,169  |  1,581,975  | 4.5 |  33,729,194 |
| SHR5 | L002 |  30,825,438  |  911,215  | 3.0 |  29,914,223 |
| SHR5 | L003 |  30,413,319  |  890,864  | 2.9 |  29,522,455 |

Total Number of Read Fragments After removing rRNA: 281,985,151  
Average Number of Reads Per Sample After removing rRNA: 28,198,515  


4. Align Genome - DONE
--------------------

Genome Alignment Summary

| Parameter | BNLx reads | BNLx % | SHR reads | SHR % |
|:-------:|:------------------------:|:------------------------:|:------------------------:|:------------------------:|
| Input |  154,632,854  | 100.0 |  127,352,297  | 100.0 |
| Mapped |  146,499,386  | 94.7 |  118,017,282  | 92.7 |
| Multiple Alignments |  28,727,373  | 18.6 |  27,857,868  | 21.9 |
| >20 Alignments |  -    | 0.0 |  -    | 0.0 |

5. MirDeep - DONE
--------------------

6. Align to Novel/Known unified list of miRNA Precursors - DONE
--------------------

miRNA (Precursor) Alignment Summary

|  | BNLx reads | BNLx % of input | BNLX % of mapped | SHR reads | SHR % of input | SHR % of mapped |
|:-------:|:------------------------:|:------------------------:|:------------------------:|:------------------------:|:------------------------:|:------------------------:|
| Input |  154,632,854  |  |  |  127,352,297  |  |  |
| Unmapped |  47,494,141  | 30.7 |  |  42,630,873  | 33.5 |  |
| Total Mapped |  107,138,713  | 69.3 | 100.0 |  84,721,424  | 66.5 | 100.0 |
| Mapped Once |  78,019,154  | 50.5 | 72.8 |  62,106,530  | 48.8 | 73.3 |
| Multiple Alignments |  29,119,559  | 18.8 | 27.2 |  22,614,894  | 17.8 | 26.7 |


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
