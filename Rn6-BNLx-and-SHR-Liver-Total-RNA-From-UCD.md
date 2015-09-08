Initial Quality Control of Liver RNA-Seq Reads From UCD Genomics Core (received 4/1/14)
=========================
* 6 liver ribosomal RNA depleted total RNA samples, SHR1, SHR5, SHR25, BNLx1, BNLx2, and BNLx3
* synthetic spikes included Mix 1 in SHR1, BNLx1, and BNLx2 and Mix 2 in SHR5, SHR25, and BNLx3
* 2X100 paired end reads using the stranded protocol


1. Unzip FASTQ files - DONE
----------------------------
```
qsub -q smp-q /home/saba/BNLx.SHR.Liver.totalRNA.UCD/programs/unzip.yucca.sh
```

2. Determine number of reads sent for each sample - DONE copied from rn5 version
----------------------------------------------------------

Raw Reads/Read Fragments From UCD Genomic Core
---------------------------

| sample | strain | lane | numPairedReads | numReadFragments |
|:------:|:------:|:----:|:--------------:|:----------------:|
| BNLx1  |  BNLx  | L005 |  119,624,256   |   239,248,512    |
| BNLx2  |  BNLx  | L006 |  104,944,610   |   209,889,220    |
| BNLx3  |  BNLx  | L007 |   69,001,559   |   138,003,118    |
| SHRH1  |  SHR   | L005 |  109,987,327   |   219,974,654    |
| SHRH5  |  SHR   | L006 |   96,770,957   |   193,541,914    |
| SHRL25 |  SHR   | L007 |   82,591,985   |   165,183,970    |


3. Trim Reads for Adaptors and for Quality - DONE
--------------------------------------------
```

```

4. Characterizing Trimmed Reads - DONE
----------------------------------

Effect of Trimming Adapters and Poor Quality Base Calls
---------------------------

Trimmed Reads/Read Fragments
---------------------------

| sample | Number of Paired-End Reads | Number of Read Fragments | Average Read Fragment Length After Trimming (first read fragment) | Average Read Fragment Length After Trimming (second read fragment) | Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:------:|:--------------------------:|:------------------------:|:-----------------------------------------------------------------:|:------------------------------------------------------------------:|:---------------------------------------:|:------------------------------------------------------:|
| BNLx1  |  |  |  |  |  |  |
| BNLx2  |  |  |  |  |  |  |
| BNLx3  |  |  |  |  |  |  |
| BNLx4  |  |  |  |  |  |  |
|  SHR1  |  |  |  |  |  |  |
|  SHR2  |  |  |  |  |  |  |
|  SHR3  |  |  |  |  |  |  |
|  SHR4  |  |  |  |  |  |  |

Total Number of Paired End Reads After Trimming: 

Total Number of Read Fragments After Trimming: 

Average Number of Paired End Reads Per Sample After Trimming:  


4. Align to rRNA - Done
---------------
/storage/mahaffey/BNLx.SHR.Heart.totalRNA/alignBatch.sh  
calls:  
/home/mahaffey/alignrRNA.sh  
for each sample.  

Proportion of Reads Aligned to rRNA
-----------------------------------

| Sample | Number of Paired-End Reads After Trimming | Number of Paired-End Reads with at Least One Fragment Aligned to rRNA | Percent of Paired-End Reads Aligned to rRNA | Number of Paired-End Reads NOT Aligned to rRNA |
|:------:|:-----------------------------------------:|:---------------------------------------------------------------------:|:-------------------------------------------:|:----------------------------------------------:|
| BNLx1 |  |    |  |  |
| BNLx2 |  |    |  |  |
| BNLx3 |  |    |  |  |
| BNLx4 |  |    |  |  |
| SHR1 |  |    |  |  |
| SHR2 |  |    |  |  |
| SHR3 |  |    |  |  |
| SHR4 |  |    |  |  |