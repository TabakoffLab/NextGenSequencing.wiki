Rn6 RI Panel - Batch 8 (Liver) Total RNA RNA-Seq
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
/storage/udenver/saba/Rat.RI.Liver.totalRNA.batch8/trim.pbs
```

Raw Reads/Read Fragments
---------------------------

| sample  | Number of Paired-End Reads | Number of Read Fragments |
|:-------:|:--------------------------:|:------------------------:|
| ACI-SegHsd-1 |  76,576,533  |  153,153,066 |
| ACI-SegHsd-2 |  76,772,074  |  153,544,148 |
| Cop-CrCrl-2 |  61,853,337  |  123,706,674 |
| Cop-CrCrl-3 |  75,315,774  |  150,631,548 |
| Dark-Agouti-1 |  62,657,007  |  125,314,014 |
| Dark-Agouti-2 |  67,609,831  |  135,219,662 |
| F344-NCI-2 |  67,197,566  |  134,395,132 |
| LEW-Crl-1 |  70,516,133  |  141,032,266 |
| LEW-Crl-2 |  66,611,067  |  133,222,134 |
| SHRSP-Crl-1 |  72,701,028  |  145,402,056 |
| SHRSP-Crl-2 |  53,952,307  |  107,904,614 |
| SR-JrHsd-1 |  65,648,351  |  131,296,702 |
| SR-JrHsd-2 |  70,883,078  |  141,766,156 |
| SS-JrHsd-1 |  60,795,388  |  121,590,776 |
| WKY-NCrl-1 |  70,086,010  |  140,172,020 |
| WKY-NCrl-2 |  56,774,768  |  113,549,536 |

Total Number of Paired End Reads:  1,075,950,252  
Total Number of Read Fragments: 2,151,900,504        
Average Number of Paired End Reads Per Sample: 53,797,513             

2. Characterize Trimmed Reads - DONE
---------------

Trimmed Reads/Read Fragments
---------------------------

| sample  | Lane | Number of Paired-End Reads | Number of Read Fragments | Average Read Fragment Length After Trimming (first read fragment) | Average Read Fragment Length After Trimming (second read fragment) | Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:-------:|:-------:|:--------------------------:|:------------------------:|:-----------------------------------------------------------------:|:------------------------------------------------------------------:|:---------------------------------------:|:------------------------------------------------------:|


Total Number of Paired End Reads After Trimming:       
Total Number of Read Fragments After Trimming:        
Average Number of Paired End Reads Per Sample After Trimming:          

3. Align to ribosomal RNA - DONE
---------------------------
```
/storage/udenver/mahaffey/Rat.RI.Liver.totalRNA.batch8/alignBatch.p1.pbs
/storage/udenver/mahaffey/Rat.RI.Liver.totalRNA.batch8/alignBatch.p2.pbs
/storage/udenver/mahaffey/Rat.RI.Liver.totalRNA.batch8/alignBatch.p3.pbs
/storage/udenver/mahaffey/Rat.RI.Liver.totalRNA.batch8/alignBatch.pbs
```

Proportion of Reads Aligned to rRNA
-----------------------------------

| Sample | Lane | Number of Paired-End Reads After Trimming | Number of Paired-End Reads with at Least One Fragment Aligned to rRNA | Percent of Paired-End Reads Aligned to rRNA | Number of Paired-End Reads NOT Aligned to rRNA |
|:-------:|:-------:|:-------:|:-----------------------------------------:|:---------------------------------------------------------------------:|:-------------------------------------------:|:----------------------------------------------:|


Total Number of Paired End Reads After Trimming:           
Average Number of Paired End Reads Per Sample After Trimming:  

4. RSEM - Quantitation (Strain Specific Ensembl Transcriptome) - DONE
---------------------------

5. RSEM - Quantitation (Strain Specific Reconstructed Transcriptome) - DONE
---------------------------
