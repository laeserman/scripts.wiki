# **Phylogenomics and Population Genomics using Target Capture Data**

Note: This wiki describes how to go from raw sequence data to results for target capture data with no coding background. Many of these steps have alternatives that you are free to explore. This just shows one approach. This tutorial also assumes you are working in Ubuntu or a Windows computer with Ubuntu for windows, either with root access to install software. 

## Download and Install Programs
1. Install Ubuntu for Windows - https://learn.microsoft.com/en-us/windows/wsl/install; PUTTY is an alternative

1. Download and install Filezilla Client - https://filezilla-project.org/

1. Open Ubuntu and navigate to your “Documents” folder
     - Use the “cd” command to change directories
     - In Linux, a folder = a directory

     `cd /mnt/c/Users/leserman/Documents`

1. Make a new folder called “Programs”
     - Use the “mkdir” command to make a new directory

     `mkdir Programs`

1. Install wget, a program that allows you to download files from links directly to your computer. Type “wget” into the terminal.

     `wget`

      This should return:

     `wget: missing URL
     Usage: wget [OPTION]... [URL]...
     Try wget --help for more options.`

1. Install python
     `sudo apt-get install python`

1. Install conda: https://docs.conda.io/en/latest/miniconda.html#linux-installers
     - Right click on the correct conada installer for your version of python
     - Type "wget" then paste the link

1. Install other standard programs: emacs, gunzip, tar, perl, python, screen, conda

     For example:

     `sudo apt-get install python3`

1. Install all HybPiper dependencies: https://github.com/mossmatters/HybPiper

     For example:
   
     `sudo apt-get install ncbi-blast+`
     `conda install seaborn`
     `conda install -c conda-forge pebble`

1. Learn to use screen and emacs. Screen is a unix program that allows you to start a program and leave it running even if you logout of the terminal. Emacs is a text editing program. Other equivalent programs include nano, vi, vim, etc. I prefer emacs because it automatically saves a copy of your previous file version in case you save a mistake.

1. Install VCFtools: https://vcftools.github.io/downloads.html

1. Install perl

## Assemble Genes in each sample

1. Make three project specific folders: 
     
     Data - this is for permanent data storage
     
     Assembly - this is for assembling reads into genes
     
     Analysis - this is for downstream population genetic or phylogenetic analysis

1. Copy fastq.gz files into the Data folder. Do not touch these files, these are your raw data files.

1. Also copy fastq.gz files into the Assembly folder. You can move, delete, modify things here. Each sample will come with 8 files named "L001" "L002" "L003" and "L004" for each read orientation, i.e. R1 and R2. 

1. Unzip the *.gz files.

     `gunzip *.gz`

1. Make a list of sample names and call it list.txt. The list should be a file with one sample name per line.

     Example list.txt

     >     S1
     >     S2
     >     S3

1. Concatenate the 4 R1 and 4 R2 files together using the cat_fastq.pl perl script. 

     `perl cat_fastq.pl list.txt`

1. Next, create a file called libID.txt with your sample names and corresponding R1 and R2 file names that were output from the last step. For example:

     >     S1     S1_R1.fastq
     >     S1     S1_R2.fastq
     >     S2     S2_R1.fastq
     >     S2     S2_R2.fastq
     >     S3     S3_R1.fastq
     >     S3     S3_R2.fastq

1. Run Trimmomatic. First, edit the batchTrimmomatic.pl script (found in this repository) to point to your version of Trimmomatic. Use the appropriate fasta file of adapter sequences for your kit. Common ones are included with the download of Trimmomatic in the adapter folder. This step removes adapters, poor quality sequence, and keep only paired reads. You can delete the "unpaired" files, we won't use unpaired reads.

     `perl batchTrimmomatic.pl TruSeq2-PE.fa libID.txt`

1. Obtain your bait file. If using Angiosperms353, Download the mega353.zip file and filter for your taxon https://github.com/chrisjackson-pellicle/NewTargets

1. Run HybPiper using the paired fastq files and the filtered mega353 (or other bait file) as the reference. Refer to the HybPiper wiki for instructions on how to run HybPiper.

## Population Genomics Workflow

1. Retrieve intron sequences for each gene using the HybPiper retrieve sequences script. Move the intron files into a new directory and move into that new directory.

1. Remove genes with fewer than 50% of samples sequenced.

1. Extract the longest sequence using the longest_seq.pl perl script. This will serve as your reference for SNP calling. The output here is reference.fasta, and the input is all the intron fasta files (hence *.fasta).

     `perl longest_seq.pl reference.fasta *.fasta`

1. Remove the sample names from the reference.fasta file.

     Example: `sed -i 's/[0-9][0-9][0-9][0-9]_S[0-9][0-9][0-9]-//' Trillium_reference.fasta`
 
1. Download and edit the variantcall_MOD.sh script to point to your install of gatk. 

1. For each sample, run the variantcall_MOD.sh script. This was originally from https://github.com/lindsawi/HybSeq-SNP-Extraction with some modifications using the reference.fasta you just created as your reference for SNP calling. In this example S123 is your sample name. If gatk is failing from a memory issue, insert "--java-options "-Xmx8G"" after gatk in the script. Change the 8G to the correct amount of memory needed.

     `bash variantcall_MOD.sh reference.fasta S123`

1. After running variantcall_MOD.sh on all samples, move the newly created -g.vcf files for each sample into a new directory and move into that new directory.

1. Run the GenotypesToPCA_MOD.sh script to compile each sample VCF file into one for the entire cohort of samples. The script will then run through other gatk programs to filter SNPs and indels. Note that Gatk will only flag SNPs as pass or fail, the VCF file then needs to be run through vcftools to actually remove SNPs that do not pass the filters. In this example, use the reference created above. For the $prefix field, use the name of the species/project you want to call the resulting cohort VCF file.

     `bash GenotypesToPCA_MOD.sh reference.fasta Tpersistens`

1. Remove sites that do not pass quality filters using VCFtools. The "$prefix".snp.filtered.nocall.vcf file includes only SNPs that pass a hard filter and no indels.

     `vcftools --vcf Tpersistens.snp.filtered.nocall.vcf --out Tpersistens.snp.filtered.nocall_filtered.vcf --recode --remove-filtered-all`

1. Remove sites out of HWE using VCFtools. 

     `vcftools --vcf Tpersistens.snp.filtered.nocall_filtered.vcf --out Tpersistens.hwe.vcf --recode --hwe`

1. We now need to extract a single SNP per locus. Using the Tpersistens.hwe.vcf, extract the first three columns of the SNP portion of the VCF file. Create a CSV file with the headers: CHROM,POS,ID.

1. In R, use the Create Subsample_SNPs_oneper.R script to create N number of subsets where you randomly sample one SNP per locus.

1. Use VCFtools to create VCF files using the CSV files you created in R.

     `perl subsample.pl`

1. You are now ready to analyze your data. Use all or a subset of these subsampled vcf files.

1. One option is to use the R packages vcfR, adegenet, and hierfstat implemented in the PopGen.R script to calculate things like heterozygosity, inbreeding, build a PCA, and DAPC.






