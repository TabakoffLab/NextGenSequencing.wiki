Rn6 - BN-Lx and SHR Left Ventricle total RNA RNA-Seq
========================================================

* 4 samples per strain (SHR1, SHR2, SHR3, SHR4, BNLx1, BNLx2, BNLx3, BNLx4)
* ribosomal RNA depleted total RNA
* 2X100 reads using the stranded protocol
* sequencing done by Beckman Coulter Genomics - received May 22, 2014
* synthetic spike-in were added to each sample (SHR1, SHR3, BNLx2, and BNLx4 have mix 1; SHR2, SHR4, BNLx1, and BNLx3 have mix 2)
  * Information regarding the spike-ins can be found here: http://products.invitrogen.com/ivgn/product/4456739

1. Unzip Files - Files were untarred/unziped and reziped as single zipped files
---------------
```
qsub -q compute unTarGzip.sh
qsub -q compute zipFastq.sh
```

2. Determine number of reads sent for each sample - DONE previously because files are zipped this was not done again.  Copied previous results.
-------------------------------------------------
```
qsub -q smp /home/data/saba/BNLx.SHR.Heart.totalRNA/programs/countRawReads.heart.sh
```




Raw Reads/Read Fragments - Copied from initial rn5 version
---------------------------

| sample | Number of Paired-End Reads | Number of Read Fragments |
|:------:|:--------------------------:|:------------------------:|
| BNLx1  |        102,416,734         |       204,833,468        |
| BNLx2  |        105,346,919         |       210,693,838        |
| BNLx3  |        101,549,816         |       203,099,632        |
| BNLx4  |         99,254,730         |       198,509,460        |
|  SHR1  |         93,230,933         |       186,461,866        |
|  SHR2  |         90,153,294         |       180,306,588        |
|  SHR3  |         93,942,566         |       187,885,132        |
|  SHR4  |        103,778,181         |       207,556,362        |


Total Number of Paired End Reads: 789,673,173  
Total Number of Read Fragments:  1,579,346,346  
Average Number of Paired End Reads Per Sample: 98,709,147  

3. Trim reads for adaptors and for quality - DONE
---------------
```
qsub -q compute /home/mahaffey/trim.sh
```

Trimmed Reads/Read Fragments
---------------------------

| sample | Number of Paired-End Reads | Number of Read Fragments | Average Read Fragment Length After Trimming (first read fragment) | Average Read Fragment Length After Trimming (second read fragment) | Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:------:|:--------------------------:|:------------------------:|:-----------------------------------------------------------------:|:------------------------------------------------------------------:|:---------------------------------------:|:------------------------------------------------------:|
| BNLx1  | 102,416,734 | 204,833,468 | 96.6 | 94.1 | 198942146 | 97.1 |
| BNLx2  | 105,346,919 | 210,693,838 | 98.3 | 95.6 | 204310398 | 97.0 |
| BNLx3  | 101,549,816 | 203,099,632 | 96.3 | 93.1 | 192526528 | 94.8 |
| BNLx4  | 99,254,730 | 198,509,460 | 96.6 | 93.9 | 190600728 | 96.0 |
|  SHR1  | 93,230,933 | 186,461,866 | 97.7 | 94.6 | 180414768 | 96.8 |
|  SHR2  | 90,153,294 | 180,306,588 | 96.0 | 93.3 | 175320992 | 97.2 |
|  SHR3  | 93,942,566 | 187,885,132 | 97.5 | 94.2 | 180684884 | 96.2 |
|  SHR4  | 103,778,181 | 207,556,362 | 98.1 | 94.8 | 199355304 | 96.0 |

Total Number of Paired End Reads After Trimming: 761,077,874

Total Number of Read Fragments After Trimming:  1,522,155,748

Average Number of Paired End Reads Per Sample After Trimming:  95,134,734


4. Align to rRNA - Done
---------------
/storage/mahaffey/BNLx.SHR.Heart.totalRNA/alignBatch.sh  
calls:  
/home/mahaffey/alignrRNA.sh  
for each sample.  

Proportion of Reads Aligned to rRNA
-----------------------------------

| Sample | Number of Paired-End Reads After Trimming | Number of Paired-End Reads with at Least One Fragment Aligned to rRNA | Percent of Paired-End Reads Aligned to rRNA | Number of Paired-End Reads NOT Aligned to rRNA |
|:------:|:-----------------------------------------:|:---------------------------------------------------------------------:|:-------------------------------------------:|:----------------------------------------------:|
| BNLx1 |  99,471,073  |  2,996,762.00  | 3.01 |  96,474,311 |
| BNLx2 |  102,155,199  |  5,713,930.00  | 5.59 |  96,441,269 |
| BNLx3 |  96,263,264  |  3,116,920.00  | 3.24 |  93,146,344 |
| BNLx4 |  95,300,364  |  4,538,266.00  | 4.76 |  90,762,098 |
| SHR1 |  90,207,384  |  7,877,882.00  | 8.73 |  82,329,502 |
| SHR2 |  87,660,496  |  3,478,804.00  | 3.97 |  84,181,692 |
| SHR3 |  90,342,442  |  17,462,960.00  | 19.33 |  72,879,482 |
| SHR4 |  99,677,652  |  7,010,476.00  | 7.03 |  92,667,176 |


7. Align to strain-specific genome - Running
---------------

### Statistics on Alignment to Genome
|                           Label                           | BNLx (num) | BNLx (pct) | SHR (num) | SHR (pct) |
|:---------------------------------------------------------:|:-----------:|:-----------:|:-----------:|:-----------:|
| number of paired-end reads |  |  |  |  |
| number of left reads mapped to genome |  |  |  |  |
| number of right reads mapped to genome |  |  |  |  |
| number of mapped left reads with multiple alignments |  |  |  |  |
| number of mapped right reads with multiple alignments |  |  |  |  |
| number of mapped left reads with more than 20 alignments |  |  |  |  |
| number of mapped right reads with more than 20 alignments |  |  |  |  |
| number of mapped read pairs |  |  |  |  |
| number of mapped read pairs with multiple alignments |  |  |  |  |
| number of mapped read pairs with discordant alignments |  |  |  |  |

8. RSEM - waiting to run
---------------