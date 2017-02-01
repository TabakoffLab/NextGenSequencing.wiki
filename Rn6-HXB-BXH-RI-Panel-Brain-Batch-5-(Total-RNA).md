Rn6 RI Panel - Batch 5 (Brain) Total RNA RNA-Seq
========================================================

1. Determine number of reads sent for each sample - DONE
-------------------------------------------------

Raw Reads/Read Fragments
---------------------------

| sample  | Number of Paired-End Reads |
|:-------:|:--------------------------:|
| HXB10-2 | 50772575 |
| HXB10-3 | 67153599 |
| HXB13-3 | 72505697 |
| HXB1-3 | 66858121 |
| HXB15-2 | 60785954 |
| HXB15-3 | 72958382 |
| HXB3-2 | 58913836 |
| HXB3-3 | 64227764 |
| HXB4-2 | 65768654 |
| HXB4-3 | 60760666 |
| HXB5-2 | 36424791 |
| HXB5-3 | 66601681 |
| HXB7-3 | 66141678 |
| SHR-1 | 57756580 |  


Total Number of Paired End Reads:    867,629,978  
Total Number of Read Fragments: 1,735,259,956    
Average Number of Paired End Reads Per Sample: 61,973,570   


2. Trim reads for adaptors and for quality - DONE
---------------

```
/home/mahaffey/trim_hisat.pbs
```


3. Characterize Trimmed Reads - DONE
---------------

Trimmed Reads/Read Fragments
---------------------------

| sample  | Number of Paired-End Reads | Number of Read Fragments | Average Read Fragment Length After Trimming (first read fragment) | Average Read Fragment Length After Trimming (second read fragment) | Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:-------:|:--------------------------:|:------------------------:|:-----------------------------------------------------------------:|:------------------------------------------------------------------:|:---------------------------------------:|:------------------------------------------------------:|
| HXB10-2 |  50,772,575  |  101,545,150  | 99.8 | 99.6 |  100,987,296  | 99.5 |
| HXB10-3 |  67,153,599  |  134,307,198  | 99.6 | 99.3 |  133,627,842  | 99.5 |
| HXB13-3 |  72,505,697  |  145,011,394  | 98.9 | 98.7 |  144,306,372  | 99.5 |
| HXB1-3 |  66,858,121  |  133,716,242  | 99.7 | 99.6 |  133,352,506  | 99.7 |
| HXB15-2 |  60,785,954  |  121,571,908  | 99.7 | 99.6 |  120,940,190  | 99.5 |
| HXB15-3 |  72,958,382  |  145,916,764  | 99.2 | 99.1 |  144,581,116  | 99.1 |
| HXB3-2 |  58,913,836  |  117,827,672  | 99.8 | 99.7 |  117,043,080  | 99.3 |
| HXB3-3 |  64,227,764  |  128,455,528  | 100.0 | 99.9 |  128,046,680  | 99.7 |
| HXB4-2 |  65,768,654  |  131,537,308  | 99.1 | 99.1 |  130,978,784  | 99.6 |
| HXB4-3 |  60,760,666  |  121,521,332  | 99.4 | 99.2 |  121,167,782  | 99.7 |
| HXB5-2 |  36,424,791  |  72,849,582  | 99.6 | 99.6 |  72,505,272  | 99.5 |
| HXB5-3 |  66,601,681  |  133,203,362  | 99.1 | 99.0 |  132,502,604  | 99.5 |
| HXB7-3 |  66,141,678  |  132,283,356  | 99.7 | 99.6 |  131,897,734  | 99.7 |
| SHR-1 |  57,756,580  |  115,513,160  | 98.8 | 98.6 |  114,856,140  | 99.4 |

 
Total Number of Paired End Reads After Trimming:  863,396,699   
Total Number of Read Fragments After Trimming:  1,726,793,398      
Average Number of Paired End Reads Per Sample After Trimming:  61,671,193    

4. Align to ribosomal RNA - DONE
---------------------------
```
alignBatch.pbs
```

Proportion of Reads Aligned to rRNA
-----------------------------------

| Sample  | Number of Paired-End Reads After Trimming | Number of Paired-End Reads with at Least One Fragment Aligned to rRNA | Percent of Paired-End Reads Aligned to rRNA | Number of Paired-End Reads NOT Aligned to rRNA |
|:-------:|:-----------------------------------------:|:---------------------------------------------------------------------:|:-------------------------------------------:|:----------------------------------------------:|
| HXB10-2 |  50,772,575  |  637,435  | 1.3 |  50,135,140 |
| HXB10-3 |  67,153,599  |  737,733  | 1.1 |  66,415,866 |
| HXB13-3 |  72,505,697  |  912,660  | 1.3 |  71,593,037 |
| HXB1-3 |  66,858,121  |  671,026  | 1.0 |  66,187,095 |
| HXB15-2 |  60,785,954  |  712,316  | 1.2 |  60,073,638 |
| HXB15-3 |  72,958,382  |  1,018,769  | 1.4 |  71,939,613 |
| HXB3-2 |  58,913,836  |  767,236  | 1.3 |  58,146,600 |
| HXB3-3 |  64,227,764  |  518,844  | 0.8 |  63,708,920 |
| HXB4-2 |  65,768,654  |  639,699  | 1.0 |  65,128,955 |
| HXB4-3 |  60,760,666  |  561,445  | 0.9 |  60,199,221 |
| HXB5-2 |  36,424,791  |  411,599  | 1.1 |  36,013,192 |
| HXB5-3 |  66,601,681  |  776,623  | 1.2 |  65,825,058 |
| HXB7-3 |  66,141,678  |  580,528  | 0.9 |  65,561,150 |
| SHR-1 |  57,756,580  |  752,702  | 1.3 |  57,003,878 |

 
Total Number of Paired End Reads: 857,931,363       
Average Number of Paired End Reads Per Sample: 61,280,812   


5. RSEM - Quantitation (Strain Specific Ensembl Transcriptome)  - DONE
---------------------------
6. RSEM - Quantitation (Strain Specific Reconstructed Transcriptome) - DONE
---------------------------

