BNLx and SHR Brain ribosomal RNA depleted total RNA
=========================
* 6 brain ribosomal RNA depleted total RNA samples, SHR1, SHR2, SHR3, BNLx1, BNLx2, and BNLx3
  * 2X100 paired end reads using the unstranded protocol

1. Unzip raw reads - DONE
-----------------
```
qsub -q smp /home/data/saba/BNLx.SHR.Brain.totalRNA/programs/unzip.yucca.sh
```

2. Consolidate reads by sample and determine number of reads sent for each sample 
-------------------------------------------------
```
qsub -q smp /home/data/saba/BNLx.SHR.Brain.totalRNA/programs/countRawReads.sh
```




Raw Reads/Read Fragments
---------------------------

| sample | Number of Paired-End Reads | Number of Read Fragments |
|:------:|:--------------------------:|:------------------------:|
| BNLx1  |         90,846,224         |       181,692,448        |
| BNLx2  |        101,364,795         |       202,729,590        |
| BNLx3  |        103,455,074         |       206,910,148        |
|  SHR1  |         98,205,223         |       196,410,446        |
|  SHR2  |         99,380,646         |       198,761,292        |
|  SHR3  |        151,429,599         |       302,859,198        |



3. Trim reads for adaptors and for quality - DONE
---------------
```
qsub -q smp /home/data/saba/BNLx.SHR.Brain.totalRNA/programs/trimReads.yucca.sh
```


4.  Characterize trimmed reads - DONE
-----------
```
qsub -q smp /home/data/saba/BNLx.SHR.Brain.totalRNA/programs/countTrimmedReads.sh
```

```r
options(stringsAsFactors = FALSE)
setwd("/Volumes/LauraS/NextGenSeq/BNLx.SHR.Brain.totalRNA/")

trimmed = read.table(file = "data/trimmedReadCounts.26Jun14.txt", sep = "", 
    header = FALSE)
trimmed$file = unlist(lapply(strsplit(trimmed$V1, split = "/", fixed = TRUE), 
    function(a) a[length(a)]))
trimmed$sample = unlist(lapply(strsplit(trimmed$file, split = ".", fixed = TRUE), 
    function(a) a[1]))
trimmed$read = unlist(lapply(strsplit(trimmed$file, split = ".", fixed = TRUE), 
    function(a) unlist(lapply(strsplit(a[2], split = "_", fixed = TRUE), function(a) a[1]))))

bySample = merge(trimmed[trimmed$read == "R1", c("sample", "V2", "V3")], trimmed[trimmed$read == 
    "R2", c("sample", "V2")], by = "sample")
bySample$numReadFrag = bySample$V3 * 2
colnames(bySample) = c("sample", "avgFragLength.R1", "numReads", "avgFragLength.R2", 
    "numReadFrag")

bySample = merge(readFragments, bySample, by = "sample")
bySample$pctReadsAfterTrim = paste(sprintf("%.1f", round(100 * bySample$numReads/as.numeric(gsub(",", 
    "", bySample$numPairedReads)), 1)), "%", sep = "")

forPrint2 = bySample[, c("sample", "numPairedReads", "numReadFragments", "avgFragLength.R1", 
    "avgFragLength.R2", "numReadFrag", "pctReadsAfterTrim")]
forPrint2$avgFragLength.R1 = sprintf("%.1f", round(forPrint2$avgFragLength.R1, 
    1))
forPrint2$avgFragLength.R2 = sprintf("%.1f", round(forPrint2$avgFragLength.R2, 
    1))
forPrint2$numReadFrag = prettyNum(forPrint2$numReadFrag, big.mark = ",")

colnames(forPrint2) = c("sample", "Number of Paired-End Reads", "Number of Read Fragments", 
    "Average Read Fragment Length After Trimming (first read fragment)", "Average Read Fragment Length After Trimming (second read fragment)", 
    "Number of Read Fragments After Trimming", "Percent of Read Fragments That Remained After Trimming")
```


Trimmed Reads/Read Fragments
---------------------------

| sample | Number of Paired-End Reads | Number of Read Fragments | Average Read Fragment Length After Trimming (first read fragment) | Average Read Fragment Length After Trimming (second read fragment) | Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:------:|:--------------------------:|:------------------------:|:-----------------------------------------------------------------:|:------------------------------------------------------------------:|:---------------------------------------:|:------------------------------------------------------:|
| BNLx1  |         90,846,224         |       181,692,448        |                               96.7                                |                                94.9                                |               175,440,236               |                         96.6%                          |
| BNLx2  |        101,364,795         |       202,729,590        |                               97.7                                |                                96.0                                |               189,391,052               |                         93.4%                          |
| BNLx3  |        103,455,074         |       206,910,148        |                               98.1                                |                                96.6                                |               203,559,392               |                         98.4%                          |
|  SHR1  |         98,205,223         |       196,410,446        |                               97.7                                |                                95.8                                |               190,582,634               |                         97.0%                          |
|  SHR2  |         99,380,646         |       198,761,292        |                               97.8                                |                                96.4                                |               188,637,976               |                         94.9%                          |
|  SHR3  |        151,429,599         |       302,859,198        |                               97.7                                |                                95.9                                |               299,201,504               |                         98.8%                          |


5.  Align trimmed reads to strain specific genomes including mitochondrial chromosome - DONE
----------------
```
qsub -q smp /home/data/saba/BNLx.SHR.Brain.totalRNA/programs/tophatAlign.13Jun14.sh
```

6.  Sort and merge BAM files by strain - DONE
----------------
```
qsub -q smp /home/data/saba/BNLx.SHR.Brain.totalRNA/programs/sortAndMerge.brain.sh
```

10.  Strain-Specific Transcriptome Reconstruction (Ensembl-Guided) - RUNNING (6/26/14)
--------------------------

```
qsub -q smp /home/data/saba/BNLx.SHR.Brain.totalRNA/programs/reconSHR.brain.sh
qsub -q smp /home/data/saba/BNLx.SHR.Brain.totalRNA/programs/reconBNLx.brain.sh
```
