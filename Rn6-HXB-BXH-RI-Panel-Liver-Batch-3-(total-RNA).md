Rn6 RI Panel - Batch 3 (Liver) Total RNA RNA-Seq
========================================================

* **Description needs additional Detail and Verification**
* tissues received from Dr. Michal Pravenec at Academy of Sciences of the Czech Republic, Prague, Czech Republic
* ribosomal RNA depleted total RNA
* 2X100 reads using the stranded protocol
* sequencing done by Beckman Coulter Genomics - received January 5, 2016
* synthetic spike-in were added to each sample ?
  *  ??? have mix 1; ??? have mix 2
  

1. Count Zipped Raw Files - DONE
---------------
```
/storage/saba/Rat.RI.Liver.totalRNA.batch3/rawReads/count.pbs
```

Raw Reads/Read Fragments
---------------------------

| sample  | Number of Paired-End Reads | Number of Read Fragments |
|:-------:|:--------------------------:|:------------------------:|
| BNLx_1 |  90,666,458  |  181,332,916 |
| BNLx_2 |  59,006,131  |  118,012,262 |
| BXH10_1 |  86,114,764  |  172,229,528 |
| BXH10_2 |  70,514,093  |  141,028,186 |
| BXH11_1 |  84,084,666  |  168,169,332 |
| BXH11_2 |  96,941,474  |  193,882,948 |
| BXH13_1 |  76,910,934  |  153,821,868 |
| BXH3_1 |  89,250,975  |  178,501,950 |
| BXH3_2 |  82,735,428  |  165,470,856 |
| BXH5_1 |  79,983,954  |  159,967,908 |
| BXH6_1 |  87,032,370  |  174,064,740 |
| BXH6_2 |  85,302,331  |  170,604,662 |
| BXH8_1 |  72,771,217  |  145,542,434 |
| BXH8_2 |  73,575,935  |  147,151,870 |
| BXH9_1 |  102,849,405  |  205,698,810 |
| BXH9_2 |  71,741,565  |  143,483,130 |
| HXB10_1 |  89,785,465  |  179,570,930 |
| HXB18_1 |  89,184,507  |  178,369,014 |
| HXB22_1 |  81,854,638  |  163,709,276 |
| HXB23_1 |  67,289,160  |  134,578,320 |
| HXB31_1 |  73,540,759  |  147,081,518 |
| HXB3_1 |  81,953,604  |  163,907,208 |
| SHR_1 |  70,590,530  |  141,181,060 |
| SHR_2 |  63,996,267  |  127,992,534 |


Total Number of Paired End Reads: 1,927,676,630  
Total Number of Read Fragments:  3,855,353,260  
Average Number of Paired End Reads Per Sample: 80,319,860  

2. Trim reads for adaptors and for quality - DONE
---------------

```
/storage/saba/Rat.RI.Liver.totalRNA.batch3/trim.pbs
```


3. Characterize Trimmed Reads - DONE
---------------

Trimmed Reads/Read Fragments
---------------------------

| sample  | lane | Number of Paired-End Reads | Number of Read Fragments | Average Read Fragment Length After Trimming (first read fragment) | Average Read Fragment Length After Trimming (second read fragment) | Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:-------:|:----:|:--------------------------:|:------------------------:|:-----------------------------------------------------------------:|:------------------------------------------------------------------:|:---------------------------------------:|:------------------------------------------------------:|
| BNLx_1 | L003 |  90,666,458  |  181,332,916  | 98.0 | 97.3 |  180,149,148  | 99.3 |
| BNLx_2 | L005 |  59,006,131  |  118,012,262  | 96.9 | 96.5 |  117,196,344  | 99.3 |
| BXH10_1 | L001 |  86,114,764  |  172,229,528  | 98.8 | 98.1 |  170,286,594  | 98.9 |
| BXH10_2 | L004 |  70,514,093  |  141,028,186  | 98.0 | 97.6 |  140,281,964  | 99.5 |
| BXH11_1 | L002 |  84,084,666  |  168,169,332  | 98.3 | 97.9 |  166,965,082  | 99.3 |
| BXH11_2 | L004 |  96,941,474  |  193,882,948  | 98.6 | 98.1 |  192,774,776  | 99.4 |
| BXH13_1 | L005 |  76,910,934  |  153,821,868  | 97.1 | 96.8 |  152,797,904  | 99.3 |
| BXH3_1 | L001 |  89,250,975  |  178,501,950  | 98.5 | 97.7 |  176,441,052  | 98.8 |
| BXH3_2 | L003 |  82,735,428  |  165,470,856  | 98.0 | 97.3 |  164,411,532  | 99.4 |
| BXH5_1 | L001 |  79,983,954  |  159,967,908  | 98.9 | 98.3 |  158,580,744  | 99.1 |
| BXH6_1 | L002 |  87,032,370  |  174,064,740  | 98.9 | 98.5 |  172,981,278  | 99.4 |
| BXH6_2 | L004 |  85,302,331  |  170,604,662  | 97.0 | 96.8 |  169,441,712  | 99.3 |
| BXH8_1 | L002 |  72,771,217  |  145,542,434  | 99.0 | 98.4 |  144,109,614  | 99.0 |
| BXH8_2 | L008 |  73,575,935  |  147,151,870  | 98.5 | 98.2 |  144,888,236  | 98.5 |
| BXH9_1 | L003 |  102,849,405  |  205,698,810  | 97.4 | 96.7 |  204,442,988  | 99.4 |
| BXH9_2 | L005 |  71,741,565  |  143,483,130  | 98.7 | 98.4 |  142,735,808  | 99.5 |
| HXB10_1 | L006 |  89,785,465  |  179,570,930  | 98.1 | 97.5 |  178,055,780  | 99.2 |
| HXB18_1 | L007 |  89,184,507  |  178,369,014  | 99.2 | 98.7 |  177,654,810  | 99.6 |
| HXB22_1 | L007 |  81,854,638  |  163,709,276  | 98.9 | 98.4 |  162,833,658  | 99.5 |
| HXB23_1 | L007 |  67,289,160  |  134,578,320  | 97.5 | 97.1 |  132,995,386  | 98.8 |
| HXB31_1 | L008 |  73,540,759  |  147,081,518  | 98.8 | 98.1 |  146,201,898  | 99.4 |
| HXB3_1 | L006 |  81,953,604  |  163,907,208  | 97.9 | 97.3 |  162,599,782  | 99.2 |
| SHR_1 | L008 |  70,590,530  |  141,181,060  | 96.5 | 96.0 |  140,001,216  | 99.2 |
| SHR_2 | L006 |  63,996,267  |  127,992,534  | 97.6 | 96.7 |  126,608,440  | 98.9 |


Total Number of Paired End Reads After Trimming:  1,912,717,873  
Total Number of Read Fragments After Trimming:  3,825,435,746  
Average Number of Paired End Reads Per Sample After Trimming:  79,696,578     

4. Align to ribosomal RNA - Queued on Eureka
---------------------------
```
/storage/saba/Rat.RI.Liver.totalRNA.batch3/alignBatch.sh
```

Proportion of Reads Aligned to rRNA
-----------------------------------

| Sample  | Number of Paired-End Reads After Trimming | Number of Paired-End Reads with at Least One Fragment Aligned to rRNA | Percent of Paired-End Reads Aligned to rRNA | Number of Paired-End Reads NOT Aligned to rRNA |
|:-------:|:-----------------------------------------:|:---------------------------------------------------------------------:|:-------------------------------------------:|:----------------------------------------------:|


5. RSEM - Quantitation (Strain Specific Ensembl Transcriptome) - Not Run
---------------------------
```

```