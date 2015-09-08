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
| BNLx1 |  99,471,073  |  1,900,074  | 1.91 |  97,570,999 |
| BNLx2 |  102,155,199  |  4,597,564  | 4.50 |  97,557,635 |
| BNLx3 |  96,263,264  |  1,954,295  | 2.03 |  94,308,969 |
| BNLx4 |  95,300,364  |  3,555,619  | 3.73 |  91,744,745 |
| SHR1 |  90,207,384  |  6,933,414  | 7.69 |  83,273,970 |
| SHR2 |  87,660,496  |  2,689,572  | 3.07 |  84,970,924 |
| SHR3 |  90,342,442  |  16,460,973  | 18.22 |  73,881,469 |
| SHR4 |  99,677,652  |  6,058,115  | 6.08 |  93,619,537 |


7. Align to strain-specific genome - DONE
---------------

### Statistics on Alignment to Genome
|                           Label                           | BNLx (num) | BNLx (pct) | SHR (num) | SHR (pct) |
|:---------------------------------------------------------:|:-----------:|:-----------:|:-----------:|:-----------:|
| number of paired-end reads |  381,182,348  | 100.00 |  335,745,900  | 100.00 |
| number of left reads mapped to genome |  371,135,575  | 97.36 |  324,077,274  | 96.52 |
| number of right reads mapped to genome |  371,135,575  | 97.36 |  324,077,274  | 96.52 |
| number of mapped left reads with multiple alignments |  28,733,926  | 7.54 |  25,235,523  | 7.52 |
| number of mapped right reads with multiple alignments |  28,733,926  | 7.54 |  25,235,523  | 7.52 |
| number of mapped left reads with more than 20 alignments |  6,686,648  | 1.75 |  6,122,703  | 1.82 |
| number of mapped right reads with more than 20 alignments |  6,686,648  | 1.75 |  6,122,703  | 1.82 |
| number of mapped read pairs |  371,135,575  | 97.36 |  324,077,274  | 96.52 |
| number of mapped read pairs with multiple alignments |  28,733,926  | 7.54 |  25,235,523  | 7.52 |
| number of mapped read pairs with discordant alignments |  371,028,477  | 97.34 |  323,967,773  | 96.49 |

8. RSEM - DONE
---------------
