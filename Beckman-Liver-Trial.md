Information taken from processingRawReads.txt

Initial Quality Control of Liver RNA-Seq Reads From Beckman (received 3/25/14)
=========================
* 2 liver ribosomal RNA depleted total RNA samples, BN-Lx3 and SHR1
* synthetic spikes included Mix 1 in SHR1 and Mix 2 in BN-Lx3
* 2X100 paired end reads using the stranded protocol


1. Unzip FASTQ files - DONE
----------------------------
```
cd /data/Users/hi-seq/BNLx.SHR.Liver.totalRNA.Beckman.25Mar14/rawReads
gzip -d *.gz
```

2. Determine number of reads sent for each sample - DONE
----------------------------------------------------------
```
##  Determine Number of Reads Generated - number of rows divided by 4  ##
wc -l *.fastq > /data/Tabastore3/LauraS/BNLx.SHR/RNA-Seq.Liver/data/numberReads.BNLx.SHR.Liver.25Mar14.txt
```


```r
rm(list = ls())
options(stringsAsFactors = FALSE)
setwd("/Volumes/LauraS/BNLx.SHR/RNA-Seq.Liver/data/")
rawCounts = read.table(file = "numberReads.BNLx.SHR.Liver.25Mar14.txt", sep = " ", 
    header = FALSE, fill = TRUE)
rawCounts = rawCounts[is.na(rawCounts$V2), ]
rawCounts$readFrag = as.numeric(rawCounts$V3)/4
```


BNLx3 = 150,598,054 read fragments (75,299,027 paired reads)  
SHR1 = 153,528,402 read fragments (76,764,201 paired reads)


3. Trim Reads for Adaptors and for Quality - DONE
--------------------------------------------
```
export PATH=$HOME/bin:$PATH
export PYTHONPATH=$HOME/bin:$PYTHONPATH

cd /data/Users/hi-seq/BNLx.SHR.Liver.totalRNA.Beckman.25Mar14/

trim_galore --paired --stringency 3 -a GATCGGAAGAGCACACGTCTGAACTCCAGTCACCCGTCCCGATCTCGTATGCCGTCTTCTGCTTG -a2 AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGTAGATCTCGGTGGTCGCCGTATCATT -q 20 -o ./trimmedReads/ ./rawReads/BN_LX-3_CTTGTA_R1.fastq ./rawReads/BN_LX-3_CTTGTA_R2.fastq
trim_galore --paired --stringency 3 -a GATCGGAAGAGCACACGTCTGAACTCCAGTCACCCGTCCCGATCTCGTATGCCGTCTTCTGCTTG -a2 AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGTAGATCTCGGTGGTCGCCGTATCATT -q 20 -o ./trimmedReads/ ./rawReads/SHR_H-1_CGATGT_R1.fastq ./rawReads/SHR_H-1_CGATGT_R2.fastq
```

4. Characterizing Trimmed Reads - DONE
----------------------------------
```
export PATH=$HOME/bin:$PATH
export PYTHONPATH=$HOME/bin:$PYTHONPATH

cd /data/Users/hi-seq/BNLx.SHR.Liver.totalRNA.Beckman.25Mar14/trimmedReads
awk  '/@HWI/ {getline; print length($0)}' BN*.fq | awk '{sum+=$1} END { print "BNLx3","\t",sum/NR,"\t",NR}' > /data/Tabastore3/LauraS/BNLx.SHR/RNA-Seq.Liver/data/trimmedInfo.BNLx.SHR.Liver.25Mar14.txt
awk  '/@HWI/ {getline; print length($0)}' SHR*.fq | awk '{sum+=$1} END { print "SHR1","\t",sum/NR,"\t",NR}' >> /data/Tabastore3/LauraS/BNLx.SHR/RNA-Seq.Liver/data/trimmedInfo.BNLx.SHR.Liver.25Mar14.txt
```


```r
rm(list = ls())
options(stringsAsFactors = FALSE)
setwd("/Volumes/LauraS/BNLx.SHR/RNA-Seq.Liver/data/")
trimmed = read.table(file = "trimmedInfo.BNLx.SHR.Liver.25Mar14.txt", sep = "\t", 
    header = FALSE, row.names = 1)
```


BNLx3:
------
Average read fragment length = 97.87  
Number of read fragments that remain after trimming = 149,653,216

SHR1:
------
Average read fragment length = 96.8  
Number of read fragments that remain after trimming = 152,303,118


5.  Generate Strain-Specific Genomes Including Spike-In Sequences
-------------------------------------------
```
cd /data/Tabastore3/LauraS/index
cat /data/Tabastore3/LauraS/BNLx.SHR/RNA-Seq/index/BNLX_rn5_Genome.fa /data/Tabastore3/LauraS/BxH.HxB.Rats/RNA-Seq/spikeSource/ERCC92.fa > BNLx_rn5_wSpikes.fa
bowtie2-build BNLx_rn5_wSpikes.fa BNLx_rn5_wSpikes

cd /data/Tabastore3/LauraS/BxH.HxB.Rats/RNA-Seq/index/
cp SHR_rn5_Genome.wSpikes* /data/Tabastore3/LauraS/index
```

##  NOT YET UPDATED

6. Alignment of Raw Reads to Strain-Specific Genomes
------------------------------------

7.  Characterization of Aligned Reads
---------------------------

8.  Examine Spike-In Expression 
-----------------------
