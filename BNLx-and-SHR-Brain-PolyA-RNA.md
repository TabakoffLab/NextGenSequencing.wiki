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



3. Trim reads for adaptors and for quality - RUNNING (6/26/14)
---------------
```
qsub -q smp /home/data/saba/BNLx.SHR.Brain.polyARNA/programs/trimReads.yucca.sh
```

