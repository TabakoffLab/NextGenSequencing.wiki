Rn6 RI Panel - Batch 4 (Brain) Small RNA RNA-Seq
========================================================

1. Prep Files 
---------------
```
scp cherry-creek
```
2. Trim Files
--------
```
qsub trim.pbs
```

3. Summarize number of reads sent for each sample - computed by trim.pbs
-------------------------------------------------

Raw Reads/Read Fragments
---------------------------

| sample  | Number of Read Fragments |
|:-------:|:------------------------:|
| BNLx_1 |  70,265,084 |
| BNLx_2 |  69,900,589 |
| BXH10_1 |  43,019,242 |
| BXH10_2 |  47,670,815 |
| BXH11_1 |  79,473,155 |
| BXH11_2 |  47,694,651 |
| BXH13_1 |  51,198,339 |
| BXH3_1 |  22,188,392 |
| BXH3_2 |  85,888,891 |
| BXH5_1 |  68,937,683 |
| BXH6_1 |  29,046,012 |
| BXH6_2 |  72,204,207 |
| BXH8_1 |  29,321,441 |
| BXH9_1 |  31,656,431 |
| BXH9_2 |  47,920,713 |
| SHR_1 |  81,068,255 |
 
Total Number of Read Fragments:   877,453,900  
Average Number of Reads Per Sample:  54,840,869     



4. Characterize Trimmed Reads - DONE
---------------

Trimmed Reads/Read Fragments
---------------------------

| sample  | Number of Read Fragments | Average Read Fragment Length After Trimming | Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:-------:|:--------------------------:|:------------------------:|:-----------------------------------------------------------------:|:------------------------------------------------------------------:|
| BNLx_1 |  70,265,084  | 35.7 |  51,649,686  | 73.5 |
| BNLx_2 |  69,900,589  | 33.1 |  56,504,728  | 80.8 |
| BXH10_1 |  43,019,242  | 37.5 |  39,813,485  | 92.5 |
| BXH10_2 |  47,670,815  | 38.7 |  44,447,090  | 93.2 |
| BXH11_1 |  79,473,155  | 36.4 |  65,955,216  | 83.0 |
| BXH11_2 |  47,694,651  | 37.1 |  38,574,099  | 80.9 |
| BXH13_1 |  51,198,339  | 39.2 |  49,379,004  | 96.4 |
| BXH3_1 |  22,188,392  | 35.8 |  18,345,632  | 82.7 |
| BXH3_2 |  85,888,891  | 37.2 |  67,591,721  | 78.7 |
| BXH5_1 |  68,937,683  | 39.0 |  61,110,842  | 88.6 |
| BXH6_1 |  29,046,012  | 33.3 |  21,024,998  | 72.4 |
| BXH6_2 |  72,204,207  | 37.5 |  66,146,231  | 91.6 |
| BXH8_1 |  29,321,441  | 35.7 |  19,583,805  | 66.8 |
| BXH9_1 |  31,656,431  | 37.7 |  28,343,654  | 89.5 |
| BXH9_2 |  47,920,713  | 38.5 |  46,215,653  | 96.4 |
| SHR_1 |  81,068,255  | 36.6 |  75,764,891  | 93.5 |


Total Number of Read Fragments After Trimming:  750,450,735  
Average Number of Reads Per Sample After Trimming:  46,903,171         