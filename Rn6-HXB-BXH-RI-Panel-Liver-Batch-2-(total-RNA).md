Rn6 RI Panel - Batch 2 (Liver) Total RNA RNA-Seq
========================================================

* **Description needs additional Detail and Verification**
* tissues received from Dr. Michal Pravenec at Academy of Sciences of the Czech Republic, Prague, Czech Republic
* ribosomal RNA depleted total RNA
* 2X100 reads using the stranded protocol
* sequencing done by Beckman Coulter Genomics - received July 17, 2015
* synthetic spike-in were added to each sample ?
  *  ??? have mix 1; ??? have mix 2
  

1. Count Zipped Raw Files 
---------------
```
/storage/saba/Rat.RI.Liver.totalRNA.batch2/rawReads/count.pbs
```

Raw Reads/Read Fragments
---------------------------

| Sample  | Number of Paired-End Reads | Number of Read Fragments |
|:-------:|:--------------------------:|:------------------------:|
| BXH2| 42,903,025 | 85,806,050 |
| HXB10| 47,121,630 | 94,243,260 |
| HXB1| 42,944,312 | 85,888,624 |
| HXB15| 53,558,009 | 107,116,018 |
| HXB18| 38,623,372 | 77,246,744 |
| HXB20| 53,698,856 | 107,397,712 |
| HXB21| 46,122,637 | 92,245,274 |
| HXB22| 38,836,500 | 77,673,000 |
| HXB23| 54,376,269 | 108,752,538 |
| HXB24| 48,470,543 | 96,941,086 |
| HXB29| 44,560,164 | 89,120,328 |
| HXB31| 47,936,946 | 95,873,892 |
| HXB3 | 40,526,076 | 81,052,152 |
| HXB4 | 43,726,307 | 87,452,614 |
| HXB5 | 49,348,173 | 98,696,346 |
| SHR | 47,027,334 | 94,054,668 |
  
 
Total Number of Paired End Reads:  739,780,153  
Total Number of Read Fragments:  1,479,560,306  
Average Number of Paired End Reads Per Sample:  46,236,260  


2. Trim reads for adaptors and for quality - DONE
---------------

```
/storage/saba/Rat.RI.Liver.totalRNA.batch2/trim.pbs
```


3. Characterize Trimmed Reads - DONE
---------------

Trimmed Reads/Read Fragments
---------------------------

| sample  | lane | Number of Paired-End Reads | Number of Read Fragments | Average Read Fragment Length After Trimming (first read fragment) | Average Read Fragment Length After Trimming (second read fragment) | Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:-------:|:----:|:--------------------------:|:------------------------:|:-----------------------------------------------------------------:|:------------------------------------------------------------------:|:---------------------------------------:|:------------------------------------------------------:|
| BXH2 | L001 |  42,903,025  |  85,806,050  | 98.3 | 97.8 |  85,550,546  | 99.7 |
| HXB10 | L002 |  47,121,630  |  94,243,260  | 97.7 | 96.3 |  93,883,494  | 99.6 |
| HXB1 | L001 |  42,944,312  |  85,888,624  | 97.8 | 96.9 |  85,637,044  | 99.7 |
| HXB15 | L002 |  53,558,009  |  107,116,018  | 98.7 | 97.6 |  106,887,618  | 99.8 |
| HXB18 | L002 |  38,623,372  |  77,246,744  | 97.8 | 96.7 |  76,937,328  | 99.6 |
| HXB20 | L003 |  53,698,856  |  107,397,712  | 95.9 | 94.6 |  106,817,852  | 99.5 |
| HXB21 | L003 |  46,122,637  |  92,245,274  | 95.8 | 95.0 |  91,573,218  | 99.3 |
| HXB22 | L003 |  38,836,500  |  77,673,000  | 96.1 | 94.5 |  77,320,120  | 99.5 |
| HXB23 | L004 |  54,376,269  |  108,752,538  | 98.3 | 97.7 |  108,496,944  | 99.8 |
| HXB24 | L004 |  48,470,543  |  96,941,086  | 98.1 | 96.6 |  96,650,300  | 99.7 |
| HXB29 | L004 |  44,560,164  |  89,120,328  | 98.2 | 96.9 |  88,831,234  | 99.7 |
| HXB31 | L004 |  47,936,946  |  95,873,892  | 97.6 | 96.4 |  95,573,816  | 99.7 |
| HXB3 | L001 |  40,526,076  |  81,052,152  | 97.6 | 96.5 |  80,797,066  | 99.7 |
| HXB4 | L001 |  43,726,307  |  87,452,614  | 97.3 | 96.1 |  87,224,258  | 99.7 |
| HXB5 | L002 |  49,348,173  |  98,696,346  | 98.4 | 97.6 |  98,429,106  | 99.7 |
| SHR | L003 |  47,027,334  |  94,054,668  | 96.9 | 95.7 |  93,679,660  | 99.6 |


Total Number of Paired End Reads After Trimming:  737,144,802  
Total Number of Read Fragments After Trimming:   1,474,289,604    
Average Number of Paired End Reads Per Sample After Trimming:   46,071,550  

4. Align to ribosomal RNA - DONE
---------------------------
```
/storage/saba/Rat.RI.Liver.totalRNA.batch2/alignBatch.sh
```

Proportion of Reads Aligned to rRNA
-----------------------------------

| Sample  | Number of Paired-End Reads After Trimming | Number of Paired-End Reads with at Least One Fragment Aligned to rRNA | Percent of Paired-End Reads Aligned to rRNA | Number of Paired-End Reads NOT Aligned to rRNA |
|:-------:|:-----------------------------------------:|:---------------------------------------------------------------------:|:-------------------------------------------:|:----------------------------------------------:|


5. RSEM - Quantitation (Strain Specific Ensembl Transcriptome) - DONE
---------------------------
```
/storage/saba/Rat.RI.Liver.totalRNA.batch2/RSEM/rsem1.pbs
/storage/saba/Rat.RI.Liver.totalRNA.batch2/RSEM/rsem2.pbs
/storage/saba/Rat.RI.Liver.totalRNA.batch2/RSEM/rsem3.pbs
/storage/saba/Rat.RI.Liver.totalRNA.batch2/RSEM/rsem4.pbs
/storage/saba/Rat.RI.Liver.totalRNA.batch2/RSEM/rsem5.pbs
/storage/saba/Rat.RI.Liver.totalRNA.batch2/RSEM/rsem6.pbs
/storage/saba/Rat.RI.Liver.totalRNA.batch2/RSEM/rsem7.pbs
/storage/saba/Rat.RI.Liver.totalRNA.batch2/RSEM/rsem8.pbs
```