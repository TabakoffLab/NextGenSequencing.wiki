Rn6 BNLx and SHR Brain ribosomal RNA depleted total RNA
=========================
* 6 brain ribosomal RNA depleted total RNA samples, SHR1, SHR2, SHR3, BNLx1, BNLx2, and BNLx3
  * 2X100 paired end reads using the unstranded protocol

Raw Reads/Read Fragments- copied from rn5
---------------------------

| sample | Number of Paired-End Reads | Number of Read Fragments |
|:------:|:--------------------------:|:------------------------:|
| BNLx1  |         90,846,224         |       181,692,448        |
| BNLx2  |        101,364,795         |       202,729,590        |
| BNLx3  |        103,455,074         |       206,910,148        |
|  SHR1  |         98,205,223         |       196,410,446        |
|  SHR2  |         99,380,646         |       198,761,292        |
|  SHR3  |        151,429,599         |       302,859,198        |

1. Unzip/UnTar and rezip files individually
---------------
  /home/mahaffey/unTarGzip.sh

  /home/mahaffey/zipFastq.sh

2. Trim reads for adaptors and for quality - DONE
---------------
  /home/mahaffey/trim.sh

  Trimmed Reads/Read Fragments
---------------------------

| sample | Number of Paired-End Reads | Number of Read Fragments | Average Read Fragment Length After Trimming (first read fragment) | Average Read Fragment Length After Trimming (second read fragment) | Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:------:|:--------------------------:|:------------------------:|:-----------------------------------------------------------------:|:------------------------------------------------------------------:|:---------------------------------------:|:------------------------------------------------------:|
| BNLx1  |  90,846,224 | 181,692,448 | 96.5 | 94.9 |  175,458,372.00  | 96.6 |
| BNLx2  | 101,364,795 | 202,729,590 | 97.5 | 96.0 |  189,428,852.00  | 93.4 |
| BNLx3  | 103,455,074 | 206,910,148 | 98.0 | 96.6 |  203,580,760.00  | 98.4 |
|  SHR1  | 98,205,223 | 196,410,446 | 97.5 | 95.8 |  190,592,006.00  | 97.0 |
|  SHR2  | 99,380,646 | 198,761,292 | 97.7 | 96.4 |  188,717,654.00  | 94.9 |
|  SHR3  | 151,429,599 | 302,859,198 | 97.5 | 95.9 |  299,216,224.00  | 98.8 |

3. Align to rRNA - Rerunning SHR3 seems the output was truncated causing the high % of reads as mapping to rRNA.
---------------
/storage/mahaffey/BNLx.SHR.Brain.totalRNA/alignBatch.sh
calls:
/home/mahaffey/alignrRNA.sh
for each sample.

Proportion of Reads Aligned to rRNA
-----------------------------------

| Sample | Number of Paired-End Reads After Trimming | Number of Paired-End Reads with at Least One Fragment Aligned to rRNA | Percent of Paired-End Reads Aligned to rRNA | Number of Paired-End Reads NOT Aligned to rRNA |
|:------:|:-----------------------------------------:|:---------------------------------------------------------------------:|:-------------------------------------------:|:----------------------------------------------:|
| BNLx1 | 87,729,186.00  | 1,774,056.00 | 2.02 | 85,955,130.00 |
| BNLx2 | 94,714,426.00  | 1,387,718.00 | 1.47 | 93,326,708.00 |
| BNLx3 | 101,790,380.00  | 1,363,903.00 | 1.34 | 100,426,477.00 | 
| SHR1 | 95,296,003.00  | 1,125,652.00 | 1.18 | 94,170,351.00 |
| SHR2 | 94,358,827.00  | 1,158,610.00 | 1.23 | 93,200,217.00 |
| SHR3 | 149,608,112.00  | 98,658,762.00 | 65.94 | 50,949,350.00 | 


7. Align to strain-specific genome - Must rerun SHR with corrected SHR3
---------------

### Statistics on Alignment to Genome
|                           Label                           | BNLx1 (num) | BNLx1 (pct) | BNLx2 (num) | BNLx2 (pct) | BNLx3 (num) | BNLx3 (pct) | BNLx4 (num) | BNLx4 (pct) | SHR1 (num) | SHR1 (pct) | SHR2 (num) | SHR2 (pct) | SHR3 (num) | SHR3 (pct) | SHR4 (num) | SHR4 (pct) |
|:---------------------------------------------------------:|:-----------:|:-----------:|:-----------:|:-----------:|:-----------:|:-----------:|:-----------:|:-----------:|:----------:|:----------:|:----------:|:----------:|:----------:|:----------:|:----------:|:----------:|
| number of paired-end reads |  |  |  | | | |  | | |  |  |  |  |  |  |
| number of left reads mapped to genome |  |  |  | | | |  | | |  |  |  |  |  |  |
| number of right reads mapped to genome |  |  |  | | | |  | | |  |  |  |  |  |  |
| number of mapped left reads with multiple alignments |  |  |  | | | |  | | |  |  |  |  |  |  |
| number of mapped right reads with multiple alignments |  |  |  | | | |  | | |  |  |  |  |  |  |
| number of mapped left reads with more than 20 alignments |  |  |  | | | |  | | |  |  |  |  |  |  |
| number of mapped right reads with more than 20 alignments |  |  |  | | | |  | | |  |  |  |  |  |  |
| number of mapped read pairs |  |  |  | | | |  | | |  |  |  |  |  |  |
| number of mapped read pairs with multiple alignments   |  |  |  | | | |  | | |  |  |  |  |  |  |
|number of mapped read pairs with discordant alignments  |  |  |  | | | |  | | |  |  |  |  |  |  |

8. RSEM - Must rerun with corrected SHR3
---------------
