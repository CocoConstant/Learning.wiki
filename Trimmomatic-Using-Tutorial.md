# 1. Introduce
Trimmomatic is a bioinformatic software designed to remove adapter(接头) of Illumina platform and to trim the fastq sequence file according to base quality. The software supports SE(single end), PE(pair end) sequencing data, multi-threads, compressed fastq files by gzip or bzip2 and Phred-33 and Phred-64 format converting to each other.

# 2. Install
I recommand you install this software with conda
```
conda install trimmomatic -c bioconda
```

# 3. Quick Start
Trimmomatic has a variety of options to trim your reads as follow.  
```
Usage:
    PE [-version] [-threads <threads>] [-phred33|-phred64] [-trimlog <trimLogFile>] [-summary <statsSummaryFile>] [-quiet] [-validatePairs] [-basein <inputBase> | <inputFile1> <inputFile2>] [-baseout <outputBase> | <outputFile1P> <outputFile1U> <outputFile2P> <outputFile2U>] <trimmer1>...
or:
    SE [-version] [-threads <threads>] [-phred33|-phred64] [-trimlog <trimLogFile>] [-summary <statsSummaryFile>] [-quiet] <inputFile> <outputFile> <trimmer1>...
or:
    -version     
```
And if your sequence data is PE

