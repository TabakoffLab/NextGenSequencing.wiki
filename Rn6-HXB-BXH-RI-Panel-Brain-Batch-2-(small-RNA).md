Rn6 RI Panel - Batch 2 (Brain) Small RNA RNA-Seq
========================================================

1. Prep Files 
---------------
```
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
| BXH12_1 |  35,398,581 |
| BXH12_2 |  35,365,795 |
| HXB13_1 |  36,322,662 |
| HXB13_2 |  33,252,447 |
| HXB17_1 |  33,730,417 |
| HXB17_2 |  34,335,917 |
| HXB2_1 |  34,791,940 |
| HXB2_2 |  33,576,761 |
| HXB25_1 |  39,348,928 |
| HXB25_2 |  42,289,157 |
| HXB27_1 |  38,224,046 |
| HXB27_2 |  36,869,277 |
| HXB7_1 |  34,962,577 |
| HXB7_2 |  39,960,808 |
| SHR_1 |  35,847,101 |
| SHR_2 |  33,951,564 |
 
Total Number of Read Fragments: 578,227,978     
Average Number of Reads Per Sample:  36,139,249     



4. Characterize Trimmed Reads - DONE
---------------

Trimmed Reads/Read Fragments
---------------------------

| sample  | Number of Read Fragments | Average Read Fragment Length After Trimming | Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:-------:|:--------------------------:|:------------------------:|:-----------------------------------------------------------------:|:------------------------------------------------------------------:|
| BXH12_1 |  35,398,581  | 37.9 |  33,849,241  | 95.6 |
| BXH12_2 |  35,365,795  | 40.3 |  34,218,836  | 96.8 |
| HXB13_1 |  36,322,662  | 41.1 |  35,363,792  | 97.4 |
| HXB13_2 |  33,252,447  | 38.1 |  31,922,653  | 96.0 |
| HXB17_1 |  33,730,417  | 38.9 |  32,485,640  | 96.3 |
| HXB17_2 |  34,335,917  | 40.6 |  33,626,079  | 97.9 |
| HXB2_1 |  34,791,940  | 40.2 |  28,140,321  | 80.9 |
| HXB2_2 |  33,576,761  | 38.4 |  32,484,571  | 96.7 |
| HXB25_1 |  39,348,928  | 43.5 |  38,615,899  | 98.1 |
| HXB25_2 |  42,289,157  | 42.3 |  41,418,897  | 97.9 |
| HXB27_1 |  38,224,046  | 37.1 |  36,010,645  | 94.2 |
| HXB27_2 |  36,869,277  | 38.8 |  35,550,758  | 96.4 |
| HXB7_1 |  34,962,577  | 38.5 |  32,985,742  | 94.3 |
| HXB7_2 |  39,960,808  | 40.8 |  38,858,635  | 97.2 |
| SHR_1 |  35,847,101  | 39.0 |  34,327,399  | 95.8 |
| SHR_2 |  33,951,564  | 33.9 |  30,548,380  | 90.0 |


Total Number of Read Fragments After Trimming:   550,407,488  
Average Number of Reads Per Sample After Trimming:   34,400,468   