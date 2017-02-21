Rn6 RI Panel - Batch 8 (Liver) Total RNA RNA-Seq
========================================================

* **Description needs additional Detail and Verification**
* tissues received from Dr. Michal Pravenec at Academy of Sciences of the Czech Republic, Prague, Czech Republic
* ribosomal RNA depleted total RNA
* 2X100 reads using the stranded protocol
* sequencing done by 
* synthetic spike-in were added to each sample ?
  *  ??? have mix 1; ??? have mix 2
  

1. Trim/Count raw and trimmed files - DONE
---------------
```
/storage/udenver/saba/Rat.RI.Liver.totalRNA.batch8/trim.pbs
```

Raw Reads/Read Fragments
---------------------------

| sample  | Number of Paired-End Reads | Number of Read Fragments |
|:-------:|:--------------------------:|:------------------------:|
| ACI-SegHsd-1 |  76,576,533  |  153,153,066 |
| ACI-SegHsd-2 |  76,772,074  |  153,544,148 |
| Cop-CrCrl-2 |  61,853,337  |  123,706,674 |
| Cop-CrCrl-3 |  75,315,774  |  150,631,548 |
| Dark-Agouti-1 |  62,657,007  |  125,314,014 |
| Dark-Agouti-2 |  67,609,831  |  135,219,662 |
| F344-NCI-2 |  67,197,566  |  134,395,132 |
| LEW-Crl-1 |  70,516,133  |  141,032,266 |
| LEW-Crl-2 |  66,611,067  |  133,222,134 |
| SHRSP-Crl-1 |  72,701,028  |  145,402,056 |
| SHRSP-Crl-2 |  53,952,307  |  107,904,614 |
| SR-JrHsd-1 |  65,648,351  |  131,296,702 |
| SR-JrHsd-2 |  70,883,078  |  141,766,156 |
| SS-JrHsd-1 |  60,795,388  |  121,590,776 |
| WKY-NCrl-1 |  70,086,010  |  140,172,020 |
| WKY-NCrl-2 |  56,774,768  |  113,549,536 |

Total Number of Paired End Reads:  1,075,950,252  
Total Number of Read Fragments: 2,151,900,504        
Average Number of Paired End Reads Per Sample:  67,246,891               

2. Characterize Trimmed Reads - DONE
---------------

Trimmed Reads/Read Fragments
---------------------------

| sample | Number of Paired-End Reads | Number of Read Fragments | Average Read Fragment Length After Trimming (first read fragment) | Average Read Fragment Length After Trimming (second read fragment) | Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:-------:|:--------------------------:|:------------------------:|:-----------------------------------------------------------------:|:------------------------------------------------------------------:|:---------------------------------------:|:------------------------------------------------------:|
| ACI-SegHsd-1 |  76,576,533  |  153,153,066  | 99.7 | 99.8 |  152,658,132  | 99.7 |
| ACI-SegHsd-2 |  76,772,074  |  153,544,148  | 98.9 | 98.9 |  153,257,102  | 99.8 |
| Cop-CrCrl-2 |  61,853,337  |  123,706,674  | 99.2 | 99.2 |  123,525,680  | 99.9 |
| Cop-CrCrl-3 |  75,315,774  |  150,631,548  | 97.3 | 97.5 |  150,252,340  | 99.7 |
| Dark-Agouti-1 |  62,657,007  |  125,314,014  | 99.4 | 99.4 |  125,065,912  | 99.8 |
| Dark-Agouti-2 |  67,609,831  |  135,219,662  | 98.4 | 98.3 |  134,950,490  | 99.8 |
| F344-NCI-2 |  67,197,566  |  134,395,132  | 97.8 | 97.9 |  134,013,844  | 99.7 |
| LEW-Crl-1 |  70,516,133  |  141,032,266  | 98.3 | 98.2 |  140,608,172  | 99.7 |
| LEW-Crl-2 |  66,611,067  |  133,222,134  | 97.3 | 97.3 |  132,920,152  | 99.8 |
| SHRSP-Crl-1 |  72,701,028  |  145,402,056  | 99.3 | 99.3 |  144,867,982  | 99.6 |
| SHRSP-Crl-2 |  53,952,307  |  107,904,614  | 97.7 | 97.6 |  107,615,010  | 99.7 |
| SR-JrHsd-1 |  65,648,351  |  131,296,702  | 98.3 | 98.2 |  131,029,322  | 99.8 |
| SR-JrHsd-2 |  70,883,078  |  141,766,156  | 97.1 | 97.1 |  141,449,722  | 99.8 |
| SS-JrHsd-1 |  60,795,388  |  121,590,776  | 99.3 | 99.3 |  121,344,388  | 99.8 |
| WKY-NCrl-1 |  70,086,010  |  140,172,020  | 99.3 | 99.3 |  139,784,534  | 99.7 |
| WKY-NCrl-2 |  56,774,768  |  113,549,536  | 97.2 | 97.3 |  113,261,742  | 99.7 |



Total Number of Paired End Reads After Trimming: 1,073,302,262        
Total Number of Read Fragments After Trimming:  2,146,604,524        
Average Number of Paired End Reads Per Sample After Trimming: 67,081,391           

3. Align to ribosomal RNA - Bowtie2 - DONE
---------------------------
```
/storage/udenver/mahaffey/Rat.RI.Liver.totalRNA.batch8/alignBatch.p1.pbs
/storage/udenver/mahaffey/Rat.RI.Liver.totalRNA.batch8/alignBatch.p2.pbs
/storage/udenver/mahaffey/Rat.RI.Liver.totalRNA.batch8/alignBatch.p3.pbs
/storage/udenver/mahaffey/Rat.RI.Liver.totalRNA.batch8/alignBatch.pbs
```

Proportion of Reads Aligned to rRNA - Bowtie2 results
-----------------------------------

| Sample | Number of Paired-End Reads After Trimming | Number of Paired-End Reads with at Least One Fragment Aligned to rRNA | Percent of Paired-End Reads Aligned to rRNA | Number of Paired-End Reads NOT Aligned to rRNA |
|:-------:|:-------:|:-----------------------------------------:|:---------------------------------------------------------------------:|:-------------------------------------------:|:----------------------------------------------:|
| ACI-SegHsd-1 |  76,329,066  |  1,919,609  | 2.5 |  74,409,457 |
| ACI-SegHsd-2 |  76,628,551  |  15,315,766  | 20.0 |  61,312,785 |
| Cop-CrCrl-2 |  61,762,840  |  2,664,399  | 4.3 |  59,098,441 |
| Cop-CrCrl-3 |  75,126,170  |  39,988,419  | 53.2 |  35,137,751 |
| Dark-Agouti-1 |  62,532,956  |  4,264,957  | 6.8 |  58,267,999 |
| Dark-Agouti-2 |  67,475,245  |  24,908,424  | 36.9 |  42,566,821 |
| F344-NCI-2 |  67,006,922  |  4,819,437  | 7.2 |  62,187,485 |
| LEW-Crl-1 |  70,304,086  |  2,011,479  | 2.9 |  68,292,607 |
| LEW-Crl-2 |  66,460,076  |  5,010,458  | 7.5 |  61,449,618 |
| SHRSP-Crl-1 |  72,433,991  |  1,881,975  | 2.6 |  70,552,016 |
| SHRSP-Crl-2 |  53,807,505  |  3,922,058  | 7.3 |  49,885,447 |
| SR-JrHsd-1 |  65,514,661  |  35,871,754  | 54.8 |  29,642,907 |
| SR-JrHsd-2 |  70,724,861  |  40,939,099  | 57.9 |  29,785,762 |
| SS-JrHsd-1 |  60,672,194  |  2,682,135  | 4.4 |  57,990,059 |
| WKY-NCrl-1 |  69,892,267  |  1,891,882  | 2.7 |  68,000,385 |
| WKY-NCrl-2 |  56,630,871  |  1,693,028  | 3.0 |  54,937,843 |

Total Number of Paired End Reads After Trimming: 883,517,383            
Average Number of Paired End Reads Per Sample After Trimming: 55,219,836   

4. RSEM - Quantitation (Strain Specific Ensembl Transcriptome) - Not running yet
---------------------------

5. RSEM - Quantitation (Strain Specific Reconstructed Transcriptome) - RUNNING
---------------------------
