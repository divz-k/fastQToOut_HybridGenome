# fastQToOut_HybridGenome

dryRun: snakemake -n -s Snakefile.fastqToOut --cores 1 

real run: snakemake -s Snakefile.fastqToOut --cores 8 (needs 48GB)

### Find Barcodes
find the barcodes in this sample, 1st 8 are i7, next 8 are i5 (enrichment). first line looks like this, it has the details about the read; which instrument, position on lane, read1, not filtered and the barcodes it was demuliplexed with. read 2 looks the same (just with 2 instead of 1), same position of barcodes. we just look at 100 lines ~25 reads, if demultiplexing didnt perfectly split the reads, to make sure that a wrong accidnetal barcode isnt read? in my test case 6533004 were corrct barcode and 152470 were wrong (2%)
@LH00211:109:223GGLLT1:1:1101:28674:1080 1:N:0:CATGCTTA+TCTACTCN

### CutAdapt
the illumina read looks like R1(starts from the side of the i5): insert -i7 - p7. R2: insert -i5 -P5. if the insert is short, we will be reading i5-p5 in read2 and i7-p7 in read1. The adapter.txt file contains all possible adapters, with NN positions in the middle to account for any barcode sequence. while this needs to be only removed from 3', we will be safe and match it to any part of the read. this includes partial matches of adapter to 3' end, and if full match, then remove everything following it.

illumina flow cell capturing light techical issues, low signal can be mapped as G. this can lead to sevaral Gs appearing at the end of the read where quality is low. remove Gs from 3'end
create temporary cutadapt files to save space. piping is hard because we have 2 outputs 

the log file of cutadapt by default goes to stderr.  {log} 2>&1 captures stdout and stderr into log

j is the number of CPU cores

m: any length <15 will be discarded

min overlap for a match is -O 10

under triple quotes no need for /to sparate lines


### Bowtie
here we align to genome and directly pipe to samtools sort

bowtie writes alignment in sam format, log(stats) goes to stderr

samtools sorts according to genomic coordinates (already mentioned in the sam file). there will be 2 copies of each read (R1 and R2)

threads decides maximum core usage

bowtie indices are created by bowtie-build from genome fasta, and creates 6 files: 4 .bt, 2.rev.bt

### Picard- removes duplicates
picard isnt a module on HPC, we have it locally on the computr in felix's folder. picardJar 

### Insert Sizes
samtools stats -f: for inclusion (002is properly paired), -F for exclusion (0400 are duplicates) grep ^IS: finds "IS" at the start: this gives a row with multiple fields, column 2,3 have the required fields of insert size and counts.
in the 9th column in the input file, check for (bitwise ^2) length

### Genome Coverage
filters and send bam files into bedtools, which writes coverage as a vector along the genome

additional constraint ignores reads that did not align (AS) and ambiguous alignments (XS)

'# || ($1 ~ "@")' ensures headers are kept
