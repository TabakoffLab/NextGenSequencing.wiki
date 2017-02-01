Rn6 RI Panel - Batch 4 (Brain) Total RNA RNA-Seq
============================================

-   1 sample per strain (BNLx)
-   2 samples per strain (SHR)
-   tissues received from Dr. Michal Pravenec at Academy of Sciences of the Czech Republic, Prague, Czech Republic
-   ribosomal RNA depleted total RNA
-   2X100 reads using the stranded protocol
-   sequencing done by Beckman Coulter Genomics - received June 9, 2015
-   labeled 'HXB parental brain total RNA' by Beckman
-   synthetic spike-in were added to each sample
-   BNLx\_3 & SHR\_1 have mix 1 (need to double check)
-   SHR\_3 has mix 2 (need to double check)
-   4 mL of 1:100 diluted spikes were added after RNA extraction but before rRNA-depletion
-   Information regarding the spike-ins can be found here: <http://products.invitrogen.com/ivgn/product/4456739>

1. Prep/Count Sample Files - copied from Rn5
---------------------

Raw Reads/Read Fragments
------------------------

|  sample | Number of Paired-End Reads | Number of Read Fragments |
|:-------:|:--------------------------:|:------------------------:|
| BNLx_3 |         111,066,309        |        222,132,618       |
|  SHR_1 |         85,522,744         |        171,045,488       |
|  SHR_3 |         99,413,434         |        198,826,868       |

Total Number of Paired End Reads: 296,002,487
Total Number of Read Fragments: 592,004,974
Average Number of Paired End Reads Per Sample: 98,667,496

3. Trim reads for adaptors and for quality - DONE
-------------------------------------------------
```
  qsub -q compute trim.pbs
```

Trimmed Reads/Read Fragments
----------------------------

|  sample | Number of Paired-End Reads | Number of Read Fragments | Average Read Fragment Length After Trimming (first read fragment) | Average Read Fragment Length After Trimming (second read fragment) | Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:-------:|:--------------------------:|:------------------------:|:-----------------------------------------------------------------:|:------------------------------------------------------------------:|:---------------------------------------:|:------------------------------------------------------:|
| BNLx_3 |  111,066,309  |  222,132,618  | 96.9 | 96.6 |  221,610,558  | 99.8 |
| SHR_1 |  85,522,744  |  171,045,488  | 96.4 | 95.9 |  170,481,552  | 99.7 |
| SHR_3 |  99,413,434  |  198,826,868  | 97.3 | 96.4 |  198,174,360  | 99.7 |

5. Align to ribosomal RNA - DONE
--------------------------------
```
  alignBatch.sh
```

Proportion of Reads Aligned to rRNA
-----------------------------------

This batch was subjected to 2 washes with riboZero.

|  Sample | Number of Paired-End Reads After Trimming | Number of Paired-End Reads with at Least One Fragment Aligned to rRNA | Percent of Paired-End Reads Aligned to rRNA | Number of Paired-End Reads NOT Aligned to rRNA |
|:-------:|:-----------------------------------------:|:---------------------------------------------------------------------:|:-------------------------------------------:|:----------------------------------------------:|
| BNLx_3 |  110,805,279  |  916,133  | 0.8 |  109,889,146 |
| SHR_1 |  85,240,776  |  564,030  | 0.7 |  84,676,746 |
| SHR_3 |  99,087,180  |  675,827  | 0.7 |  98,411,353 |


Total Number of Paired End Reads:  292,977,245    
Average Number of Paired End Reads Per Sample: 97,659,082  


5.RSEM - Quantitation (Strain Specific Ensembl Transcriptome) - DONE
---------------------------
6.RSEM - Quantitation (Strain Specific Reconstructed Transcriptome) - DONE
---------------------------