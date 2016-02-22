BN-Lx and SHR Female Brain Total RNA RNA-Seq
========================================================

* 4 samples per strain (SHR1, SHR2, SHR3, SHR4, BNLx1, BNLx2, BNLx3, BNLx4)
* ribosomal RNA depleted total RNA
* 2X100 reads using the stranded protocol
* sequencing done by Beckman Coulter Genomics - received June 18th, 2014
  * sequenced on HiSeq2500 (rapid runs)
  * each sample was pooled with a sample from the opposite strain and each pool was put into two lanes of the HiSeq2500
* synthetic spike-in were added to each sample
  * SHR1, SHR3, BNLx2, and BNLx4 have mix 1; SHR2, SHR4, BNLx1, and BNLx3 have mix 2
  * 4 microliters of 1:100 diluted spikes were add after RNA extraction but before rRNA-depletion
  * Information regarding the spike-ins can be found here: http://products.invitrogen.com/ivgn/product/4456739

1. Number of reads sent for each sample - Copied from rn5
-------------------------------------------------

Raw Reads/Read Fragments
---------------------------

|id  | sample | lane | Number of Paired-End Reads | Number of Read Fragments |
|:---|:------:|:----:|:--------------------------:|:------------------------:|
|1   | BNLx1  | L001 |         62,784,996         |       125,569,992        |
|9   | BNLx1  | L002 |         64,290,267         |       128,580,534        |
|2   | BNLx2  | L001 |         68,391,044         |       136,782,088        |
|10  | BNLx2  | L002 |         68,269,835         |       136,539,670        |
|3   | BNLx3  | L001 |         64,358,304         |       128,716,608        |
|11  | BNLx3  | L002 |         66,204,000         |       132,408,000        |
|4   | BNLx4  | L001 |         51,229,872         |       102,459,744        |
|12  | BNLx4  | L002 |         51,698,100         |       103,396,200        |
|5   |  SHR1  | L001 |         60,154,945         |       120,309,890        |
|13  |  SHR1  | L002 |         61,642,412         |       123,284,824        |
|6   |  SHR2  | L001 |         49,555,245         |        99,110,490        |
|14  |  SHR2  | L002 |         49,452,858         |        98,905,716        |
|7   |  SHR3  | L001 |         62,786,750         |       125,573,500        |
|15  |  SHR3  | L002 |         64,265,863         |       128,531,726        |
|8   |  SHR4  | L001 |         68,375,841         |       136,751,682        |
|16  |  SHR4  | L002 |         68,643,223         |       137,286,446        |

Total Number of Paired End Reads: 982,103,555  
Total Number of Read Fragments:  1,964,207,110  
Average Number of Paired End Reads Per Sample: 122,762,944  

3. Trim reads for adaptors and for quality
---------------
```
qsub -q compute trim.pbs
```

4. Characterize Trimmed Reads
---------------

Trimmed Reads/Read Fragments
---------------------------

| sample | lane | Number of Paired-End Reads | Number of Read Fragments | Average Read Fragment Length After Trimming (first read fragment) | Average Read Fragment Length After Trimming (second read fragment) | Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:------:|:----:|:--------------------------:|:------------------------:|:-----------------------------------------------------------------:|:------------------------------------------------------------------:|:---------------------------------------:|:------------------------------------------------------:|
| BNLx1 | L001 |  62,784,996  |  125,569,992  | 97.7 | 96.9 |  123,837,832  | 98.6 |
| BNLx1 | L002 |  64,290,267  |  128,580,534  | 97.7 | 96.8 |  126,788,752  | 98.6 |
| BNLx2 | L001 |  68,391,044  |  136,782,088  | 96.4 | 95.4 |  135,013,320  | 98.7 |
| BNLx2 | L002 |  68,269,835  |  136,539,670  | 96.3 | 95.3 |  134,735,710  | 98.7 |
| BNLx3 | L001 |  64,358,304  |  128,716,608  | 98.0 | 96.9 |  127,437,610  | 99.0 |
| BNLx3 | L002 |  66,204,000  |  132,408,000  | 98.0 | 96.9 |  131,065,452  | 99.0 |
| BNLx4 | L001 |  51,229,872  |  102,459,744  | 96.6 | 96.0 |  101,490,630  | 99.1 |
| BNLx4 | L002 |  51,698,100  |  103,396,200  | 96.6 | 96.0 |  102,416,604  | 99.1 |
| SHR1 | L001 |  60,154,945  |  120,309,890  | 98.5 | 97.3 |  118,771,960  | 98.7 |
| SHR1 | L002 |  61,642,412  |  123,284,824  | 98.5 | 97.2 |  121,686,694  | 98.7 |
| SHR2 | L001 |  49,555,245  |  99,110,490  | 96.1 | 95.1 |  98,184,268  | 99.1 |
| SHR2 | L002 |  49,452,858  |  98,905,716  | 96.0 | 95.0 |  97,976,230  | 99.1 |
| SHR3 | L001 |  62,786,750  |  125,573,500  | 97.6 | 96.4 |  123,716,186  | 98.5 |
| SHR3 | L002 |  64,265,863  |  128,531,726  | 97.6 | 96.4 |  126,610,144  | 98.5 |
| SHR4 | L001 |  68,375,841  |  136,751,682  | 98.3 | 97.2 |  135,148,668  | 98.8 |
| SHR4 | L002 |  68,643,223  |  137,286,446  | 98.3 | 97.2 |  135,665,590  | 98.8 |


Total Number of Paired End Reads After Trimming:  970,272,825   
Total Number of Read Fragments After Trimming:  1,940,545,650  
Average Number of Paired End Reads Per Sample After Trimming:  60,642,052   


5. Align to ribosomal RNA 
---------------------------
```
alignBatch.sh
```

Proportion of Reads Aligned to rRNA
-----------------------------------

| Sample | Lane | Number of Paired-End Reads After Trimming | Number of Paired-End Reads with at Least One Fragment Aligned to rRNA | Percent of Paired-End Reads Aligned to rRNA | Number of Paired-End Reads NOT Aligned to rRNA |
|:------:|:------:|:-----------------------------------------:|:---------------------------------------------------------------------:|:-------------------------------------------:|:----------------------------------------------:|
| BNLx1 | L001 |  61,918,916  |  2,820,397  | 4.6 |  59,098,519  |
| BNLx1 | L002 |  63,394,376  |  2,886,792  | 4.6 |  60,507,584  |
| BNLx2 | L001 |  67,506,660  |  7,428,323  | 11.0 |  60,078,337  |
| BNLx2 | L002 |  67,367,855  |  7,234,771  | 10.7 |  60,133,084  |
| BNLx3 | L001 |  63,718,805  |  7,778,164  | 12.2 |  55,940,641  |
| BNLx3 | L002 |  65,532,726  |  7,986,384  | 12.2 |  57,546,342  |
| BNLx4 | L001 |  50,745,315  |  2,288,013  | 4.5 |  48,457,302  |
| BNLx4 | L002 |  51,208,302  |  2,304,302  | 4.5 |  48,904,000  |
| SHR1 | L001 |  59,385,980  |  1,437,795  | 2.4 |  57,948,185  |
| SHR1 | L002 |  60,843,347  |  1,472,148  | 2.4 |  59,371,199  |
| SHR2 | L001 |  49,092,134  |  5,034,992  | 10.3 |  44,057,142  |
| SHR2 | L002 |  48,988,115  |  4,894,923  | 10.0 |  44,093,192  |
| SHR3 | L001 |  61,858,093  |  1,118,840  | 1.8 |  60,739,253  |
| SHR3 | L002 |  63,305,072  |  1,142,829  | 1.8 |  62,162,243  |
| SHR4 | L001 |  67,574,334  |  1,350,236  | 2.0 |  66,224,098  |
| SHR4 | L002 |  67,832,795  |  1,348,944  | 2.0 |  66,483,851 |

**Total Number of Paired End Reads After Eliminating rRNA Aligned Reads:** 911,744,972  
**Average Number of Paired End Reads Per Sample After Eliminating rRNA Aligned Reads:**   56,984,061  
**Average Percent of Paired End Reads Eliminated Due to Alignment to rRNA:** 6.05  


6. Align to strain-specific genome - DONE
---------------
```
qsub -q compute bnlx.pbs
qsub -q compute shr.pbs
```

### Statistics on Alignment to Genome
|                           Label                           | BNLx (num) | BNLx (pct) | SHR (num) | SHR (pct) |
|:---------------------------------------------------------:|:-----------:|:-----------:|:-----------:|:-----------:|
| number of paired-end reads |  450,665,809  |  |  461,079,163  | |
| number of left reads mapped to genome |  438,234,610  | 97.2 |  445,194,962  | 96.6 |
| number of right reads mapped to genome |  439,128,406  | 97.4 |  446,337,404  | 96.8 |
| number of mapped left reads with multiple alignments |  67,621,483  | 15.4 |  72,249,963  | 16.2 |
| number of mapped right reads with multiple alignments |  67,929,654  | 15.5 |  72,761,054  | 16.3 |
| number of mapped left reads with more than 20 alignments |  1,657,638  | 0.4 |  1,979,947  | 0.4 |
| number of mapped right reads with more than 20 alignments |  1,659,170  | 0.4 |  1,984,280  | 0.4 |
| number of mapped read pairs |  433,262,418  | 96.1 |  438,166,236  | 95.0 |
| number of mapped read pairs with multiple alignments |  67,039,915  | 15.5 |  71,544,504  | 16.3 |
| number of mapped read pairs with discordant alignments |  5,492,340  | 1.3 |  6,433,996  | 1.5 |
| concordant pair alignment |  | 94.9 |  | 93.6 |


7. RSEM - DONE
-----------------
```
qsub -q compute bnlx_rsem.pbs
qsub -q compute shr_rsem.pbs
```

