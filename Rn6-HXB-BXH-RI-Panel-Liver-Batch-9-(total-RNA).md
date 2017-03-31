Rn6 RI Panel - Batch 9 (Liver) Total RNA RNA-Seq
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
/storage/udenver/saba/Rat.RI.Liver.totalRNA.batch9/trim.pbs
```

Raw Reads/Read Fragments
---------------------------

| sample  | Number of Paired-End Reads | Number of Read Fragments |
|:-------:|:--------------------------:|:------------------------:|
| ACI-SegHsd-3 |  72,928,071  |  145,856,142 |
| Dark-Agouti-3 |  70,964,119  |  141,928,238 |
| F344-NCl-3 |  73,280,658  |  146,561,316 |
| F344-NHsd-1 |  66,327,406  |  132,654,812 |
| F344-NHsd-2 |  83,092,229  |  166,184,458 |
| F344-NHsd-3 |  92,024,192  |  184,048,384 |
| LEW-Crl-3 |  62,348,468  |  124,696,936 |
| LEW-SsNHsd-1 |  61,485,276  |  122,970,552 |
| LEW-SsNHsd-2 |  56,035,481  |  112,070,962 |
| LEW-SsNHsd-3 |  99,910,140  |  199,820,280 |
| SHRSP-Crl-3 |  55,949,662  |  111,899,324 |
| SR-JrHsd-3 |  87,957,107  |  175,914,214 |
| SS-JrHsd-2 |  72,133,614  |  144,267,228 |
| SS-JrHsd-3 |  87,651,131  |  175,302,262 |
| WKY-NCrl-3 |  63,447,295  |  126,894,590 |



Total Number of Paired End Reads: 1,105,534,849    
Total Number of Read Fragments: 2,211,069,698          
Average Number of Paired End Reads Per Sample: 73,702,323                  

2. Characterize Trimmed Reads - DONE
---------------

Trimmed Reads/Read Fragments
---------------------------

| sample | Number of Paired-End Reads | Number of Read Fragments | Average Read Fragment Length After Trimming (first read fragment) | Average Read Fragment Length After Trimming (second read fragment) | Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:-------:|:--------------------------:|:------------------------:|:-----------------------------------------------------------------:|:------------------------------------------------------------------:|:---------------------------------------:|:------------------------------------------------------:|
| ACI-SegHsd-3 |  72,928,071  |  145,856,142  | 98.1 | 98.2 |  145,501,124  | 99.8 |
| Dark-Agouti-3 |  70,964,119  |  141,928,238  | 98.7 | 98.6 |  141,627,258  | 99.8 |
| F344-NCl-3 |  73,280,658  |  146,561,316  | 98.6 | 98.6 |  146,252,012  | 99.8 |
| F344-NHsd-1 |  66,327,406  |  132,654,812  | 98.2 | 98.2 |  132,261,272  | 99.7 |
| F344-NHsd-2 |  83,092,229  |  166,184,458  | 97.8 | 97.9 |  165,630,580  | 99.7 |
| F344-NHsd-3 |  92,024,192  |  184,048,384  | 95.8 | 95.8 |  183,453,022  | 99.7 |
| LEW-Crl-3 |  62,348,468  |  124,696,936  | 98.5 | 98.5 |  124,395,960  | 99.8 |
| LEW-SsNHsd-1 |  61,485,276  |  122,970,552  | 98.1 | 98.1 |  122,665,306  | 99.8 |
| LEW-SsNHsd-2 |  56,035,481  |  112,070,962  | 97.1 | 97.4 |  111,778,246  | 99.7 |
| LEW-SsNHsd-3 |  99,910,140  |  199,820,280  | 96.3 | 96.3 |  199,299,602  | 99.7 |
| SHRSP-Crl-3 |  55,949,662  |  111,899,324  | 97.1 | 97.5 |  111,613,010  | 99.7 |
| SR-JrHsd-3 |  87,957,107  |  175,914,214  | 96.7 | 96.8 |  175,551,424  | 99.8 |
| SS-JrHsd-2 |  72,133,614  |  144,267,228  | 98.5 | 98.5 |  143,911,176  | 99.8 |
| SS-JrHsd-3 |  87,651,131  |  175,302,262  | 97.3 | 97.3 |  174,831,812  | 99.7 |
| WKY-NCrl-3 |  63,447,295  |  126,894,590  | 95.8 | 96.6 |  126,362,430  | 99.6 |



Total Number of Paired End Reads After Trimming:      
Total Number of Read Fragments After Trimming:          
Average Number of Paired End Reads Per Sample After Trimming:            

3. Align to ribosomal RNA - Bowtie2 - DONE
---------------------------
```
/storage/udenver/saba/Rat.RI.Liver.totalRNA.batch9/alignBatch.2.pbs
/storage/udenver/saba/Rat.RI.Liver.totalRNA.batch9/alignBatch.3.pbs
/storage/udenver/saba/Rat.RI.Liver.totalRNA.batch9/alignBatch.pbs
```

Proportion of Reads Aligned to rRNA - Bowtie2 results
-----------------------------------

| Sample | Number of Paired-End Reads After Trimming | Number of Paired-End Reads with at Least One Fragment Aligned to rRNA | Percent of Paired-End Reads Aligned to rRNA | Number of Paired-End Reads NOT Aligned to rRNA |
|:-------:|:-----------------------------------------:|:---------------------------------------------------------------------:|:-------------------------------------------:|:----------------------------------------------:|
| ACI-SegHsd-3 |  72,750,562  |  67,025,592  | 92.1 |  5,724,970 |
| Dark-Agouti-3 |  70,813,629  |  66,275,848  | 93.6 |  4,537,781 |
| F344-NCl-3 |  73,126,006  |  69,568,348  | 95.1 |  3,557,658 |
| F344-NHsd-1 |  66,130,636  |  37,940,460  | 57.4 |  28,190,176 |
| F344-NHsd-2 |  82,815,290  |  71,648,218  | 86.5 |  11,167,072 |
| F344-NHsd-3 |  91,726,511  |  57,410,346  | 62.6 |  34,316,165 |
| LEW-Crl-3 |  62,197,980  |  57,071,637  | 91.8 |  5,126,343 |
| LEW-SsNHsd-1 |  61,332,653  |  50,078,449  | 81.7 |  11,254,204 |
| LEW-SsNHsd-2 |  55,889,123  |  52,044,069  | 93.1 |  3,845,054 |
| LEW-SsNHsd-3 |  99,649,801  |  67,604,212  | 67.8 |  32,045,589 |
| SHRSP-Crl-3 |  55,806,505  |  52,075,885  | 93.3 |  3,730,620 |
| SR-JrHsd-3 |  87,775,712  |  78,982,891  | 90.0 |  8,792,821 |
| SS-JrHsd-2 |  71,955,588  |  66,414,177  | 92.3 |  5,541,411 |
| SS-JrHsd-3 |  87,415,906  |  56,097,223  | 64.2 |  31,318,683 |
| WKY-NCrl-3 |  63,181,215  |  46,872,853  | 74.2 |  16,308,362 |

Total Number of Paired End Reads After Trimming:             
Average Number of Paired End Reads Per Sample After Trimming:    

4. RSEM - Quantitation (Strain Specific Ensembl Transcriptome) - 
---------------------------

5. RSEM - Quantitation (Strain Specific Reconstructed Transcriptome) - 
---------------------------
