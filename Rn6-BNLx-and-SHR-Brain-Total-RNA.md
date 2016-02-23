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
| BNLx1 |  87,729,186.00  |  1,774,056.00  | 2.02 |  85,955,130 |
| BNLx2 |  94,714,426.00  |  1,387,718.00  | 1.47 |  93,326,708 |
| BNLx3 |  101,790,380.00  |  1,363,903.00  | 1.34 |  100,426,477 |
| SHR1 |  95,296,003.00  |  1,125,652.00  | 1.18 |  94,170,351 |
| SHR2 |  94,358,827.00  |  1,158,610.00  | 1.23 |  93,200,217 |
| SHR3 |  149,608,112.00  |  2,897,554.00  | 1.94 |  146,710,558 |


4. Align to strain-specific genome - DONE
---------------

### Statistics on Alignment to Genome
|                           Label                           | BNLx (num) | BNLx (pct) | SHR (num) | SHR (pct) |
|:---------------------------------------------------------:|:----------:|:----------:|:---------:|:---------:|
| number of paired-end reads |  279,708,315  |  |  334,081,126  |  |
| number of left reads mapped to genome |  268,688,342  | 96.1 |  318,162,657  | 95.2 |
| number of right reads mapped to genome |  267,182,623  | 95.5 |  314,997,166  | 94.3 |
| number of mapped left reads with multiple alignments |  22,649,864  | 8.4 |  27,749,025  | 8.7 |
| number of mapped right reads with multiple alignments |  22,537,510  | 8.4 |  27,374,665  | 8.7 |
| number of mapped left reads with more than 20 alignments |  1,645,489  | 0.6 |  2,054,825  | 0.6 |
| number of mapped right reads with more than 20 alignments |  1,647,121  | 0.6 |  2,056,067  | 0.7 |
| number of mapped read pairs |  262,083,822  | 93.7 |  307,666,413  | 92.1 |
| number of mapped read pairs with multiple alignments |  21,897,532  | 8.4 |  26,521,342  | 8.6 |
| number of mapped read pairs with discordant alignments |  4,396,528  | 1.7 |  5,506,923  | 1.8 |
| concordant pair alignment |  | 92.1 |  | 90.4 |

5. RSEM - DONE
---------------
