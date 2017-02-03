Rn6 RI Panel - Batch 7 (Liver) Total RNA RNA-Seq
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
/storage/udenver/mahaffey/Rat.RI.Liver.totalRNA.batch7/trim_hisat.pbs
```

Raw Reads/Read Fragments
---------------------------

| sample  | Number of Paired-End Reads | Number of Read Fragments |
|:-------:|:--------------------------:|:------------------------:|
| BXH13_3 |  101,115,675  |  202,231,350 |
| BXH2_3 |  69,745,715  |  139,491,430 |
| BXH5_3 |  55,711,205  |  111,422,410 |
| Cop_1 |  66,911,957  |  133,823,914 |
| F344_1 |  60,077,628  |  120,155,256 |
| HXB18_3 |  56,017,477  |  112,034,954 |
| HXB20_3 |  62,856,018  |  125,712,036 |
| HXB21_3 |  45,382,460  |  90,764,920 |
| HXB22_3 |  59,787,670  |  119,575,340 |
| HXB23_3 |  65,375,123  |  130,750,246 |
| HXB24_3 |  64,425,557  |  128,851,114 |
| SHR_1 |  69,943,460  |  139,886,920 |

Total Number of Paired End Reads: 777,349,945     
Total Number of Read Fragments: 1,554,699,890      
Average Number of Paired End Reads Per Sample: 64,779,162      

2. Characterize Trimmed Reads - DONE
---------------

Trimmed Reads/Read Fragments
---------------------------

| sample  | Number of Paired-End Reads | Number of Read Fragments | Average Read Fragment Length After Trimming (first read fragment) | Average Read Fragment Length After Trimming (second read fragment) | Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:-------:|:--------------------------:|:------------------------:|:-----------------------------------------------------------------:|:------------------------------------------------------------------:|:---------------------------------------:|:------------------------------------------------------:|
| BXH13_3 |  101,115,675  |  202,231,350  | 98.8 | 98.7 |  201,732,128  | 99.8 |
| BXH2_3 |  69,745,715  |  139,491,430  | 98.5 | 98.5 |  139,275,270  | 99.8 |
| BXH5_3 |  55,711,205  |  111,422,410  | 97.2 | 97.4 |  110,712,436  | 99.4 |
| Cop_1 |  66,911,957  |  133,823,914  | 94.9 | 94.5 |  133,498,622  | 99.8 |
| F344_1 |  60,077,628  |  120,155,256  | 95.6 | 95.5 |  119,779,068  | 99.7 |
| HXB18_3 |  56,017,477  |  112,034,954  | 98.3 | 98.3 |  111,898,820  | 99.9 |
| HXB20_3 |  62,856,018  |  125,712,036  | 98.3 | 98.4 |  125,382,614  | 99.7 |
| HXB21_3 |  45,382,460  |  90,764,920  | 98.9 | 98.9 |  90,654,078  | 99.9 |
| HXB22_3 |  59,787,670  |  119,575,340  | 98.7 | 98.9 |  119,411,820  | 99.9 |
| HXB23_3 |  65,375,123  |  130,750,246  | 99.6 | 99.5 |  130,389,822  | 99.7 |
| HXB24_3 |  64,425,557  |  128,851,114  | 96.6 | 96.4 |  128,580,724  | 99.8 |
| SHR_1 |  69,943,460  |  139,886,920  | 96.1 | 96.1 |  138,295,848  | 98.9 |

Total Number of Paired End Reads After Trimming: 774,805,625       
Total Number of Read Fragments After Trimming: 1,549,611,250       
Average Number of Paired End Reads Per Sample After Trimming: 64,567,135          

3. Align to ribosomal RNA - DONE
---------------------------
```
/storage/udenver/mahaffey/Rat.RI.Liver.totalRNA.batch7/alignBatch.pbs
```

Proportion of Reads Aligned to rRNA
-----------------------------------

| Sample  | Number of Paired-End Reads After Trimming | Number of Paired-End Reads with at Least One Fragment Aligned to rRNA | Percent of Paired-End Reads Aligned to rRNA | Number of Paired-End Reads NOT Aligned to rRNA |
|:-------:|:-------:|:-----------------------------------------:|:---------------------------------------------------------------------:|:-------------------------------------------:|:----------------------------------------------:|
| BXH13_3 |  101,115,675  |  1,883,419  | 1.9 |  99,232,256 |
| BXH2_3 |  69,745,715  |  810,430  | 1.2 |  68,935,285 |
| BXH5_3 |  55,711,205  |  1,837,662  | 3.3 |  53,873,543 |
| Cop_1 |  66,911,957  |  2,074,002  | 3.1 |  64,837,955 |
| F344_1 |  60,077,628  |  1,686,803  | 2.8 |  58,390,825 |
| HXB18_3 |  56,017,477  |  1,615,375  | 2.9 |  54,402,102 |
| HXB20_3 |  62,856,018  |  807,614  | 1.3 |  62,048,404 |
| HXB21_3 |  45,382,460  |  503,425  | 1.1 |  44,879,035 |
| HXB22_3 |  59,787,670  |  1,042,307  | 1.7 |  58,745,363 |
| HXB23_3 |  65,375,123  |  510,801  | 0.8 |  64,864,322 |
| HXB24_3 |  64,425,557  |  715,059  | 1.1 |  63,710,498 |
| SHR_1 |  69,943,460  |  2,228,014  | 3.2 |  67,715,446 |

Total Number of Paired End Reads After Trimming: 761,635,034          
Average Number of Paired End Reads Per Sample After Trimming: 63,469,586 

4. RSEM - Quantitation (Strain Specific Ensembl Transcriptome) - DONE
---------------------------

5. RSEM - Quantitation (Strain Specific Reconstructed Transcriptome) - DONE
---------------------------
