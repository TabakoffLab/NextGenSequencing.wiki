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
| HXB10_3 |  86,191,884  |  172,383,768 |
| HXB1_3 |  81,668,313  |  163,336,626 |
| HXB15_3 |  65,301,187  |  130,602,374 |
| HXB17_3 |  81,139,745  |  162,279,490 |
| HXB18_2 |  68,983,746  |  137,967,492 |
| HXB20_2 |  58,301,412  |  116,602,824 |
| HXB21_2 |  60,479,331  |  120,958,662 |
| HXB22_2 |  67,586,203  |  135,172,406 |
| HXB23_2 |  60,862,630  |  121,725,260 |
| HXB24_2 |  75,313,476  |  150,626,952 |
| HXB25_3 |  58,042,045  |  116,084,090 |
| HXB27_3 |  46,524,035  |  93,048,070 |
| HXB3_3 |  72,030,783  |  144,061,566 |
| HXB4_3 |  54,380,840  |  108,761,680 |
| HXB5_3 |  74,546,590  |  149,093,180 |
| SHR_1 |  60,897,455  |  121,794,910 |

Total Number of Paired End Reads: 1,072,249,675    
Total Number of Read Fragments: 2,144,499,350     
Average Number of Paired End Reads Per Sample: 67,015,605    


2. Characterize Trimmed Reads - DONE
---------------

Trimmed Reads/Read Fragments
---------------------------

| sample  | lane | Number of Paired-End Reads | Number of Read Fragments | Average Read Fragment Length After Trimming (first read fragment) | Average Read Fragment Length After Trimming (second read fragment) | Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:-------:|:----:|:--------------------------:|:------------------------:|:-----------------------------------------------------------------:|:------------------------------------------------------------------:|:---------------------------------------:|:------------------------------------------------------:|



Total Number of Paired End Reads After Trimming:    
Total Number of Read Fragments After Trimming:    
Average Number of Paired End Reads Per Sample After Trimming:       

3. Align to ribosomal RNA - DONE
---------------------------
```
/storage/udenver/mahaffey/Rat.RI.Liver.totalRNA.batch5/alignBatch.pbs
/storage/udenver/mahaffey/Rat.RI.Liver.totalRNA.batch5/alignBatch2.pbs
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