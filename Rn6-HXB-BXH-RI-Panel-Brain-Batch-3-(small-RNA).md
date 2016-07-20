Rn6 RI Panel - Batch 3 (Brain) Small RNA RNA-Seq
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
**Note:** Sample ID is the first text in the raw files for this batch.  They were not named by strain.  Also shr_1 is **NOT** an SHR sample.  The SampleID->Strains were confirmed by using the adapter sequence in the file name to match the adapter use for each sample in Jenny's lab notebook.  We were not given files that had the strain information just the sample ids.

| Sample ID  | sample  | Number of Read Fragments |
|:-------:|:-------:|:------------------------:|
| 10 | BXH11_1 |  15,225,719 |
| 15 | BXH8_1 |  39,303,282 |
| 18 | BXH9_1 |  30,607,960 |
| 1 | BXH3_1 |  30,808,660 |
| 20 | BN.LX_1 |  27,022,687 |
| 21 | BXH11_2 |  17,414,703 |
| 22 | BXH6_2 |  54,357,112 |
| 23 | BXH10_2 |  17,560,321 |
| 24 | BXH13_1 |  53,508,254 |
| 29 | BXH9_2 |  54,617,709 |
| 2 | BN.LX_2 |  2,095,366 |
| 31 | SHR_1 |  2,467,030 |
| 3 | BXH10_1 |  28,809,866 |
| 4 | BXH5_1 |  31,148,558 |
| 5 | BXH6_1 |  32,673,767 |
| shr_1 | BXH3_2 |  29,864,267 |
 
Total Number of Read Fragments:    467,485,261  
Average Number of Reads Per Sample:   29,217,829  



4. Characterize Trimmed Reads - DONE
---------------

Trimmed Reads/Read Fragments
---------------------------

| Sample ID  | sample  | Number of Read Fragments | Average Read Fragment Length After Trimming | Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:-------:|:-------:|:--------------------------:|:------------------------:|:-----------------------------------------------------------------:|:------------------------------------------------------------------:|
| 10 | BXH11_1 |  15,225,719  | 39.4 |  14,354,660  | 94.3 |
| 15 | BXH8_1 |  39,303,282  | 45.8 |  38,961,864  | 99.1 |
| 18 | BXH9_1 |  30,607,960  | 42.6 |  29,900,246  | 97.7 |
| 1 | BXH3_1 |  30,808,660  | 40.6 |  29,706,773  | 96.4 |
| 20 | BN.LX_1 |  27,022,687  | 43.5 |  26,478,540  | 98.0 |
| 21 | BXH11_2 |  17,414,703  | 39.9 |  16,950,771  | 97.3 |
| 22 | BXH6_2 |  54,357,112  | 41.1 |  53,430,418  | 98.3 |
| 23 | BXH10_2 |  17,560,321  | 37.4 |  17,051,356  | 97.1 |
| 24 | BXH13_1 |  53,508,254  | 42.8 |  52,945,812  | 98.9 |
| 29 | BXH9_2 |  54,617,709  | 42.2 |  53,712,553  | 98.3 |
| 2 | BN.LX_2 |  2,095,366  | 36.3 |  2,008,337  | 95.8 |
| 31 | SHR_1 |  2,467,030  | 38.9 |  2,422,889  | 98.2 |
| 3 | BXH10_1 |  28,809,866  | 40.1 |  27,488,284  | 95.4 |
| 4 | BXH5_1 |  31,148,558  | 42.4 |  30,333,556  | 97.4 |
| 5 | BXH6_1 |  32,673,767  | 42.7 |  32,041,912  | 98.1 |
| shr_1 | BXH3_2 |  29,864,267  | 43.0 |  29,409,462  | 98.5 |


Total Number of Read Fragments After Trimming:   457,197,433  
Average Number of Reads Per Sample After Trimming:   28,574,840   