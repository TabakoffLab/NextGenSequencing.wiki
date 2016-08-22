Rn6 RI Panel - Batch 6 (Brain) Total RNA RNA-Seq
========================================================

1. Determine number of reads sent for each sample -
-------------------------------------------------

Raw Reads/Read Fragments
---------------------------

| sample  | Number of Paired-End Reads | Number of Read Fragments |
|:-------:|:--------------------------:|:------------------------:|



Total Number of Paired End Reads:   
Total Number of Read Fragments:    
Average Number of Paired End Reads Per Sample:   

2. Trim reads for adaptors and for quality 
---------------

```
/home/mahaffey/trim_hisat.pbs
```


3. Characterize Trimmed Reads -
---------------

Trimmed Reads/Read Fragments
---------------------------

| sample  | Number of Paired-End Reads | Number of Read Fragments | Average Read Fragment Length After Trimming (first read fragment) | Average Read Fragment Length After Trimming (second read fragment) | Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:-------:|:--------------------------:|:------------------------:|:-----------------------------------------------------------------:|:------------------------------------------------------------------:|:---------------------------------------:|:------------------------------------------------------:|



Total Number of Paired End Reads After Trimming:    
Total Number of Read Fragments After Trimming:     
Average Number of Paired End Reads Per Sample After Trimming:   

4. Align to ribosomal RNA - Last samples are running
---------------------------
```
alignBatch.pbs
```

Proportion of Reads Aligned to rRNA
-----------------------------------

| Sample  | Number of Paired-End Reads After Trimming | Number of Paired-End Reads with at Least One Fragment Aligned to rRNA | Percent of Paired-End Reads Aligned to rRNA | Number of Paired-End Reads NOT Aligned to rRNA |
|:-------:|:-----------------------------------------:|:---------------------------------------------------------------------:|:-------------------------------------------:|:----------------------------------------------:|



5. RSEM - Quantitation (Strain Specific Ensembl Transcriptome) 