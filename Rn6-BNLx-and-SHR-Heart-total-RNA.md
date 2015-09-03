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

4. Characterize Trimmed Reads - DONE
---------------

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


5. Align to ribosomal RNA -DONE
-----------------------

Currently - converting unmapped.bam to FastQ and counting


removed ENSRNOT00000084732 from gtf file caused issues with indexing its a protein coding gene at the end of chrY.