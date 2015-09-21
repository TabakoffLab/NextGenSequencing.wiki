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