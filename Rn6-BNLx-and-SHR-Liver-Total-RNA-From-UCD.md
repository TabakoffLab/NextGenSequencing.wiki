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
| BNLx3  |  BNLx  | L001 |   86,664,959  |  173,329,918  |
| SHRH1  |  SHR   | L005 |  109,987,327   |   219,974,654    |
| SHRH5  |  SHR   | L006 |   96,770,957   |   193,541,914    |
| SHRL25 |  SHR   | L001 |  107,292,873  |  214,585,746  |


3. Trim Reads for Adaptors and for Quality - DONE
--------------------------------------------
```

```

4. Characterizing Trimmed Reads - DONE
----------------------------------

Trimmed Reads/Read Fragments
---------------------------

| sample | Number of Paired-End Reads | Number of Read Fragments | Average Read Fragment Length After Trimming (first read fragment) | Average Read Fragment Length After Trimming (second read fragment) | Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:------:|:--------------------------:|:------------------------:|:-----------------------------------------------------------------:|:------------------------------------------------------------------:|:---------------------------------------:|:------------------------------------------------------:|
| BNLx1 |  119,624,256  |  239,248,512  | 93.9 | 91.4 |  234,328,934  | 97.9 |
| BNLx2 |  104,944,610  |  209,889,220  | 96.3 | 95.6 |  207,428,126  | 98.8 |
| BNLx3 |  86,664,959  |  173,329,918  | 98.9 | 88.5 |  172,398,814  | 99.5 |
| SHR1 |  109,987,327  |  219,974,654  | 97.6 | 96.7 |  217,662,750  | 98.9 |
| SHR2 |  96,770,957  |  193,541,914  | 96.3 | 95.3 |  190,585,118  | 98.5 |
| SHR3 |  107,292,873  |  214,585,746  | 99.1 | 88.2 |  213,344,602  | 99.4 |

Total Number of Paired End Reads After Trimming: 

Total Number of Read Fragments After Trimming: 

Average Number of Paired End Reads Per Sample After Trimming:  


4. Align to rRNA - Done
---------------
/storage/mahaffey/BNLx.SHR.Liver.totalRNA/alignBatch.sh  
calls:  
/home/mahaffey/alignrRNA.sh  
for each sample.  

Proportion of Reads Aligned to rRNA
-----------------------------------

| Sample | Number of Paired-End Reads After Trimming | Number of Paired-End Reads with at Least One Fragment Aligned to rRNA | Percent of Paired-End Reads Aligned to rRNA | Number of Paired-End Reads NOT Aligned to rRNA |
|:------:|:-----------------------------------------:|:---------------------------------------------------------------------:|:-------------------------------------------:|:----------------------------------------------:|
| BNLx1 |  117,164,467.00  |  27,419,057  | 23.4 |  89,745,410 |
| BNLx2 |  103,714,063.00  |  21,989,105  | 21.2 |  81,724,958 |
| BNLx3 |  86,199,407.00  |  5,569,254  | 6.5 |  80,630,153 |
| SHR1 |  108,831,375.00  |  6,478,594  | 6.0 |  102,352,781 |
| SHR2 |  95,292,559.00  |  6,599,102  | 6.9 |  88,693,457 |
| SHR3 |  106,672,301.00  |  11,500,107  | 10.8 |  95,172,194 |



5. Align to strain-specific genome - DONE
---------------

### Statistics on Alignment to Genome
|                           Label                           | BNLx (num) | BNLx (pct) | SHR (num) | SHR (pct) |
|:---------------------------------------------------------:|:-----------:|:-----------:|:-----------:|:-----------:|
| number of paired-end reads |  252,100,521  |  |  286,218,432  |  |
| number of left reads mapped to genome |  233,084,621  | 92.5 |  268,892,373  | 93.9 |
| number of right reads mapped to genome |  232,893,409  | 92.4 |  266,198,716  | 93.0 |
| number of mapped left reads with multiple alignments |  30,801,701  | 13.2 |  41,935,337  | 15.6 |
| number of mapped right reads with multiple alignments |  31,023,265  | 13.3 |  41,686,539  | 15.7 |
| number of mapped left reads with more than 20 alignments |  1,096,166  | 0.5 |  925,740  | 0.3 |
| number of mapped right reads with more than 20 alignments |  1,109,675  | 0.5 |  930,100  | 0.3 |
| number of mapped read pairs |  225,210,532  | 89.3 |  259,175,064  | 90.6 |
| number of mapped read pairs with multiple alignments |  29,395,647  | 13.1 |  40,352,115  | 15.6 |
| number of mapped read pairs with discordant alignments |  3,033,108  | 1.3 |  3,823,968  | 1.5 |
| concordant pair alignment |  | 88.1 |  | 89.2 |

6. RSEM - DONE
---------------