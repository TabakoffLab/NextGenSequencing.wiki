Rn6 Inbred Panel - Batch 8 (Brain) Total RNA RNA-Seq
========================================================

1. Determine number of reads sent for each sample - DONE
-------------------------------------------------

Raw Reads/Read Fragments
---------------------------

| sample  | Number of Paired-End Reads | Number of Read Fragments |
|:-------:|:--------------------------:|:------------------------:|


Total Number of Paired End Reads:     
Total Number of Read Fragments:      
Average Number of Paired End Reads Per Sample:     

2. Trim reads for adaptors and for quality - DONE
---------------

```
trim_hisat.pbs
```


3. Characterize Trimmed Reads - DONE
---------------

Trimmed Reads/Read Fragments
---------------------------

| sample  | Number of Paired-End Reads | Number of Read Fragments | Average Read Fragment Length After Trimming (first read fragment) | Average Read Fragment Length After Trimming (second read fragment) | Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:-------:|:--------------------------:|:------------------------:|:-----------------------------------------------------------------:|:------------------------------------------------------------------:|:---------------------------------------:|:------------------------------------------------------:|


Total Number of Paired End Reads After Trimming:      
Total Number of Read Fragments After Trimming:     
Average Number of Paired End Reads Per Sample After Trimming:     

4. Align to ribosomal RNA - DONE
---------------------------
```
alignBatch.pbs
```

Proportion of Reads Aligned to rRNA
-----------------------------------

| Sample  | Number of Paired-End Reads After Trimming | Number of Paired-End Reads with at Least One Fragment Aligned to rRNA | Percent of Paired-End Reads Aligned to rRNA | Number of Paired-End Reads NOT Aligned to rRNA |
|:-------:|:-----------------------------------------:|:---------------------------------------------------------------------:|:-------------------------------------------:|:----------------------------------------------:|

 

Total Number of Paired End Reads After Trimming:      
Average Number of Paired End Reads Per Sample After Trimming:     

5. RSEM - Quantitation (Strain Specific Ensembl Transcriptome) - DONE
------------------
6. RSEM - Quantitation (Strain Specific Reconstructed Transcriptome) - DONE
------------------