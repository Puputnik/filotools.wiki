# filotools -h

prints filotools available commands
```
 WELCOME TO FILOTOOLS!

	command list:

	stats		creates .stats file from filtered sam/bam files	doc:YES	config:NO
	readl		calculates read counts for each readlength bin (1bp) from aligments (bam/stat files) or .fastq files
	motif		extracts 5' 4-mer motifs  
	countmotif	calculates 4-mer motif counts for each of the 256 motifs
	corrmotif	still have to make the parser for the config, add the list of motifs
	dutyplot	recreate MinKNOW-like duty time plots from  pore_activity_*.csv files
	mergefastq	Merge fastq files, creating a log with a list of the files used for merging
	bothbar		Create .ids files based on single/double barcoding status
	mod_dem		demultiplex mod_mappings.bam files based on bam/stats files, or read_id files. generate per_read modification files
	ichor		Automatization of ichorCNA pipeline
	subsetter	Subset bams based on an ordered list of reads
```

# filotools stats

```
creates .stats file from filtered sam/bam files
	   usage: filotools stats [options] <input_bams> [other options]
	   can also glob, example:
	   filotool stats *.bam 
options:
           -o: specify output folder [default = input_path/STATS]


config file is ignored

-O: force output folder as stats_path from config file (for bam/stats)

```
