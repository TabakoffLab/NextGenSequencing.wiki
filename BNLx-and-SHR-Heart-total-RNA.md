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

| sample | lane | Number of Paired-End Reads | Number of Read Fragments |
|:------:|:----:|:--------------------------:|:------------------------:|
|  SHR1  | L005 |         93,230,933         |       186,461,866        |
|  SHR2  | L005 |         90,153,294         |       180,306,588        |
|  SHR3  | L006 |         93,942,566         |       187,885,132        |
|  SHR4  | L006 |        103,778,181         |       207,556,362        |
| BNLx1  | L007 |        102,416,734         |       204,833,468        |
| BNLx2  | L007 |        105,346,919         |       210,693,838        |
| BNLx3  | L008 |        101,549,816         |       203,099,632        |
| BNLx4  | L008 |         99,254,730         |       198,509,460        |


3. Trim reads for adaptors and for quality - DONE
---------------
```
qsub -q smp /home/saba/BNLx.SHR.Heart.totalRNA/programs/trimReads.yucca.sh
```

4. Characterize Trimmed Reads - DONE
---------------
```
qsub -q smp /home/saba/BNLx.SHR.Heart.totalRNA/programs/countTrimmedReads.sh
```




Trimmed Reads/Read Fragments
---------------------------

| sample | lane | Number of Paired-End Reads | Number of Read Fragments | Average Read Fragment Length After Trimming (first read fragment) | Average Read Fragment Length After Trimming (second read fragment) | Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:------:|:----:|:--------------------------:|:------------------------:|:-----------------------------------------------------------------:|:------------------------------------------------------------------:|:---------------------------------------:|:------------------------------------------------------:|
| BNLx1  | L007 |        102,416,734         |       204,833,468        |                               96.9                                |                                94.1                                |               198,942,138               |                         97.1%                          |
| BNLx2  | L007 |        105,346,919         |       210,693,838        |                               98.4                                |                                95.6                                |               204,310,380               |                         97.0%                          |
| BNLx3  | L008 |        101,549,816         |       203,099,632        |                               96.5                                |                                93.1                                |               192,526,482               |                         94.8%                          |
| BNLx4  | L008 |         99,254,730         |       198,509,460        |                               96.8                                |                                93.9                                |               190,600,766               |                         96.0%                          |
|  SHR1  | L005 |         93,230,933         |       186,461,866        |                               97.9                                |                                94.6                                |               180,414,634               |                         96.8%                          |
|  SHR2  | L005 |         90,153,294         |       180,306,588        |                               96.3                                |                                93.3                                |               175,320,928               |                         97.2%                          |
|  SHR3  | L006 |         93,942,566         |       187,885,132        |                               97.7                                |                                94.2                                |               180,684,706               |                         96.2%                          |
|  SHR4  | L006 |        103,778,181         |       207,556,362        |                               98.2                                |                                94.8                                |               199,355,280               |                         96.0%                          |



5. Align to strain-specific genome - RUNNING
---------------
```
qsub -q smp /home/data/saba/BNLx.SHR.Heart.totalRNA/programs/tophatAlign.02Jun14.sh
```

