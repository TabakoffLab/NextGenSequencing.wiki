Rn6 RI Panel - Batch 2 (Liver) Total RNA RNA-Seq
========================================================

* **Description needs additional Detail and Verification**
* tissues received from Dr. Michal Pravenec at Academy of Sciences of the Czech Republic, Prague, Czech Republic
* ribosomal RNA depleted total RNA
* 2X100 reads using the stranded protocol
* sequencing done by Beckman Coulter Genomics - received July 17, 2015
* synthetic spike-in were added to each sample ?
  *  ??? have mix 1; ??? have mix 2
  

1. Count Zipped Raw Files 
---------------
```
/storage/saba/Rat.RI.Liver.totalRNA.batch2/rawReads/count.pbs
```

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
/storage/saba/Rat.RI.Liver.totalRNA.batch2/trim.pbs
```


3. Characterize Trimmed Reads - DONE
---------------

Trimmed Reads/Read Fragments
---------------------------

| sample  | lane | Number of Paired-End Reads | Number of Read Fragments | Average Read Fragment Length After Trimming (first read fragment) | Average Read Fragment Length After Trimming (second read fragment) | Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:-------:|:----:|:--------------------------:|:------------------------:|:-----------------------------------------------------------------:|:------------------------------------------------------------------:|:---------------------------------------:|:------------------------------------------------------:|



Total Number of Paired End Reads After Trimming:    
Total Number of Read Fragments After Trimming:     
Average Number of Paired End Reads Per Sample After Trimming:     

4. Align to ribosomal RNA - DONE
---------------------------
```
/storage/saba/Rat.RI.Liver.totalRNA.batch2/alignBatch.sh
```

Proportion of Reads Aligned to rRNA
-----------------------------------

| Sample  | Number of Paired-End Reads After Trimming | Number of Paired-End Reads with at Least One Fragment Aligned to rRNA | Percent of Paired-End Reads Aligned to rRNA | Number of Paired-End Reads NOT Aligned to rRNA |
|:-------:|:-----------------------------------------:|:---------------------------------------------------------------------:|:-------------------------------------------:|:----------------------------------------------:|


5. RSEM - Quantitation (Strain Specific Ensembl Transcriptome) - DONE
---------------------------
```
/storage/saba/Rat.RI.Liver.totalRNA.batch2/RSEM/rsem1.pbs
/storage/saba/Rat.RI.Liver.totalRNA.batch2/RSEM/rsem2.pbs
/storage/saba/Rat.RI.Liver.totalRNA.batch2/RSEM/rsem3.pbs
/storage/saba/Rat.RI.Liver.totalRNA.batch2/RSEM/rsem4.pbs
/storage/saba/Rat.RI.Liver.totalRNA.batch2/RSEM/rsem5.pbs
/storage/saba/Rat.RI.Liver.totalRNA.batch2/RSEM/rsem6.pbs
/storage/saba/Rat.RI.Liver.totalRNA.batch2/RSEM/rsem7.pbs
/storage/saba/Rat.RI.Liver.totalRNA.batch2/RSEM/rsem8.pbs
```