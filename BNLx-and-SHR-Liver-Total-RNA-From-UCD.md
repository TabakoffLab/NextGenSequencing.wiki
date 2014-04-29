Initial Quality Control of Liver RNA-Seq Reads From UCD Genomics Core (received 4/1/14)
=========================
* 6 liver ribosomal RNA depleted total RNA samples, SHR1, SHR5, SHR25, BNLx1, BNLx2, and BNLx3
* synthetic spikes included Mix 1 in SHR1, BNLx1, and BNLx2 and Mix 2 in SHR5, SHR25, and BNLx3
* 2X100 paired end reads using the stranded protocol


1. Unzip FASTQ files on Yucca - DONE
----------------------------
```
qsub -q smp-q /home/saba/BNLx.SHR.Liver.totalRNA.UCD/programs/unzip.yucca.sh
```

2. Determine number of reads sent for each sample - DONE
----------------------------------------------------------
```
qsub -q smp-q /home/saba/BNLx.SHR.Liver.totalRNA.UCD/programs/rawReadCounts.sh
```




Raw Reads/Read Fragments From UCD Genomic Core
---------------------------

| sample | strain | lane | numPairedReads | numReadFragments |
|:------:|:------:|:----:|:--------------:|:----------------:|
| BNLx1  |  BNLx  | L005 |  119,624,256   |   239,248,512    |
| SHRH1  |  SHR   | L005 |  109,987,327   |   219,974,654    |
| BNLx2  |  BNLx  | L006 |  104,944,610   |   209,889,220    |
| SHRH5  |  SHR   | L006 |   96,770,957   |   193,541,914    |
| BNLx3  |  BNLx  | L007 |   69,001,559   |   138,003,118    |
| SHRL25 |  SHR   | L007 |   82,591,985   |   165,183,970    |


3. Trim Reads for Adaptors and for Quality - DONE
--------------------------------------------
```
qsub -q smp-q /home/saba/BNLx.SHR.Liver.totalRNA.UCD/programs/trimReads.yucca.sh
```

4. Characterizing Trimmed Reads - DONE
----------------------------------
```
qsub -q smp-q /home/saba/BNLx.SHR.Liver.totalRNA.UCD/programs/countTrimmed.yucca.sh
```




Effect of Trimming Adapters and Poor Quality Base Calls
---------------------------


| sample | strain | lane | number of paired reads | number of read fragments | average trimmed read fragment length | number of trimmed read fragments | percent of fragments removed by trimming |
|:------:|:------:|:----:|:--------------:|:----------------:|:--------------------:|:-----------------------:|:--------------------:|
| BNLx1  |  BNLx  | L005 |  119,624,256   |   239,248,512    |        92.83         |       234,327,370       |        2.1%        |
| BNLx2  |  BNLx  | L006 |  104,944,610   |   209,889,220    |        96.09         |       207,427,684       |        1.2%        |
| BNLx3  |  BNLx  | L007 |   69,001,559   |   138,003,118    |        90.95         |       137,036,336       |        0.7%        |
| SHRH1  |  SHR   | L005 |  109,987,327   |   219,974,654    |        97.27         |       217,663,066       |        1.1%        |
| SHRH5  |  SHR   | L006 |   96,770,957   |   193,541,914    |        95.94         |       190,584,770       |        1.5%        |
| SHRL25 |  SHR   | L007 |   82,591,985   |   165,183,970    |        90.56         |       163,641,336       |       0.9%        |


5.  Generate Strain-Specific Genomes Including Spike-In Sequences - DONE
-------------------------------------------
```
qsub -q smp-q /home/saba/BNLx.SHR.Liver.totalRNA.UCD/programs/createGenomeIndex.yucca.sh
```

6. Alignment of Raw Reads to Strain-Specific Genomes - DONE
------------------------------------

```
qsub -q smp-q /home/saba/BNLx.SHR.Liver.totalRNA.UCD/programs/tophatAlign.15Apr14.sh
```

### Code from tophatAlign.15Apr14.sh
```
#!/bin/bash
module add bio/bowtie2
module add bio/tophat
tophat2 --library-type fr-firststrand -o /home/saba/BNLx.SHR.Liver.totalRNA.UCD/alignedReads/SHR1 -p 16 /home/saba/index/SHR_rn5_wSpikes /home/saba/BNLx.SHR.Liver.totalRNA.UCD/trimmedReads/SHR_H1_CGATGT_L005_R1_001_val_1.fq /home/saba/BNLx.SHR.Liver.totalRNA.UCD/trimmedReads/SHR_H1_CGATGT_L005_R2_001_val_2.fq
tophat2 --library-type fr-firststrand -o /home/saba/BNLx.SHR.Liver.totalRNA.UCD/alignedReads/SHR5 -p 16 /home/saba/index/SHR_rn5_wSpikes /home/saba/BNLx.SHR.Liver.totalRNA.UCD/trimmedReads/SHR_H5_TGACCA_L006_R1_001_val_1.fq /home/saba/BNLx.SHR.Liver.totalRNA.UCD/trimmedReads/SHR_H5_TGACCA_L006_R2_001_val_2.fq
tophat2 --library-type fr-firststrand -o /home/saba/BNLx.SHR.Liver.totalRNA.UCD/alignedReads/SHR25 -p 16 /home/saba/index/SHR_rn5_wSpikes /home/saba/BNLx.SHR.Liver.totalRNA.UCD/trimmedReads/SHR_L25_ACAGTG_L007_R1_001_val_1.fq /home/saba/BNLx.SHR.Liver.totalRNA.UCD/trimmedReads/SHR_L25_ACAGTG_L007_R2_001_val_2.fq
tophat2 --library-type fr-firststrand -o /home/saba/BNLx.SHR.Liver.totalRNA.UCD/alignedReads/BNLx1 -p 16 /home/saba/index/BNLx_rn5_wSpikes /home/saba/BNLx.SHR.Liver.totalRNA.UCD/trimmedReads/BNLX_1_GCCAAT_L005_R1_001_val_1.fq /home/saba/BNLx.SHR.Liver.totalRNA.UCD/trimmedReads/BNLX_1_GCCAAT_L005_R2_001_val_2.fq
tophat2 --library-type fr-firststrand -o /home/saba/BNLx.SHR.Liver.totalRNA.UCD/alignedReads/BNLx2 -p 16 /home/saba/index/BNLx_rn5_wSpikes /home/saba/BNLx.SHR.Liver.totalRNA.UCD/trimmedReads/BNLX_2_CAGATC_L006_R1_001_val_1.fq /home/saba/BNLx.SHR.Liver.totalRNA.UCD/trimmedReads/BNLX_2_CAGATC_L006_R2_001_val_2.fq
tophat2 --library-type fr-firststrand -o /home/saba/BNLx.SHR.Liver.totalRNA.UCD/alignedReads/BNLx3 -p 16 /home/saba/index/BNLx_rn5_wSpikes /home/saba/BNLx.SHR.Liver.totalRNA.UCD/trimmedReads/BNLX_3_CTTGTA_L007_R1_001_val_1.fq /home/saba/BNLx.SHR.Liver.totalRNA.UCD/trimmedReads/BNLX_3_CTTGTA_L007_R2_001_val_2.fq
```

7.  Characterization of Aligned Reads
---------------------------

### Statistics on Alignment to Genome
|                           Label                           |    BNLx1    | BNLx1 (%) |    BNLx2    | BNLx2 (%) |    BNLx3    | BNLx3 (%) |    SHR1     | SHR1 (%) |    SHR5     | SHR5 (%) |    SHR25    | SHR25 (%) |
|:---------------------------------------------------------:|:-----------:|:---------:|:-----------:|:---------:|:-----------:|:---------:|:-----------:|:--------:|:-----------:|:--------:|:-----------:|:---------:|
|                number of paired-end reads                 | 117,163,685 |  100.00%  | 103,713,842 |  100.00%  |  68,518,168 |  100.00%  | 108,831,533 | 100.00%  |  95,292,385 | 100.00%  |  81,820,668 |  100.00%  |
|           number of left reads mapped to genome           |  93,469,369 |  79.78%   |  85,894,081 |  82.82%   |  55,948,593 |  81.66%   |  87,079,069 |  80.01%  |  78,937,330 |  82.84%  |  66,505,163 |  81.28%   |
|          number of right reads mapped to genome           |  97,659,430 |  83.35%   |  86,640,055 |  83.54%   |  57,594,808 |  84.06%   |  87,728,886 |  80.61%  |  79,841,117 |  83.79%  |  68,322,575 |  83.50%   |
|   number of mapped left reads with multiple alignments    |  29,383,687 |  25.08%   |  25,237,328 |  24.33%   |   9,619,769 |  14.04%   |  16,517,465 |  15.18%  |  14,618,323 |  15.34%  |  19,262,569 |  23.54%   |
|   number of mapped right reads with multiple alignments   |  31,430,805 |  26.83%   |  25,815,068 |  24.89%   |   9,773,385 |  14.26%   |  16,820,059 |  15.46%  |  14,949,585 |  15.69%  |  19,511,480 |  23.85%   |
| number of mapped left reads with more than 20 alignments  |     731,095 |   0.62%   |     712,765 |   0.69%   |     619,728 |   0.90%   |     433,850 |  0.40%   |     525,423 |  0.55%   |     550,289 |   0.67%   |
| number of mapped right reads with more than 20 alignments |     736,680 |   0.63%   |     721,054 |   0.70%   |     623,645 |   0.91%   |     434,146 |  0.40%   |     529,002 |  0.56%   |     553,616 |   0.68%   |
|                number of mapped read pairs                |  90,810,176 |  77.51%   |  83,472,375 |  80.48%   |  54,125,731 |  78.99%   |  84,148,292 |  77.32%  |  76,531,891 |  80.31%  |  64,386,958 |  78.69%   |
|   number of mapped read pairs with multiple alignments    |  28,271,889 |  24.13%   |  24,243,716 |  23.38%   |   9,059,629 |  13.22%   |  15,692,807 |  14.42%  |  14,069,561 |  14.76%  |  18,785,278 |  22.96%   |
|  number of mapped read pairs with discordant alignments   |   1,140,180 |   0.97%   |   1,211,369 |   1.17%   |   1,103,284 |   1.61%   |   1,247,140 |  1.15%   |   1,538,946 |  1.61%   |   1,020,081 |   1.25%   |


8.  Examine Spike-In Expression - DONE
-----------------------

```
qsub -q smp-q /home/saba/BNLx.SHR.Liver.totalRNA.UCD/programs/quantifyControlSpikes.21Apr14.sh
```

NEED TO ADD MORE DETAIL HERE


9.  Sort and Merge Aligned Reads By Strain - DONE
--------------------------

```
qsub -q smp-q /home/saba/BNLx.SHR.Liver.totalRNA.UCD/programs/sortAndMerge.BandH.Liver.21Apr14.sh
```

10.  Strain-Specific Transcriptome Reconstruction - RUNNING
--------------------------

```
qsub -q smp-q /home/saba/BNLx.SHR.Liver.totalRNA.UCD/programs/transRecon.BandH.Liver.22Apr14.sh
```
