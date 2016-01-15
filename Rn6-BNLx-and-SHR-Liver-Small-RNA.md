# RN6 BNLx/SHR Liver Small RNA
## Description

1. Raw Counts - DONE
--------------------
Counted by the trimming script for smallRNA.

Raw Reads/Read Fragments
---------------------------

| sample  | Lane | Number of Read Fragments |
|:-------:|:-------:|:------------------------:|
| BNLx1 | L002 |  21,284,336 |
| BNLx1 | L003 |  20,988,740 |
| BNLx2 | L002 |  34,613,866 |
| BNLx2 | L003 |  34,059,326 |
| BNLx3 | L002 |  36,700,907 |
| BNLx3 | L003 |  36,182,800 |
| SHR5 | L002 |  37,975,289 |
| SHR5 | L003 |  37,389,130 |
| SHR1 | L002 |  41,537,074 |
| SHR1 | L003 |  40,909,798 |


Total Number of Read Fragments:  341,641,266  
Average Number of Paired End Reads Per Sample:  34,164,127  


2. Trimming - DONE
--------------------
```
/storage/mahaffey/BNLx.SHR.Liver.smallRNA.UCD/trimCutAdapt.pbs
```

Trimmed Reads/Read Fragments
---------------------------

| sample  | Number of Read Fragments | Average Read Fragment Length After Trimming| Number of Read Fragments After Trimming | Percent of Read Fragments That Remained After Trimming |
|:-------:|:------------------------:|:------------------------------------------:|:----------------------------------------------:|:---------------------------------------:|


Total Number of Read Fragments After Trimming:    
Average Number of Paired End Reads Per Sample After Trimming:  

3. Align rRNA - DONE
--------------------
```
/storage/mahaffey/BNLx.SHR.Liver.smallRNA.UCD/alignBatch.sh
```

rRNA Aligned Reads/Read Fragments
---------------------------

| Sample  | Number of fragments After Trimming | Number of read fragments aligned to rRNA | Percent of read fragments aligned to rRNA | Number of read fragments NOT Aligned to rRNA |
|:-------:|:-----------------------------------------:|:---------------------------------------------------------------------:|:-------------------------------------------:|:----------------------------------------------:|



4. Align Genome - DONE
--------------------

5. MirDeep - DONE
--------------------

6. Align to Novel/Known unified list of miRNA Precursors - Running
--------------------