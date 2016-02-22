 1.  Prepped individual read files(zipped) Raw Reads/Read Fragments - copied from Rn5  
---------------------------

| sample | Number of Paired-End Reads | Number of Read Fragments |
|:------:|:--------------------------:|:------------------------:|
| BNLx1  |         44,299,616         |        88,599,232        |
| BNLx2  |         16,119,034         |        32,238,068        |
| BNLx3  |         16,801,510         |        33,603,020        |
|  SHR1  |         55,548,038         |       111,096,076        |
|  SHR2  |         29,305,338         |        58,610,676        |
|  SHR3  |         30,404,731         |        60,809,462        |


Total Number of Paired End Reads: 192,478,267  
Total Number of Read Fragments:  384,956,534  
Average Number of Paired End Reads Per Sample: 32,079,711  



2. Trim reads for adaptors and for quality - DONE
---------------
```
/home/mahaffey/trim.sh
```

3. Count and characterize trimmed reads 
---------------------------------

Trimmed Reads/Read Fragments
---------------------------

| sample | Number of Paired-End Reads | Number of Read Fragments | Average Read Fragment Length After Trimming (first read fragment) | Average Read Fragment Length After Trimming (second read fragment) | Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:------:|:--------------------------:|:------------------------:|:-----------------------------------------------------------------:|:------------------------------------------------------------------:|:---------------------------------------:|:------------------------------------------------------:|
| BNLx1 |  44,299,616  |  88,599,232  | 95.1 | 95.1 |  85,971,762  | 97.0 |
| BNLx2 |  16,119,034  |  32,238,068  | 95.2 | 95.2 |  31,260,726  | 97.0 |
| BNLx3 |  16,801,510  |  33,603,020  | 95.1 | 95.1 |  32,494,538  | 96.7 |
| SHR1 |  55,548,038  |  111,096,076  | 95.0 | 94.5 |  108,491,745  | 97.7 |
| SHR2 |  29,305,338  |  58,610,676  | 95.6 | 95.6 |  56,999,522  | 97.3 |
| SHR3 |  30,404,731  |  60,809,462  | 94.9 | 95.0 |  58,941,914  | 96.9 |

  
Total Number of Paired End Reads After Trimming: 187,080,104  
Total Number of Read Fragments After Trimming:  374,160,207  
Average Number of Paired End Reads Per Sample After Trimming: 31,180,017   

5.  Align trimmed reads to strain specific genomes including mitochondrial chromosome - DONE
----------------
```
/storage/saba/BNLx.SHR.Brain.polyARNA/alignBatch.sh
```
which calls the following script for each sample.  
```
/home/mahaffey/alignRRNA_unstranded.sh
```

### Statistics on Alignment to Genome
|                           Label                           | BNLx (num) | BNLx (pct) | SHR (num) | SHR (pct) |
|:---------------------------------------------------------:|:-----------:|:-----------:|:-----------:|:-----------:|
| number of paired-end reads |  74,636,336  |  |  111,467,089  |  |
| number of left reads mapped to genome |  70,697,792  | 94.7 |  105,807,064  | 94.9 |
| number of right reads mapped to genome |  70,553,684  | 94.5 |  105,505,344  | 94.7 |
| number of mapped left reads with multiple alignments |  5,620,593  | 8.0 |  7,589,125  | 7.2 |
| number of mapped right reads with multiple alignments |  5,606,350  | 7.9 |  7,556,502  | 7.2 |
| number of mapped left reads with more than 20 alignments |  88,843  | 0.1 |  138,570  | 0.1 |
| number of mapped right reads with more than 20 alignments |  88,824  | 0.1 |  138,521  | 0.1 |
| number of mapped read pairs |  68,320,939  | 91.5 |  102,127,151  | 91.6 |
| number of mapped read pairs with multiple alignments |  5,407,048  | 7.9 |  7,286,123  | 7.1 |
| number of mapped read pairs with discordant alignments |  1,244,308  | 1.8 |  1,780,237  | 1.7 |
| concordant pair alignment |  | 89.9 |  | 90 |

6. RSEM - DONE
---------------