BNLx and SHR Brain polyA+-selected RNA
=========================
* 6 brain polyA+-selected RNA samples, SHR1, SHR2, SHR3, BNLx1, BNLx2, and BNLx3
  * 2X100 paired end reads using the unstranded protocol

1. Unzip raw reads - DONE
-----------------
```
qsub -q smp /home/data/saba/BNLx.SHR.Brain.polyARNA/programs/unzip.yucca.sh
```

2. Consolidate reads by sample and determine number of reads sent for each sample - DONE
-------------------------------------------------
```
qsub -q smp /home/data/saba/BNLx.SHR.Brain.polyARNA/programs/countRawReads.sh
```




Raw Reads/Read Fragments
---------------------------

| sample | Number of Paired-End Reads | Number of Read Fragments |
|:------:|:--------------------------:|:------------------------:|
| BNLx1  |         44,299,616         |        88,599,232        |
| BNLx2  |         16,119,034         |        32,238,068        |
| BNLx3  |         16,801,510         |        33,603,020        |
|  SHR1  |         55,548,038         |       111,096,076        |
|  SHR2  |         29,305,338         |        58,610,676        |
|  SHR3  |         30,404,731         |        60,809,462        |



3. Trim reads for adaptors and for quality - DONE
---------------
```
qsub -q smp /home/data/saba/BNLx.SHR.Brain.polyARNA/programs/trimReads.yucca.sh
```

4. Count and characterize trimmed reads 
---------------------------------
```
qsub -q smp /home/data/saba/BNLx.SHR.Brain.polyARNA/programs/countTrimmedReads.sh
```




Trimmed Reads/Read Fragments
---------------------------

| sample | Number of Paired-End Reads | Number of Read Fragments | Average Read Fragment Length After Trimming (first read fragment) | Average Read Fragment Length After Trimming (second read fragment) | Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:------:|:--------------------------:|:------------------------:|:-----------------------------------------------------------------:|:------------------------------------------------------------------:|:---------------------------------------:|:------------------------------------------------------:|
| BNLx1  |         44,299,616         |        88,599,232        |                               95.2                                |                                95.1                                |                85,970,888               |                         97.0%                          |
| BNLx2  |         16,119,034         |        32,238,068        |                               95.2                                |                                95.2                                |                31,260,898               |                         97.0%                          |
| BNLx3  |         16,801,510         |        33,603,020        |                               95.2                                |                                95.1                                |                32,494,372               |                         96.7%                          |
|  SHR1  |         55,548,038         |       111,096,076        |                               95.1                                |                                95.0                                |               107,682,452               |                         96.9%                          |
|  SHR2  |         29,305,338         |        58,610,676        |                               95.6                                |                                95.6                                |                   5.7e+07               |                         97.3%                          |
|  SHR3  |         30,404,731         |        60,809,462        |                               95.0                                |                                95.0                                |                58,942,104               |                         96.9%                          |



5.  Align trimmed reads to strain specific genomes including mitochondrial chromosome (RUNNING - started 6/27/14)
----------------
```
qsub -q smp /home/data/saba/BNLx.SHR.Brain.polyARNA/programs/tophatAlign.27Jun14.sh
```

