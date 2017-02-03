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
| BNLx_3 |  61,020,424  |  122,040,848 |
| BXH10_3 |  64,471,446  |  128,942,892 |
| BXH11_3 |  58,904,191  |  117,808,382 |
| BXH12_3 |  70,251,161  |  140,502,322 |
| BXH13_2 |  69,895,990  |  139,791,980 |
| BXH2_2 |  60,914,386  |  121,828,772 |
| BXH3_3 |  63,481,140  |  126,962,280 |
| BXH5_2 |  72,283,729  |  144,567,458 |
| BXH6_3 |  54,117,999  |  108,235,998 |
| BXH8_3 |  80,227,742  |  160,455,484 |
| BXH9_3 |  78,397,368  |  156,794,736 |
| HXB29_2 |  85,456,564  |  170,913,128 |
| HXB29_3 |  49,773,713  |  99,547,426 |
| HXB31_2 |  60,967,656  |  121,935,312 |
| HXB31_3 |  72,934,317  |  145,868,634 |
| SHR_1 |  43,940,763  |  87,881,526 |


Total Number of Paired End Reads: 1,047,038,589    
Total Number of Read Fragments: 2,094,077,178     
Average Number of Paired End Reads Per Sample: 65,439,912    

2. Characterize Trimmed Reads - DONE
---------------

Trimmed Reads/Read Fragments
---------------------------

| sample  | Number of Paired-End Reads | Number of Read Fragments | Average Read Fragment Length After Trimming (first read fragment) | Average Read Fragment Length After Trimming (second read fragment) | Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:-------:|:--------------------------:|:------------------------:|:-----------------------------------------------------------------:|:------------------------------------------------------------------:|:---------------------------------------:|:------------------------------------------------------:|
| BNLx_3 |  61,020,424  |  122,040,848  | 97.5 | 97.9 |  121,626,980  | 99.7 |
| BXH10_3 |  64,471,446  |  128,942,892  | 96.4 | 96.5 |  128,568,134  | 99.7 |
| BXH11_3 |  58,904,191  |  117,808,382  | 98.4 | 98.4 |  117,546,134  | 99.8 |
| BXH12_3 |  70,251,161  |  140,502,322  | 99.2 | 99.2 |  140,228,588  | 99.8 |
| BXH13_2 |  69,895,990  |  139,791,980  | 96.5 | 96.8 |  139,409,540  | 99.7 |
| BXH2_2 |  60,914,386  |  121,828,772  | 98.2 | 98.1 |  121,616,948  | 99.8 |
| BXH3_3 |  63,481,140  |  126,962,280  | 98.4 | 98.4 |  126,720,418  | 99.8 |
| BXH5_2 |  72,283,729  |  144,567,458  | 99.3 | 99.2 |  144,223,126  | 99.8 |
| BXH6_3 |  54,117,999  |  108,235,998  | 98.4 | 98.5 |  107,975,502  | 99.8 |
| BXH8_3 |  80,227,742  |  160,455,484  | 99.6 | 99.6 |  160,089,384  | 99.8 |
| BXH9_3 |  78,397,368  |  156,794,736  | 98.4 | 98.7 |  155,938,784  | 99.5 |
| HXB29_2 |  85,456,564  |  170,913,128  | 91.3 | 91.6 |  170,504,960  | 99.8 |
| HXB29_3 |  49,773,713  |  99,547,426  | 96.5 | 96.5 |  99,254,348  | 99.7 |
| HXB31_2 |  60,967,656  |  121,935,312  | 99.4 | 99.1 |  121,660,062  | 99.8 |
| HXB31_3 |  72,934,317  |  145,868,634  | 95.9 | 96.1 |  145,454,590  | 99.7 |
| SHR_1 |  43,940,763  |  87,881,526  | 97.6 | 97.9 |  87,133,540  | 99.1 |


Total Number of Paired End Reads After Trimming: 1,043,975,519     
Total Number of Read Fragments After Trimming: 2,087,951,038     
Average Number of Paired End Reads Per Sample After Trimming: 65,248,470        

3. Align to ribosomal RNA - DONE
---------------------------
```
/storage/udenver/mahaffey/Rat.RI.Liver.totalRNA.batch6/alignBatch.pbs
```

Proportion of Reads Aligned to rRNA
-----------------------------------

| Sample  | Number of Paired-End Reads After Trimming | Number of Paired-End Reads with at Least One Fragment Aligned to rRNA | Percent of Paired-End Reads Aligned to rRNA | Number of Paired-End Reads NOT Aligned to rRNA |
|:-------:|:-----------------------------------------:|:---------------------------------------------------------------------:|:-------------------------------------------:|:----------------------------------------------:|
| BNLx_3 |  61,020,424  |  685,216  | 1.1 |  60,335,208 |
| BXH10_3 |  64,471,446  |  758,712  | 1.2 |  63,712,734 |
| BXH11_3 |  58,904,191  |  2,360,183  | 4.0 |  56,544,008 |
| BXH12_3 |  70,251,161  |  836,596  | 1.2 |  69,414,565 |
| BXH13_2 |  69,895,990  |  1,057,206  | 1.5 |  68,838,784 |
| BXH2_2 |  60,914,386  |  648,719  | 1.1 |  60,265,667 |
| BXH3_3 |  63,481,140  |  596,977  | 0.9 |  62,884,163 |
| BXH5_2 |  72,283,729  |  805,120  | 1.1 |  71,478,609 |
| BXH6_3 |  54,117,999  |  813,070  | 1.5 |  53,304,929 |
| BXH8_3 |  80,227,742  |  1,319,886  | 1.6 |  78,907,856 |
| BXH9_3 |  78,397,368  |  1,308,161  | 1.7 |  77,089,207 |
| HXB29_2 |  85,456,564  |  1,464,676  | 1.7 |  83,991,888 |
| HXB29_3 |  49,773,713  |  970,269  | 1.9 |  48,803,444 |
| HXB31_2 |  60,967,656  |  1,152,886  | 1.9 |  59,814,770 |
| HXB31_3 |  72,934,317  |  2,071,609  | 2.8 |  70,862,708 |
| SHR_1 |  43,940,763  |  963,043  | 2.2 |  42,977,720 |


Total Number of Paired End Reads After Trimming: 1,029,226,260           
Average Number of Paired End Reads Per Sample After Trimming: 64,326,641   

4. RSEM - Quantitation (Strain Specific Ensembl Transcriptome) - DONE
---------------------------

5. RSEM - Quantitation (Strain Specific Reconstructed Transcriptome) - DONE
---------------------------
