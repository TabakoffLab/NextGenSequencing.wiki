BN-Lx and SHR left ventricle total RNA RNA-Seq
========================================================

* 4 samples per strain (SHR1, SHR2, SHR3, SHR4, BNLx1, BNLx2, BNLx3, BNLx4)
* ribosomal RNA depleted total RNA
* 2X100 reads using the stranded protocol
* sequencing done by Beckman Coulter Genomics - received May 22, 2014
* synthetic spike-in were added to each sample (SHR1, SHR3, BNLx2, and BNLx4 have mix 1; SHR2, SHR4, BNLx1, and BNLx3 have mix 2)
  * Information regarding the spike-ins can be found here: http://products.invitrogen.com/ivgn/product/4456739

1. Unzip Files - DONE
---------------
```
qsub -q smp /home/saba/BNLx.SHR.Heart.totalRNA/programs/unzip.yucca.sh
```

2. Determine number of reads sent for each sample - DONE
-------------------------------------------------
```
qsub -q smp /home/saba/BNLx.SHR.Heart.totalRNA/programs/rawReadCounts.yucca.sh
```




Raw Reads/Read Fragments
---------------------------

| sample | strain | lane | numPairedReads | numReadFragments |
|:------:|:------:|:----:|:--------------:|:----------------:|
|  SHR1  |  SHR   | L005 |   93,230,933   |   186,461,866    |
|  SHR2  |  SHR   | L005 |   90,153,294   |   180,306,588    |
|  SHR3  |  SHR   | L006 |   93,942,566   |   187,885,132    |
|  SHR4  |  SHR   | L006 |  103,778,181   |   207,556,362    |
| BNLx1  |  BNLx  | L007 |  102,416,734   |   204,833,468    |
| BNLx2  |  BNLx  | L007 |  105,346,919   |   210,693,838    |
| BNLx3  |  BNLx  | L008 |  101,549,816   |   203,099,632    |
| BNLx4  |  BNLx  | L008 |   99,254,730   |   198,509,460    |


3. Trim reads for adaptors and for quality - RUNNING
---------------
```
qsub -q smp /home/saba/BNLx.SHR.Heart.totalRNA/programs/trimReads.yucca.sh
```

