# RNAseq Pipeline
## Inputs
1. Folder containing fastq files with paired end cDNA sequences. 
The pipeline expects seperate files for forward and reverse reads.
Files should be named with the following pattern: [Prefix]\_[Condition]\_[Timepoint]\_[Replicate]\_[Suffix] 
Files should end with the forward or reverse read suffix (ex. R1_fastq.gz)
Differential expression is base don the [Condition] field.  
2. Transcriptome fasta file
FASTA format file which contains the transcriptome that the RNAseq reads are derived from.
3. Compare list.
Comma separated list of the comparisons to be made with differential expression. Each value is a pair of conditions separated by a dash. The first condition in each pair is the reference level.
This is entered with the command line argument -cl or --compare_list. 
## Outputs
1. RNAseq quantification output from salmon
2. Length scaled Transcript-Per-Million (TPM) 
3. Differential Expression output from DESeq2

## To run:
On a slurm cluster simply run "python RNAseq.py [options]" with a conda environment containing the required dependencies active. On another type of cluster edit the --cluster option in the run_snakeMake.sh file