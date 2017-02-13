Rn6 RI Panel - Batch 7 (Brain) Total RNA RNA-Seq
========================================================

1. Determine number of reads sent for each sample - DONE
-------------------------------------------------

Raw Reads/Read Fragments
---------------------------

| sample  | Number of Paired-End Reads | Number of Read Fragments |
|:-------:|:--------------------------:|:------------------------:|
| BXH10-3 |  79,358,148  |  158,716,296 |
| BXH11-3 |  82,184,004  |  164,368,008 |
| BXH2-2 |  66,771,495  |  133,542,990 |
| BXH2-3 |  70,965,728  |  141,931,456 |
| BXH3-3 |  85,852,829  |  171,705,658 |
| BXH5-2 |  81,549,580  |  163,099,160 |
| BXH5-3 |  79,394,963  |  158,789,926 |
| BXH6-3 |  63,162,421  |  126,324,842 |
| BXH8-3 |  75,627,722  |  151,255,444 |
| BXH8-4 |  72,682,337  |  145,364,674 |
| BXH9-3 |  82,591,369  |  165,182,738 |
| HXB29-2 |  55,154,291  |  110,308,582 |
| HXB29-3 |  65,327,736  |  130,655,472 |
| HXB31-2 |  81,807,677  |  163,615,354 |
| HXB31-3 |  71,796,123  |  143,592,246 |
| SHR-1 |  59,102,940  |  118,205,880 |

Total Number of Paired End Reads: 1,173,329,363    
Total Number of Read Fragments: 2,346,658,726     
Average Number of Paired End Reads Per Sample: 73,333,085    

2. Trim reads for adaptors and for quality - DONE
---------------

```
trim_hisat.pbs
```


3. Characterize Trimmed Reads - DONE
---------------

Trimmed Reads/Read Fragments
---------------------------

| sample  | Number of Paired-End Reads | Number of Read Fragments | Average Read Fragment Length After Trimming (first read fragment) | Average Read Fragment Length After Trimming (second read fragment) | Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:-------:|:--------------------------:|:------------------------:|:-----------------------------------------------------------------:|:------------------------------------------------------------------:|:---------------------------------------:|:------------------------------------------------------:|
| BXH10_3 |  79,358,148  |  158,716,296  | 98.7 | 98.8 |  158,431,344  | 99.8 |
| BXH11_3 |  82,184,004  |  164,368,008  | 99.6 | 99.5 |  164,094,228  | 99.8 |
| BXH2_2 |  66,771,495  |  133,542,990  | 99.7 | 99.8 |  133,419,282  | 99.9 |
| BXH2_3 |  70,965,728  |  141,931,456  | 97.3 | 97.9 |  141,252,354  | 99.5 |
| BXH3_3 |  85,852,829  |  171,705,658  | 100.0 | 100.1 |  171,639,600  | 100.0 |
| BXH5_2 |  81,549,580  |  163,099,160  | 99.4 | 99.5 |  162,936,704  | 99.9 |
| BXH5_3 |  79,394,963  |  158,789,926  | 98.8 | 98.8 |  158,534,950  | 99.8 |
| BXH6_3 |  63,162,421  |  126,324,842  | 99.9 | 99.9 |  126,238,752  | 99.9 |
| BXH8_3 |  75,627,722  |  151,255,444  | 98.2 | 98.2 |  151,007,482  | 99.8 |
| BXH8_4 |  72,682,337  |  145,364,674  | 99.8 | 99.8 |  145,278,606  | 99.9 |
| BXH9_3 |  82,591,369  |  165,182,738  | 99.6 | 99.6 |  165,089,662  | 99.9 |
| HXB29_2 |  55,154,291  |  110,308,582  | 98.7 | 98.8 |  110,072,668  | 99.8 |
| HXB29_3 |  65,327,736  |  130,655,472  | 98.7 | 98.8 |  130,352,362  | 99.8 |
| HXB31_2 |  81,807,677  |  163,615,354  | 99.4 | 99.4 |  163,416,706  | 99.9 |
| HXB31_3 |  71,796,123  |  143,592,246  | 99.0 | 99.0 |  143,391,262  | 99.9 |
| SHR_1 |  59,102,940  |  118,205,880  | 98.4 | 98.3 |  117,886,230  | 99.7 |

Total Number of Paired End Reads After Trimming: 1,171,521,096     
Total Number of Read Fragments After Trimming: 2,343,042,192    
Average Number of Paired End Reads Per Sample After Trimming: 73,220,069    

4. Align to ribosomal RNA* - DONE
---------------------------
```
alignBatch.pbs
```

*re-aligned calling alignrRNA_bowtie2.sh instead of alignrRNA_hisat.sh

Proportion of Reads Aligned to rRNA*
-----------------------------------
*alignment with Bowtie2 after problems with Hisat2 alignment to rRNA.

| Sample | Lane | Number of Paired-End Reads After Trimming | Number of Paired-End Reads with at Least One Fragment Aligned to rRNA | Percent of Paired-End Reads Aligned to rRNA | Number of Paired-End Reads NOT Aligned to rRNA |
|:-------:|:-------:|:-----------------------------------------:|:---------------------------------------------------------------------:|:-------------------------------------------:|:----------------------------------------------:|
| BXH10_3 | L7 |  79,215,672  |  2,144,785  | 2.7 |  77,070,887 |
| BXH11_3 | L7 |  82,047,114  |  2,721,976  | 3.3 |  79,325,138 |
| BXH2_2 | L5 |  66,709,641  |  1,974,901  | 3.0 |  64,734,740 |
| BXH2_3 | L8 |  70,626,177  |  59,842,584  | 84.7 |  10,783,593 |
| BXH3_3 | L5 |  85,819,800  |  7,510,441  | 8.8 |  78,309,359 |
| BXH5_2 | L6 |  81,468,352  |  2,274,788  | 2.8 |  79,193,564 |
| BXH5_3 | L8 |  79,267,475  |  68,662,202  | 86.6 |  10,605,273 |
| BXH6_3 | L6 |  63,119,376  |  1,655,438  | 2.6 |  61,463,938 |
| BXH8_3 | L8 |  75,503,741  |  63,958,713  | 84.7 |  11,545,028 |
| BXH8_4 | L6 |  72,639,303  |  1,622,069  | 2.2 |  71,017,234 |
| BXH9_3 | L6 |  82,544,831  |  2,592,114  | 3.1 |  79,952,717 |
| HXB29_2 | L5 |  55,036,334  |  1,596,900  | 2.9 |  53,439,434 |
| HXB29_3 | L7 |  65,176,181  |  57,011,947  | 87.5 |  8,164,234 |
| HXB31_2 | L5 |  81,708,353  |  1,587,178  | 1.9 |  80,121,175 |
| HXB31_3 | L7 |  71,695,631  |  64,389,517  | 89.8 |  7,306,114 |
| SHR_1 | L8 |  58,943,115  |  45,871,876  | 77.8 |  13,071,239 |


Total Number of Paired End Reads After Trimming: 786,103,667      
Average Number of Paired End Reads Per Sample After Trimming: 49,131,479    

5. RSEM - Quantitation (Strain Specific Ensembl Transcriptome) - DONE
------------------
6. RSEM - Quantitation (Strain Specific Reconstructed Transcriptome) - DONE
------------------