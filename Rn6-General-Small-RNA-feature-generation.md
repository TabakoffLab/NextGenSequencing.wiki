Process to generate strain specific fasta files for each RNA type:
* miRNA
* snoRNA
* miscellaneous RNA(tRNA, small mRNA, snRNA, etc)



# miRNA
  1. Across all 3 tissues in parental strains
    1. Trim (Per standard small RNA pipeline on Eureka)  
    1. Align to rRNA (Per standard small RNA pipeline on Eureka)  
    1. Align to Strain Specific Genome (Per standard small RNA pipeline on Eureka)  
    1. Run mirDeep with aligned reads  
      Problems with installing miRDeep2 required running miRDeep on PhenoGen.  It appears to be installed on Sysgen, but does not work as of Jan 2016.  
      1. Create collapsed Reads and ARF  

        ```perl /usr/local/mirdeep2/bwa_sam_converter.pl -i BNLx.sam -c -o BNLx.collapsed.fa -a BNLx.reads.collapsed.arf```  

      1. Run miRDeep   

        ```perl /usr/local/mirdeep2/miRDeep2.pl BNLx.collapsed.fa BNLx.rn6.mirdeep.fa BNLx.reads.collapsed.arf ../../Rn_miRNAmature.fa ../../Mm_miRNAmature.fa ../../Rn_precursor.fa -t Rat 2> BNLx.out```  

    1. parse mirDeep results  

  1. Merge mirDeep results across tissues and strains and known from Ensembl and RefSeq  
    ``` ```
  1. Generate Strain Specific Fasta for the full list of merged features(Step 2)
  ``` ```

# snoRNA
  1. Split Strain Specific Chromosome files into 1 chromosome per file
  2. Run ACASeeker on each chromosome
  3. Run CDSeeker on each chromosome
  4. Merge all ACASeeker output into one file
  5. Merge all CDSeeker output into one file
  6. Parse ACA,CD Seeker output files
  7. Merge Ensembl snoRNAs with ACA, CD Seeker features with different score cutoffs
  8. Create Strain Specific Fasta Files

# miscellaneous RNA
  1. Download list from Ensembl.
  2. Create strain specific Fasta Files.