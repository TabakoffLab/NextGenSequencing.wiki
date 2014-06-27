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



5. Align to strain-specific genome - DONE
---------------
```
qsub -q smp /home/data/saba/BNLx.SHR.Heart.totalRNA/programs/updateRatGenome.wChrM.sh
qsub -q smp /home/data/saba/BNLx.SHR.Heart.totalRNA/programs/tophatAlign.10Jun14.sh
```

6. Sort and merge BAM files by strain - DONE
---------------
```
qsub -q smp /home/data/saba/BNLx.SHR.Heart.totalRNA/programs/sortAndMerge.heart.sh
```


7. Create BigWig Files - RUNNING (started 6/27/14)
---------------

```
qsub -q smp /home/data/saba/BNLx.SHR.Heart.totalRNA/programs/createBigWig.heart.sh
```

8. Characterize aligned reads
---------------

**move files**
```
cd /home/data/saba/BNLx.SHR.Heart.totalRNA/alignedReads
get ./BNLx1.withMT/align_summary.txt align_summary.BNLx1.txt
get ./BNLx2.withMT/align_summary.txt align_summary.BNLx2.txt
get ./BNLx3.withMT/align_summary.txt align_summary.BNLx3.txt
get ./BNLx4.withMT/align_summary.txt align_summary.BNLx4.txt
get ./SHR1.withMT/align_summary.txt align_summary.SHR1.txt
get ./SHR2.withMT/align_summary.txt align_summary.SHR2.txt
get ./SHR3.withMT/align_summary.txt align_summary.SHR3.txt
get ./SHR4.withMT/align_summary.txt align_summary.SHR4.txt
```




### Statistics on Alignment to Genome
|                           Label                           | BNLx1 (num) | BNLx1 (pct) | BNLx2 (num) | BNLx2 (pct) | BNLx3 (num) | BNLx3 (pct) | BNLx4 (num) | BNLx4 (pct) | SHR1 (num)  | SHR1 (pct) | SHR2 (num)  | SHR2 (pct) | SHR3 (num)  | SHR3 (pct) | SHR4 (num)  | SHR4 (pct) |
|:---------------------------------------------------------:|:-----------:|:-----------:|:-----------:|:-----------:|:-----------:|:-----------:|:-----------:|:-----------:|:-----------:|:----------:|:-----------:|:----------:|:-----------:|:----------:|:-----------:|:----------:|
|                number of paired-end reads                 |  99,471,069 |   100.00%   | 102,155,190 |   100.00%   |  96,263,241 |   100.00%   |  95,300,383 |   100.00%   |  90,207,317 |  100.00%   |  87,660,464 |  100.00%   |  90,342,353 |  100.00%   |  99,677,640 |  100.00%   |
|           number of left reads mapped to genome           |  96,099,190 |   96.61%    |  99,414,726 |   97.32%    |  92,875,995 |   96.48%    |  92,741,938 |   97.32%    |  86,129,201 |   95.48%   |  83,379,109 |   95.12%   |  86,583,264 |   95.84%   |  95,680,640 |   95.99%   |
|          number of right reads mapped to genome           |  96,191,720 |   96.70%    |  99,063,448 |   96.97%    |  92,506,067 |   96.10%    |  92,222,500 |   96.77%    |  85,672,836 |   94.97%   |  83,432,400 |   95.18%   |  86,002,425 |   95.20%   |  95,050,388 |   95.36%   |
|   number of mapped left reads with multiple alignments    |   6,764,988 |    6.80%    |   8,581,245 |    8.40%    |   6,400,667 |    6.65%    |   7,015,969 |    7.36%    |  10,330,133 |   11.45%   |   6,866,957 |   7.83%    |  17,864,134 |   19.77%   |  10,923,760 |   10.96%   |
|   number of mapped right reads with multiple alignments   |   6,794,400 |    6.83%    |   8,542,088 |    8.36%    |   6,383,380 |    6.63%    |   6,973,523 |    7.32%    |  10,286,726 |   11.40%   |   6,918,587 |   7.89%    |  17,661,293 |   19.55%   |  10,872,088 |   10.91%   |
| number of mapped left reads with more than 20 alignments  |     295,217 |    0.30%    |     318,503 |    0.31%    |     288,957 |    0.30%    |     293,984 |    0.31%    |     380,016 |   0.42%    |     310,156 |   0.35%    |     669,040 |   0.74%    |     415,125 |   0.42%    |
| number of mapped right reads with more than 20 alignments |     295,576 |    0.30%    |     318,752 |    0.31%    |     289,475 |    0.30%    |     294,141 |    0.31%    |     380,161 |   0.42%    |     310,376 |   0.35%    |     669,222 |   0.74%    |     415,345 |   0.42%    |
|                number of mapped read pairs                |  94,181,427 |   94.68%    |  97,530,816 |   95.47%    |  90,673,751 |   94.19%    |  90,895,082 |   95.38%    |  83,404,256 |   92.46%   |  80,850,162 |   92.23%   |  83,820,623 |   92.78%   |  92,800,215 |   93.10%   |
|   number of mapped read pairs with multiple alignments    |   6,596,783 |    6.63%    |   8,356,292 |    8.18%    |   6,203,212 |    6.44%    |   6,823,907 |    7.16%    |  10,010,820 |   11.10%   |   6,671,324 |   7.61%    |  17,278,559 |   19.13%   |  10,621,455 |   10.66%   |
|  number of mapped read pairs with discordant alignments   |   1,128,355 |    1.13%    |   1,315,746 |    1.29%    |   1,535,279 |    1.59%    |   1,025,882 |    1.08%    |   1,393,599 |   1.54%    |   1,221,999 |   1.39%    |   1,530,211 |   1.69%    |   1,783,508 |   1.79%    |


### Characteristics of Alignments - RUNNING (started 6/27/14)
```
qsub -q smp /home/data/saba/BNLx.SHR.Heart.totalRNA/programs/countByChrom.heart.sh
```


9. Transcriptome Reconstruction (Ensembl-Guided) - RUNNING (started 6/26/14)
---------------
```
qsub -q smp /home/data/saba/BNLx.SHR.Heart.totalRNA/programs/reconSHR.heart.sh
qsub -q smp /home/data/saba/BNLx.SHR.Heart.totalRNA/programs/reconBNLx.heart.sh
```


