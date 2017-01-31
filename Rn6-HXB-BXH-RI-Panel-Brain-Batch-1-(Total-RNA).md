Rn6 RI Panel - Batch 1 (Brain) Total RNA RNA-Seq
========================================================

* 2 samples per strain (SHR, BXH12, HXB13, HXB17, HXB2, HXB25, HXB27, HXB7)
* tissues received from Dr. Michal Pravenec at Academy of Sciences of the Czech Republic, Prague, Czech Republic
* ribosomal RNA depleted total RNA
* 2X100 reads using the stranded protocol
* sequencing done by Beckman Coulter Genomics - received September 5, 2014
* synthetic spike-in were added to each sample 
  * SHR_1, BXH12_1, HXB13_1, HXB17_1, HXB2_1, HXB25_1, HXB27_1, and HXB7_1 have mix 1; SHR_2, BXH12_2, HXB13_2, HXB17_2, HXB2_2, HXB25_2, HXB27_2, and HXB7_2 have mix 2
  * 4 mL of 1:100 diluted spikes were added after RNA extraction but before rRNA-depletion
  * Information regarding the spike-ins can be found here: http://products.invitrogen.com/ivgn/product/4456739

1. Prep Files - untarred/unziped/zipped individually
---------------
```
unzip.pbs
zip.pbs
```

2. Determine number of reads sent for each sample - Copied from rn5
-------------------------------------------------

Raw Reads/Read Fragments
---------------------------

| sample  | Number of Paired-End Reads | Number of Read Fragments |
|:-------:|:--------------------------:|:------------------------:|
| BXH12_1 |        158,661,335         |       317,322,670        |
| BXH12_2 |        189,172,520         |       378,345,040        |
| HXB13_1 |        137,084,983         |       274,169,966        |
| HXB13_2 |        132,515,930         |       265,031,860        |
| HXB17_1 |        132,884,089         |       265,768,178        |
| HXB17_2 |        206,344,183         |       412,688,366        |
| HXB2_1  |        105,150,313         |       210,300,626        |
| HXB2_2  |        130,036,249         |       260,072,498        |
| HXB25_1 |        115,639,769         |       231,279,538        |
| HXB25_2 |        178,617,581         |       357,235,162        |
| HXB27_1 |        120,993,425         |       241,986,850        |
| HXB27_2 |        145,364,335         |       290,728,670        |
| HXB7_1  |        128,794,212         |       257,588,424        |
| HXB7_2  |        195,878,926         |       391,757,852        |
|  SHR_1  |        156,973,256         |       313,946,512        |
|  SHR_2  |        169,578,776         |       339,157,552        |


Total Number of Paired End Reads: 2,403,689,882  
Total Number of Read Fragments:  4,807,379,764  
Average Number of Paired End Reads Per Sample: 150,230,618  

3. Trim reads for adaptors and for quality - DONE
---------------

```
/home/mahaffey/trim.sh
```


4. Characterize Trimmed Reads - DONE
---------------

Trimmed Reads/Read Fragments
---------------------------

| sample  | lane | Number of Paired-End Reads | Number of Read Fragments | Average Read Fragment Length After Trimming (first read fragment) | Average Read Fragment Length After Trimming (second read fragment) | Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:-------:|:----:|:--------------------------:|:------------------------:|:-----------------------------------------------------------------:|:------------------------------------------------------------------:|:---------------------------------------:|:------------------------------------------------------:|
| BXH12_1 | L1 |  79,425,993  |  158,851,986  | 96.9 | 95.3 |  154,512,574  | 97.3 |
| BXH12_1 | L2 |  79,235,342  |  158,470,684  | 96.9 | 95.4 |  154,199,164  | 97.3 |
| BXH12_2 | L1 |  95,934,792  |  191,869,584  | 91.7 | 90.5 |  187,446,990  | 97.7 |
| BXH12_2 | L2 |  93,237,728  |  186,475,456  | 91.6 | 90.3 |  182,296,970  | 97.8 |
| HXB13_1 | L1 |  68,614,312  |  137,228,624  | 93.8 | 92.2 |  133,569,574  | 97.3 |
| HXB13_1 | L2 |  68,470,671  |  136,941,342  | 93.9 | 92.2 |  133,197,512  | 97.3 |
| HXB13_2 | L1 |  66,448,581  |  132,897,162  | 95.1 | 93.7 |  130,992,004  | 98.6 |
| HXB13_2 | L2 |  66,067,349  |  132,134,698  | 95.0 | 93.7 |  130,254,210  | 98.6 |
| HXB17_1 | L1 |  66,025,749  |  132,051,498  | 92.6 | 90.7 |  129,042,304  | 97.7 |
| HXB17_1 | L2 |  66,858,340  |  133,716,680  | 92.7 | 90.8 |  130,604,240  | 97.7 |
| HXB17_2 | L1 |  102,517,288  |  205,034,576  | 96.7 | 95.2 |  201,473,084  | 98.3 |
| HXB17_2 | L2 |  103,826,895  |  207,653,790  | 96.7 | 95.2 |  203,829,482  | 98.2 |
| HXB2_1 | L1 |  49,921,299  |  99,842,598  | 95.3 | 92.0 |  95,806,068  | 96.0 |
| HXB2_1 | L2 |  55,229,014  |  110,458,028  | 95.5 | 92.8 |  106,517,282  | 96.4 |
| HXB2_2 | L1 |  64,546,195  |  129,092,390  | 94.3 | 92.1 |  122,491,824  | 94.9 |
| HXB2_2 | L2 |  65,490,054  |  130,980,108  | 94.3 | 92.1 |  124,273,948  | 94.9 |
| HXB25_1 | L1 |  57,270,703  |  114,541,406  | 94.6 | 93.5 |  112,283,754  | 98.0 |
| HXB25_1 | L2 |  58,369,066  |  116,738,132  | 94.6 | 93.5 |  114,338,604  | 97.9 |
| HXB25_2 | L1 |  89,391,911  |  178,783,822  | 96.9 | 95.1 |  175,132,770  | 98.0 |
| HXB25_2 | L2 |  89,225,670  |  178,451,340  | 97.0 | 95.2 |  174,874,542  | 98.0 |
| HXB27_1 | L1 |  61,440,747  |  122,881,494  | 93.8 | 91.2 |  120,281,858  | 97.9 |
| HXB27_1 | L2 |  59,552,678  |  119,105,356  | 93.7 | 91.0 |  116,659,630  | 97.9 |
| HXB27_2 | L1 |  69,017,734  |  138,035,468  | 92.4 | 88.2 |  132,305,470  | 95.8 |
| HXB27_2 | L2 |  76,346,601  |  152,693,202  | 92.6 | 89.2 |  147,371,710  | 96.5 |
| HXB7_1 | L1 |  64,586,450  |  129,172,900  | 96.3 | 94.9 |  127,268,546  | 98.5 |
| HXB7_1 | L2 |  64,207,762  |  128,415,524  | 96.3 | 94.9 |  126,537,386  | 98.5 |
| HXB7_2 | L1 |  98,150,006  |  196,300,012  | 97.2 | 95.9 |  193,055,242  | 98.3 |
| HXB7_2 | L2 |  97,728,920  |  195,457,840  | 97.2 | 95.9 |  192,119,122  | 98.3 |
| SHR1_1 | L1 |  78,020,870  |  156,041,740  | 94.5 | 92.2 |  151,866,502  | 97.3 |
| SHR1_1 | L2 |  78,952,386  |  157,904,772  | 94.5 | 92.2 |  153,615,544  | 97.3 |
| SHR1_2 | L1 |  84,086,289  |  168,172,578  | 97.9 | 96.8 |  166,001,644  | 98.7 |
| SHR1_2 | L2 |  85,492,487  |  170,984,974  | 97.9 | 96.8 |  168,745,762  | 98.7 |


Total Number of Paired End Reads After Trimming: 2,346,482,658   
Total Number of Read Fragments After Trimming:  4,692,965,316   
Average Number of Paired End Reads Per Sample After Trimming:  73,327,583   

5. Align to ribosomal RNA (Hisat2) - DONE
---------------------------
```
alignBatch.pbs
```

Proportion of Reads Aligned to rRNA
-----------------------------------
This batch was only subjected to 1 wash with riboZero.  The next batch received two washes.  



| Sample  | Number of Paired-End Reads After Trimming | Number of Paired-End Reads with at Least One Fragment Aligned to rRNA | Percent of Paired-End Reads Aligned to rRNA | Number of Paired-End Reads NOT Aligned to rRNA |
|:-------:|:-----------------------------------------:|:---------------------------------------------------------------------:|:-------------------------------------------:|:----------------------------------------------:|
| BXH12_1_L1 | 77,256,287  | 624,556 |	0.8 | 76,631,731 |
| BXH12_1_L2 | 77,099,582  | 626,023 |	0.8 | 76,473,559 |
| BXH12_2_L1 | 93,723,495  | 8,258,861 | 8.8 | 85,464,634 |
| BXH12_2_L2 | 91,148,485  | 8,022,915 | 8.8 | 83,125,570 |
| HXB13_1_L1 | 66,784,787  | 1,226,530 | 1.8 | 65,558,257 |
| HXB13_1_L2 | 66,598,756  | 1,211,117 | 1.8 | 65,387,639 |
| HXB13_2_L1 | 65,496,002  | 5,066,088 | 7.7 | 60,429,914 |
| HXB13_2_L2 | 65,127,105  | 5,021,929 | 7.7 | 60,105,176 |
| HXB17_1_L1 | 64,521,152  | 2,549,808 | 4.0 | 61,971,344 |
| HXB17_1_L2 | 65,302,120  | 2,571,093 | 3.9 | 62,731,027 |
| HXB17_2_L1 | 100,736,542  | 1,829,621 | 1.8 | 98,906,921 |
| HXB17_2_L2 | 101,914,741  | 1,851,598 | 1.8 | 100,063,143 |
| HXB2_1_L1 | 47,903,034  | 378,995 | 0.8 | 47,524,039 |
| HXB2_1_L2 | 53,258,641  | 415,180 | 0.8 | 52,843,461 |
| HXB2_2_L1 | 61,245,912  | 666,048 | 1.1 | 60,579,864 |
| HXB2_2_L2 | 62,136,974  | 670,244 | 1.1 | 61,466,730 |
| HXB25_1_L1 | 56,141,877  | 929,379 | 1.7 | 55,212,498 |
| HXB25_1_L2 | 57,169,302  | 941,091 | 1.6 | 56,228,211 |
| HXB25_2_L1 | 87,566,385  | 776,035 | 0.9 | 86,790,350 |
| HXB25_2_L2 | 87,437,271  | 775,294 | 0.9 | 86,661,977 |
| HXB27_1_L1 | 60,140,929  | 894,362 | 1.5 | 59,246,567 |
| HXB27_1_L2 | 58,329,815  | 866,957 | 1.5 | 57,462,858 |
| HXB27_2_L1 | 66,152,735  | 902,736 | 1.4 | 65,249,999 |
| HXB27_2_L2 | 73,685,855  | 1,033,625 | 1.4 | 72,652,230 |
| HXB7_1_L1 | 63,634,273  | 849,494 | 1.3 | 62,784,779 |
| HXB7_1_L2 | 63,268,693  | 833,379 | 1.3 | 62,435,314 |
| HXB7_2_L1 | 96,527,621  | 2,149,151 | 2.2 | 94,378,470 |
| HXB7_2_L2 | 96,059,561  | 2,116,427 |	2.2 | 93,943,134 |
| SHR1_1_L1 | 75,933,251  | 985,640  | 1.3 | 74,947,611 |
| SHR1_1_L2 | 76,807,772  | 989,583 | 1.3 | 75,818,189 |
| SHR1_2_L1 | 83,000,822  | 567,901 | 0.7 | 82,432,921 |
| SHR1_2_L2 | 84,372,881  | 574,752 | 0.7 | 83,798,129 |


Total Number of Paired End Reads After Trimming: 2,289,306,246  
Average Number of Paired End Reads Per Sample After Trimming:  71,540,820  

6. RSEM - Quantitation (Strain Specific Ensembl Transcriptome) - DONE
7. RSEM - Quantitation (Strain Specific Reconstructed Transcriptome) - DONE



