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

| sample  | Number of Paired-End Reads | Number of Read Fragments | Average Read Fragment Length After Trimming (first read fragment) | Average Read Fragment Length After Trimming (second read fragment) | Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:-------:|:--------------------------:|:------------------------:|:-----------------------------------------------------------------:|:------------------------------------------------------------------:|:---------------------------------------:|:------------------------------------------------------:|
| HXB10_3 |  86,191,884  |  172,383,768  | 97.5 | 97.7 |  172,128,752  | 99.9 |
| HXB1_3 |  81,668,313  |  163,336,626  | 97.3 | 97.7 |  162,907,002  | 99.7 |
| HXB15_3 |  65,301,187  |  130,602,374  | 97.3 | 97.5 |  130,310,950  | 99.8 |
| HXB17_3 |  81,139,745  |  162,279,490  | 99.5 | 99.3 |  162,069,056  | 99.9 |
| HXB18_2 |  68,983,746  |  137,967,492  | 99.4 | 99.3 |  137,653,936  | 99.8 |
| HXB20_2 |  58,301,412  |  116,602,824  | 99.7 | 99.5 |  116,404,676  | 99.8 |
| HXB21_2 |  60,479,331  |  120,958,662  | 99.3 | 99.2 |  120,760,660  | 99.8 |
| HXB22_2 |  67,586,203  |  135,172,406  | 99.4 | 99.4 |  134,582,972  | 99.6 |
| HXB23_2 |  60,862,630  |  121,725,260  | 99.2 | 99.2 |  120,653,412  | 99.1 |
| HXB24_2 |  75,313,476  |  150,626,952  | 100.3 | 100.1 |  150,431,572  | 99.9 |
| HXB25_3 |  58,042,045  |  116,084,090  | 96.9 | 97.0 |  114,621,692  | 98.7 |
| HXB27_3 |  46,524,035  |  93,048,070  | 99.0 | 99.0 |  92,893,992  | 99.8 |
| HXB3_3 |  72,030,783  |  144,061,566  | 95.9 | 96.1 |  143,724,240  | 99.8 |
| HXB4_4 |  54,380,840  |  108,761,680  | 98.9 | 98.7 |  108,514,824  | 99.8 |
| HXB5_3 |  74,546,590  |  149,093,180  | 98.0 | 97.9 |  148,948,410  | 99.9 |
| SHR_1 |  60,897,455  |  121,794,910  | 99.2 | 99.2 |  121,421,202  | 99.7 |

Total Number of Paired End Reads After Trimming: 1,069,013,674     
Total Number of Read Fragments After Trimming: 2,138,027,348     
Average Number of Paired End Reads Per Sample After Trimming: 66,813,355        

3. Align to ribosomal RNA - DONE
---------------------------
```
/storage/udenver/mahaffey/Rat.RI.Liver.totalRNA.batch5/alignBatch.pbs
/storage/udenver/mahaffey/Rat.RI.Liver.totalRNA.batch5/alignBatch2.pbs
```

Proportion of Reads Aligned to rRNA
-----------------------------------

| Sample  | Number of Paired-End Reads After Trimming | Number of Paired-End Reads with at Least One Fragment Aligned to rRNA | Percent of Paired-End Reads Aligned to rRNA | Number of Paired-End Reads NOT Aligned to rRNA |
|:-------:|:-----------------------------------------:|:---------------------------------------------------------------------:|:-------------------------------------------:|:----------------------------------------------:|


4. RSEM - Quantitation (Strain Specific Ensembl Transcriptome) - DONE
---------------------------

5. RSEM - Quantitation (Strain Specific Reconstructed Transcriptome) - DONE
---------------------------
