Rn6 RI Panel - Batch 6 (Liver) Total RNA RNA-Seq
========================================================

* **Description needs additional Detail and Verification**
* tissues received from Dr. Michal Pravenec at Academy of Sciences of the Czech Republic, Prague, Czech Republic
* ribosomal RNA depleted total RNA
* 2X100 reads using the stranded protocol
* sequencing done by 
* synthetic spike-in were added to each sample ?
  *  ??? have mix 1; ??? have mix 2
  

1. Trim/Count raw and trimmed files - Not run still copying to cherry-creek
---------------
```
/storage/udenver/mahaffey/Rat.RI.Liver.totalRNA.batch6/trim_hisat.pbs
```

Raw Reads/Read Fragments
---------------------------

| sample  | Number of Paired-End Reads | Number of Read Fragments |
|:-------:|:--------------------------:|:------------------------:|
| [BN-LX-3 R1] (NextGenSequencing/blob/master/Rat.RI.Liver.totalRNA.batch6/BN-LX-3-liver-total-RNA_S46_L008_R1_001_fastqc.html) | | |
| [BN-LX-3 R2] (../blob/master/Rat.RI.Liver.totalRNA.batch6/BN-LX-3-liver-total-RNA_S46_L008_R2_001_fastqc.html) | |


Total Number of Paired End Reads:   
Total Number of Read Fragments:    
Average Number of Paired End Reads Per Sample:   


2. Characterize Trimmed Reads - not run
---------------

Trimmed Reads/Read Fragments
---------------------------

| sample  | lane | Number of Paired-End Reads | Number of Read Fragments | Average Read Fragment Length After Trimming (first read fragment) | Average Read Fragment Length After Trimming (second read fragment) | Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:-------:|:----:|:--------------------------:|:------------------------:|:-----------------------------------------------------------------:|:------------------------------------------------------------------:|:---------------------------------------:|:------------------------------------------------------:|



Total Number of Paired End Reads After Trimming:    
Total Number of Read Fragments After Trimming:    
Average Number of Paired End Reads Per Sample After Trimming:       

3. Align to ribosomal RNA - not run
---------------------------
```
/storage/udenver/mahaffey/Rat.RI.Liver.totalRNA.batch6/alignBatch.sh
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