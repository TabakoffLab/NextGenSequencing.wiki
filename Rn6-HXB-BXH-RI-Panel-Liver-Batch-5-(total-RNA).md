Rn6 RI Panel - Batch 5 (Liver) Total RNA RNA-Seq
========================================================

* **Description needs additional Detail and Verification**
* tissues received from Dr. Michal Pravenec at Academy of Sciences of the Czech Republic, Prague, Czech Republic
* ribosomal RNA depleted total RNA
* 2X100 reads using the stranded protocol
* sequencing done by 
* synthetic spike-in were added to each sample ?
  *  ??? have mix 1; ??? have mix 2
  

1. Trim/Count raw and trimmed files - DONE
---------------
```
/storage/udenver/mahaffey/Rat.RI.Liver.totalRNA.batch5/trim_hisat.pbs
```

Raw Reads/Read Fragments
---------------------------

| sample  | Number of Paired-End Reads | Number of Read Fragments |
|:-------:|:--------------------------:|:------------------------:|


Total Number of Paired End Reads:   
Total Number of Read Fragments:    
Average Number of Paired End Reads Per Sample:   


2. Characterize Trimmed Reads - DONE
---------------

Trimmed Reads/Read Fragments
---------------------------

| sample  | lane | Number of Paired-End Reads | Number of Read Fragments | Average Read Fragment Length After Trimming (first read fragment) | Average Read Fragment Length After Trimming (second read fragment) | Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:-------:|:----:|:--------------------------:|:------------------------:|:-----------------------------------------------------------------:|:------------------------------------------------------------------:|:---------------------------------------:|:------------------------------------------------------:|



Total Number of Paired End Reads After Trimming:    
Total Number of Read Fragments After Trimming:    
Average Number of Paired End Reads Per Sample After Trimming:       

3. Align to ribosomal RNA - Running
---------------------------
```
/storage/udenver/mahaffey/Rat.RI.Liver.totalRNA.batch5/alignBatch.sh
/storage/udenver/mahaffey/Rat.RI.Liver.totalRNA.batch5/alignBatch2.sh
```

Proportion of Reads Aligned to rRNA
-----------------------------------

| Sample  | Lane | Number of Paired-End Reads After Trimming | Number of Paired-End Reads with at Least One Fragment Aligned to rRNA | Percent of Paired-End Reads Aligned to rRNA | Number of Paired-End Reads NOT Aligned to rRNA |
|:-------:|:-------:|:-----------------------------------------:|:---------------------------------------------------------------------:|:-------------------------------------------:|:----------------------------------------------:|


4. RSEM - Quantitation (Strain Specific Ensembl Transcriptome) - Not yet run
---------------------------
```

```
5. RSEM - Quantitation (Strain Specific Reconstructed Transcriptome) - Not yet run
---------------------------
```

```