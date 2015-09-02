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

3. Align to rRNA - DONE
---------------
/home/mahaffey/alignrRNA.sh

**Currently - Converting to fastq and count**
