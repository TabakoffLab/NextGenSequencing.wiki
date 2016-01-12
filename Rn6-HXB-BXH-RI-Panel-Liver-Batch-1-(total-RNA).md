Rn6 RI Panel - Batch 1 (Liver) Total RNA RNA-Seq
========================================================

* **Description needs additional Detail and Verification**
* tissues received from Dr. Michal Pravenec at Academy of Sciences of the Czech Republic, Prague, Czech Republic
* ribosomal RNA depleted total RNA
* 2X100 reads using the stranded protocol
* sequencing done by Beckman Coulter Genomics - received June 5, 2015
* synthetic spike-in were added to each sample ?
  *  ??? have mix 1; ??? have mix 2
  

1. Count Zipped Raw Files 
---------------
```
/storage/saba/Rat.RI.Liver.totalRNA.batch1/rawReads/count.pbs
```

Raw Reads/Read Fragments
---------------------------

| sample  | Number of Paired-End Reads | Number of Read Fragments |
|:-------:|:--------------------------:|:------------------------:|
| BXH12_1 |  48,944,095  |  97,888,190 |
| BXH12_2 |  46,809,812  |  93,619,624 |
| HXB13_1 |  50,150,896  |  100,301,792 |
| HXB13_2 |  45,529,860  |  91,059,720 |
| HXB17_1 |  46,594,113  |  93,188,226 |
| HXB17_2 |  37,696,059  |  75,392,118 |
| HXB2_1 |  40,389,886  |  80,779,772 |
| HXB2_2 |  41,680,207  |  83,360,414 |
| HXB25_1 |  35,104,202  |  70,208,404 |
| HXB25_2 |  47,102,360  |  94,204,720 |
| HXB27_1 |  35,651,237  |  71,302,474 |
| HXB27_2 |  45,626,177  |  91,252,354 |
| HXB7_1 |  53,174,270  |  106,348,540 |
| HXB7_2 |  49,021,976  |  98,043,952 |
| SHR_1 |  49,060,694  |  98,121,388 |
| SHR_2 |  50,009,902  |  100,019,804 |


Total Number of Paired End Reads:  722,545,746  
Total Number of Read Fragments:  1,445,091,492  
Average Number of Paired End Reads Per Sample: 45,159,109  

2. Trim reads for adaptors and for quality - DONE
---------------

```
/storage/saba/Rat.RI.Liver.totalRNA.batch1/trim.pbs
```


3. Characterize Trimmed Reads - DONE
---------------

Trimmed Reads/Read Fragments
---------------------------

| sample  | lane | Number of Paired-End Reads | Number of Read Fragments | Average Read Fragment Length After Trimming (first read fragment) | Average Read Fragment Length After Trimming (second read fragment) | Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:-------:|:----:|:--------------------------:|:------------------------:|:-----------------------------------------------------------------:|:------------------------------------------------------------------:|:---------------------------------------:|:------------------------------------------------------:|
| BXH12_1 | L006 |  48,944,095  |  97,888,190  | 97.6 | 95.2 |  93,045,774  | 95.1 |
| BXH12_2 | L007 |  46,809,812  |  93,619,624  | 97.3 | 94.6 |  88,751,742  | 94.8 |
| HXB13_1 | L007 |  50,150,896  |  100,301,792  | 96.6 | 93.7 |  93,391,098  | 93.1 |
| HXB13_2 | L005 |  45,529,860  |  91,059,720  | 96.2 | 92.9 |  86,281,220  | 94.8 |
| HXB17_1 | L004 |  46,594,113  |  93,188,226  | 96.9 | 94.3 |  87,697,048  | 94.1 |
| HXB17_2 | L007 |  37,696,059  |  75,392,118  | 97.4 | 94.4 |  69,564,926  | 92.3 |
| HXB2_1 | L005 |  40,389,886  |  80,779,772  | 96.4 | 93.5 |  76,816,580  | 95.1 |
| HXB2_2 | L005 |  41,680,207  |  83,360,414  | 95.8 | 93.1 |  77,783,436  | 93.3 |
| HXB25_1 | L006 |  35,104,202  |  70,208,404  | 98.1 | 95.6 |  66,696,022  | 95.0 |
| HXB25_2 | L005 |  47,102,360  |  94,204,720  | 95.9 | 92.5 |  90,325,420  | 95.9 |
| HXB27_1 | L004 |  35,651,237  |  71,302,474  | 97.1 | 94.8 |  67,262,682  | 94.3 |
| HXB27_2 | L007 |  45,626,177  |  91,252,354  | 97.5 | 94.3 |  86,678,818  | 95.0 |
| HXB7_1 | L004 |  53,174,270  |  106,348,540  | 96.0 | 92.2 |  100,204,486  | 94.2 |
| HXB7_2 | L006 |  49,021,976  |  98,043,952  | 98.2 | 95.4 |  93,699,446  | 95.6 |
| SHR_1 | L004 |  49,060,694  |  98,121,388  | 93.9 | 90.6 |  94,595,122  | 96.4 |
| SHR_2 | L005 |  50,009,902  |  100,019,804  | 95.9 | 92.8 |  95,399,012  | 95.4 | 


Total Number of Paired End Reads After Trimming: 684,096,416   
Total Number of Read Fragments After Trimming:  1,368,192,832   
Average Number of Paired End Reads Per Sample After Trimming:  42,756,026   

4. Align to ribosomal RNA - DONE
---------------------------
```
/storage/saba/Rat.RI.Liver.totalRNA.batch1/alignBatch.sh
```

Proportion of Reads Aligned to rRNA
-----------------------------------

| Sample  | Number of Paired-End Reads After Trimming | Number of Paired-End Reads with at Least One Fragment Aligned to rRNA | Percent of Paired-End Reads Aligned to rRNA | Number of Paired-End Reads NOT Aligned to rRNA |
|:-------:|:-----------------------------------------:|:---------------------------------------------------------------------:|:-------------------------------------------:|:----------------------------------------------:|
| BXH12_1 |  46,522,887  |  2,526,695  | 5.4 |  43,996,192 |
| BXH12_2 |  44,375,871  |  9,024,622  | 20.3 |  35,351,249 |
| HXB13_1 |  46,695,549  |  3,887,804  | 8.3 |  42,807,745 |
| HXB13_2 |  43,140,610  |  16,327,967  | 37.8 |  26,812,643 |
| HXB17_1 |  43,848,524  |  2,106,894  | 4.8 |  41,741,630 |
| HXB17_2 |  34,782,463  |  2,108,076  | 6.1 |  32,674,387 |
| HXB2_1 |  38,408,290  |  21,348,110  | 55.6 |  17,060,180 |
| HXB2_2 |  38,891,718  |  1,409,359  | 3.6 |  37,482,359 |
| HXB25_1 |  33,348,011  |  3,443,538  | 10.3 |  29,904,473 |
| HXB25_2 |  45,162,710  |  33,011,055  | 73.1 |  12,151,655 |
| HXB27_1 |  33,631,341  |  2,263,970  | 6.7 |  31,367,371 |
| HXB27_2 |  43,339,409  |  17,210,063  | 39.7 |  26,129,346 |
| HXB7_1 |  50,102,243  |  32,670,697  | 65.2 |  17,431,546 |
| HXB7_2 |  46,849,723  |  2,068,127  | 4.4 |  44,781,596 |
| SHR_1 |  47,297,561  |  39,196,929  | 82.9 |  8,100,632 |
| SHR_2 |  47,699,506  |  8,782,830  | 18.4 |  38,916,676 |


5. RSEM - Quantitation (Strain Specific Ensembl Transcriptome) - DONE
---------------------------
```
/storage/saba/Rat.RI.Liver.totalRNA.batch1/RSEM/rsem1.pbs
/storage/saba/Rat.RI.Liver.totalRNA.batch1/RSEM/rsem2.pbs
/storage/saba/Rat.RI.Liver.totalRNA.batch1/RSEM/rsem3.pbs
/storage/saba/Rat.RI.Liver.totalRNA.batch1/RSEM/rsem4.pbs
```
