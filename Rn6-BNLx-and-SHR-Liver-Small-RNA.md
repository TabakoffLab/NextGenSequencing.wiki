# RN6 BNLx/SHR Liver Small RNA
## Description

1. Raw Counts - DONE
--------------------
Counted by the trimming script for smallRNA.

Raw Reads/Read Fragments
---------------------------

| sample  | Number of Read Fragments |
|:-------:|:------------------------:|

Total Number of Read Fragments:   
Average Number of Paired End Reads Per Sample: 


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