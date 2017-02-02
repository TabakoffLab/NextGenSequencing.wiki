Rn6 RI Panel - Batch 4 (Liver) Total RNA RNA-Seq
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
/storage/udenver/mahaffey/Rat.RI.Liver.totalRNA.batch4/trim_hisat.pbs
```

Raw Reads/Read Fragments
---------------------------

| sample  | Number of Paired-End Reads | Number of Read Fragments |
|:-------:|:--------------------------:|:------------------------:|
| HXB10_2 |  72,346,785  |  144,693,570 |
| HXB13_3 |  72,068,227  |  144,136,454 |
| HXB15_2 |  71,011,627  |  142,023,254 |
| HXB3_2 |  79,738,052  |  159,476,104 |
| HXB4_2 |  65,744,371  |  131,488,742 |
| HXB5_2 |  66,146,668  |  132,293,336 |
| HXB7_3 |  67,694,054  |  135,388,108 |
| SHR_1 |  57,848,819  |  115,697,638 |

Total Number of Paired End Reads:  552,598,603   
Total Number of Read Fragments: 1,105,197,206    
Average Number of Paired End Reads Per Sample:  69,074,825   


2. Characterize Trimmed Reads - DONE
---------------

Trimmed Reads/Read Fragments
---------------------------

| sample  |  Number of Paired-End Reads | Number of Read Fragments | Average Read Fragment Length After Trimming (first read fragment) | Average Read Fragment Length After Trimming (second read fragment) | Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:-------:|:--------------------------:|:------------------------:|:-----------------------------------------------------------------:|:------------------------------------------------------------------:|:---------------------------------------:|:------------------------------------------------------:|
| HXB10_2 |  72,346,785  |  144,693,570  | 99.2 | 99.1 |  144,599,740  | 99.9 |
| HXB13_3 |  72,068,227  |  144,136,454  | 99.0 | 99.0 |  144,021,552  | 99.9 |
| HXB15_2 |  71,011,627  |  142,023,254  | 98.7 | 98.7 |  141,947,980  | 99.9 |
| HXB3_2 |  79,738,052  |  159,476,104  | 98.9 | 98.8 |  159,402,488  | 100.0 |
| HXB4_2 |  65,744,371  |  131,488,742  | 99.0 | 98.9 |  131,423,454  | 100.0 |
| HXB5_1 |  66,146,668  |  132,293,336  | 98.6 | 98.5 |  132,204,542  | 99.9 |
| HXB7_3 |  67,694,054  |  135,388,108  | 98.8 | 98.9 |  135,206,614  | 99.9 |
| SHR_1 |  57,848,819  |  115,697,638  | 99.1 | 98.9 |  115,600,072  | 99.9 |


Total Number of Paired End Reads After Trimming: 552,203,221     
Total Number of Read Fragments After Trimming: 1,104,406,442     
Average Number of Paired End Reads Per Sample After Trimming: 69,025,403        

3. Align to ribosomal RNA - DONE
---------------------------
```
/storage/udenver/mahaffey/Rat.RI.Liver.totalRNA.batch4/alignBatch.pbs
```

Proportion of Reads Aligned to rRNA
-----------------------------------

| Sample  |  Number of Paired-End Reads After Trimming | Number of Paired-End Reads with at Least One Fragment Aligned to rRNA | Percent of Paired-End Reads Aligned to rRNA | Number of Paired-End Reads NOT Aligned to rRNA |
|:-------:|:-----------------------------------------:|:---------------------------------------------------------------------:|:-------------------------------------------:|:----------------------------------------------:|
| HXB10_2 |  72,299,870  |  655,202  | 0.9 |  71,644,668 |
| HXB13_3 |  72,010,776  |  638,942  | 0.9 |  71,371,834 |
| HXB15_2 |  70,973,990  |  575,522  | 0.8 |  70,398,468 |
| HXB3_2 |  79,701,244  |  667,661  | 0.8 |  79,033,583 |
| HXB4_2 |  65,711,727  |  693,820  | 1.1 |  65,017,907 |
| HXB5_1 |  66,102,271  |  1,221,616  | 1.8 |  64,880,655 |
| HXB7_3 |  67,603,307  |  665,469  | 1.0 |  66,937,838 |
| SHR_1 |  57,800,036  |  6,230,658  | 10.8 |  51,569,378 |

Total Number of Paired End Reads After Trimming: 540,854,331         
Average Number of Paired End Reads Per Sample After Trimming: 67,606,791  

4. RSEM - Quantitation (Strain Specific Ensembl Transcriptome) - DONE
---------------------------
```

```
5. RSEM - Quantitation (Strain Specific Reconstructed Transcriptome) - DONE
---------------------------
```

```