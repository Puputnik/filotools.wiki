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

# filotools readl


```
calculates read counts for each readlength bin (1bp) from aligments (.stat files) or .fastq files
	   usage: filotools readl [options] <input_file(s)> 
	   can also glob, example:
	   filotool readl *.bam 
options:
		-o: specify output folder [default = fastq_path/READL_RAW for fastq/fastq.gz input files, stats_path/READLENGTH_COUNTS for bam/stats input files]
		-t: [INT] number of threads for multiprocessing (default: 4)
		-s: [CHAR] folder that contains .idf files for subsetting 

		filtering options (only for bam/stats)
		-l: [CHAR] specify chr_list files (default: config)
		-q: [INT] specify minimum mapping quality (default: 20)
		-H: don't filter out hard clipped reads
		-S: don't filter out soft clipped reads

Config file is used by default for:

chr_list

-O: force output folder as readl_path (for bam/stats) and raw_readl_path (for fastq/fastq.gz)
-I: force input  folder as stats_path (for bam/stats) and fastq_path (for fastq/fastq.gz)
-C: combination of -O and -I
```

# filotools motif


```
extracts 5' 4-mer motifs
	   usage: filotools motif [options] <input_file(s)> 
	   can also glob, example:
	   filotool motif *.bam 
options:
		-r: [CHAR] specify reference genome 
		-o: specify output folder [ default = <stats_input_folder>/MOTIF ]
		-t: [INT] number of threads for multiprocessing (default: 4)

Config file is used by default for:

reference

-O: force output folder as motif_path 
-I: force input  folder as stats_path 
-C: combination of -O and -I
```

