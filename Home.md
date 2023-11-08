## PVseek: a lightweight cross-platform plant viral diagnostic pipeline for high throughput sequencing data

Welcome to the PVseek wiki!  Here you will learn to install dependencies, set up databases, run the pipeline, and understand outputs.


## Table of Contents
1. [System Requirements](#system-requirements)
2. [Dependencies](#dependencies)
3. [Databases](#databases)
4. [Configuration](#configuration)
5. [Run PVseek](#run-pvseek )
6. [Test installation](#test-installation)
7. [Output](#output)
8. [Detailed output description](#detailed-output-description)
9. [Frequently asked questions](#faq)

## System Requirements
PVseek can be run on a regular computer with more than 16 GB RAM. High speed CPU and multiple cores can speed up the process.  
Linux and Mac OS are the default operating system for PVseek. Windows users need the PVseek Docker image. 

## Dependencies
**We have a script (scripts/installTools.sh) to install all tools on an Ubuntu system**. The sudo user (having root privileges) is required for the installation. For other Linux or Mac systems, please install required libraries and comment these libraries in installTools.sh, then run

```
sudo bash /path/to/PVseek/scripts/installTools.sh /path/to/software
```

**Our PVseek Docker image** is on [Docker hub](https://hub.docker.com/r/healthyplant/pvseek). You can pull it to avoid manually installing software.
```
docker pull healthyplant/pvseek
```

#### General tools
* Python3 is required for PVseek. Python packages can be installed using pip
```shell
pip install biopython==1.79
pip install pandas==1.3.5
pip install pysam==0.20.0
pip install matplotlib==3.5.2
pip install Cython
```

* [Snakemake](https://snakemake.readthedocs.io/en/stable/)
 is a text-based workflow system. It is a tool to create reproducible and scalable data analyses. 
You can install the latest version of snakemake through its [Github page](https://snakemake.readthedocs.io/en/stable/). The snakemake version must be higher than v5.13. 
```shell
$ git clone https://github.com/snakemake/snakemake.git
$ cd snakemake
$ python setup.py install
$ snakemake -v
```

#### QC tools
* [Fastp](https://github.com/OpenGene/fastp)
 is an ultrafast one-pass FASTQ data preprocessing, quality control, and deduplication tool
```shell
cd /path/to/software
wget http://opengene.org/fastp/fastp
chmod a+x ./fastp
ln -s /path/to/software/fastp ~/bin
```

#### Mapping tools
* [BWA](https://github.com/lh3/bwa)
 is a software package for mapping sequences against a reference genome. It's used for RNA-seq mapping in PVseek.
```shell
cd /path/to/software
git clone https://github.com/lh3/bwa.git
cd bwa 
make
sudo ln -s /path/to/software/bwa/bwa ~/bin/bwa
```

* [Bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml)
 is an ultrafast and memory-efficient tool for aligning sequencing reads to reference sequences. It's used for RNA-seq mapping in PVseek.
```shell
cd /path/to/software
wget https://sourceforge.net/projects/bowtie-bio/files/bowtie2/2.4.2/bowtie2-2.4.2-sra-linux-x86_64.zip
unzip bowtie2-2.4.2-sra-linux-x86_64.zip
mv bowtie2-2.4.2-sra-linux-x86_64 bowtie2-2.4.2
ln -s /path/to/software/bowtie2-2.4.2/bowtie2* ~/bin/.
```

* [Bowtie](https://bowtie-bio.sourceforge.net/index.shtml)
 is an ultrafast, memory-efficient short read aligner.  It's used for small RNA-seq mapping in PVseek.
```shell
cd /path/to/software
wget https://github.com/BenLangmead/bowtie/releases/download/v1.3.1/bowtie-1.3.1-linux-x86_64.zip
unzip bowtie-1.3.1-linux-x86_64.zip
mv bowtie-1.3.1-linux-x86_64 bowtie-1.3.1
ln -s /path/to/software/bowtie-1.3.1/bowtie* ~/bin/.
```

* [Minimap2](https://github.com/lh3/minimap2) 
  is a versatile sequence alignment program that aligns DNA or mRNA sequences against a large reference database. It's used for Oxford Nanopore reads mapping in PVseek.
```shell
cd /path/to/software  
wget https://github.com/lh3/minimap2/releases/download/v2.26/minimap2-2.26_x64-linux.tar.bz2
tar -xvjf minimap2-2.26_x64-linux.tar.bz2
mv minimap2-2.26_x64-linux minimap2-2.26
sudo ln -s /path/to/software/minimap2-2.26/minimap2 ~/bin/.
```

#### Other tools
* [BCFtools](https://github.com/samtools/bcftools)
 is a set of utilities for variant calling and manipulating VCFs and BCFs.
```shell
cd /path/to/software
wget https://github.com/samtools/bcftools/releases/download/1.16/bcftools-1.16.tar.bz2
tar -xvjf bcftools-1.16.tar.bz2
cd bcftools-1.16
autoheader 
autoconf -Wno-syntax 
./configure --prefix=/path/to/software/bcftools1.16
make 
make install
cd ..
ln -s /path/to/software/bcftools1.16/bin/bcftools ~/bin/bcftools
rm -rf bcftools-1.16
```

* [Samtools](https://github.com/samtools/samtools)
 is a set of utilities for handling SAM, BAM, CRAM files.
```shell
cd /path/to/software
wget https://github.com/samtools/samtools/releases/download/1.16.1/samtools-1.16.1.tar.bz2
tar -xvjf samtools-1.16.1.tar.bz2
cd samtools-1.16.1
autoheader 
autoconf -Wno-syntax 
./configure --prefix=/path/to/software/samtools1.16.1
make 
make install
cd ..
ln -s /path/to/software/samtools1.16.1/bin/samtools ~/bin/samtools
rm -rf samtools-1.16.1
```

* [Bedtools](https://bedtools.readthedocs.io/en/latest/)
 is a fast, flexible toolset for genome arithmetic.
```shell
cd /path/to/software
mkdir bedtools2
cd bedtools2
wget https://github.com/arq5x/bedtools2/releases/download/v2.30.0/bedtools.static.binary
mv bedtools.static.binary bedtools
chmod a+x bedtools
cd ..
ln -s /path/to/software/bedtools2/bedtools ~/bin/bedtools
```

* [Seqtk](https://github.com/lh3/seqtk)
 is a fast and lightweight tool for processing sequences in the FASTA or FASTQ format.
```shell
cd /path/to/software
git clone https://github.com/lh3/seqtk.git
cd seqtk
make
ln -s /path/to/software/seqtk/seqtk ~/bin/seqtk
```

## Databases
* **Plant viruses** and their reference sequence ids are collected from [Virus-Host DB](https://www.genome.jp/virushostdb/) and [ICTV Virus Metadata Resource (VMR)](https://ictv.global/vmr). The reference sequences and similar sequences in a taxon (identity <=0.95%) from NCBI are put together for the PVseek plant virus database, which includes three files: a fasta format sequence file (plantvirus_genome.fasta), a tab delimited sequence taxonomy information file (plantvirus.gb_taxon.txt), and a tab delimited sequence information file (plantvirus.info.txt). They are in the PVseek/db folder. 
The database can be setup in config.yaml.
```
virusDb: /path/to/PVseek/db/plantvirus_genome.fasta 
virusTaxon: /path/to/PVseek/db/plantvirus.gb_taxon.txt
viralRefInfo: /path/to/PVseek/db/plantvirus.info.txt 
```
* **Custom databases** can be made by users who are interested in one or a few plants, such as grasses, potato, wheat etc. Users can collect the virus taxonomy and its reference sequence(s) from [NCBI Taxonomy Broswer](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi) and then make three files (Unix format): 
  1. a fasta format sequence file (ex. myseq.fasta)
  2. a tab delimited sequence taxonomy information file (ex. myseq.gb_taxon.txt), which has three columns: sequence accessions, Taxonomy ID, and full lineage.
  3. a tab delimited sequence information file (ex. myseq.info.txt), which has three columns: sequence accesions, length, and description.

**If a virus is missed in PVseek plant virus database, please follow the above steps to add it in. We have a example in the section "Viral genome sequences are missed in the database" in [PVseek_tutorial](https://github.com/healthyPlant/PVseek/blob/main/test/PVseek_tutor.ipynb). After the database is updated, please remove all index files (\*.ebwt, \*.bt2, \*.bwt, \*.mmi) in path/to/PVseek/db before running. The program can make new index files. Otherwise, the old database will be used.** 

Here are commands for preparing a large amount of sequences. High computational resources are required.
1. remove high similar sequences from Fasta file using [CD-Hit](https://sites.google.com/view/cd-hit)
```
cd-hit-est -i myseq0.fasta -o myseq.fasta -c 0.95 -T 4 -M 5000
```
2. make a taxonomy information file, which require [Parallel](https://www.gnu.org/software/parallel/), [Kaiju](https://kaiju.binf.ku.dk/) and [NCBI taxonomy database](https://ftp.ncbi.nlm.nih.gov/pub/taxonomy/)
```
grep ">" myseq.fasta | cut -d " " -f 1 | sed 's/>//g' > id.txt
parallel -k --pipepart -a /path/to/ncbi/taxonomy/nucl_gb.accession2taxid --block 100M fgrep -F -f id.txt | cut -f 2,3 > taxonId.txt
awk -v FS='\t' -v OFS='\t'  '{print "C",$1,$2}'  taxonId.txt > kaiju.out 
kaiju-addTaxonNames -t /path/to/ncbi/taxonomy/nodes.dmp -n /path/to/ncbi/taxonomy/names.dmp -i kaiju.out -o gb_taxon1.txt -p
cut -f 2- gb_taxon1.txt > myseq.gb_taxon.txt
rm -f id.txt
rm -f taxonId.txt
rm -f gb_taxon1.txt
rm -f kaiju.out
```
3. make a sequence information file
```
python /path/to/PVseek/scripts/getSeqInfo.py -i myseq.fasta -o myseq.info.txt
```

After you have your own PVseek database, please edit values in config.yaml
```
virusDb: /path/to/mydb/myseq.fasta
virusTaxon: /path/to/mydb/myseq.gb_taxon.txt
viralRefInfo: /path/to/mydb/myseq.info.txt 
``` 

* **Bad annotated viral sequences**
 could be host sequences and show in the negative sample result. Users can put these accesions in the file /PVseek/db/unwantedSeqId.txt for PVseek to filter them. Some citrus exocortis viroid accesions are in the file now. 


## Configuration
To run the snakemake pipeline, the user need to modify the config file config.yaml containing information on parameters for the analysis in yaml-format.  For the different platforms (Illumina_pe, Illumina_se, HiPlex/Amplicon, Illumina_sRNA, and Nanopore), their config files are in the PVseek folder. The user needs to modify it befroe running. Here is a config example for Illumina single reads. Please keep the key and change the value after ":" according to the needs.

```
#platform options: 'Illumina_se' is for single read sequencing;'Illumina_pe' is for paired-end read sequencing; 'Illumina_sRNA' is for small RNA sequcing; 'HiPlex' is for amplicon/HiPlex/Multiplex sequencing; 'Nanopore' is for Oxford Nanopore sequencing  
platform: 'Illumina_se' 

#seq_type options: 'se' is for single-end, 'pe' is for paired-end 
seq_type: 'se' 

#read strand1 and strand2 in the sequencing file name. They could be '1' and '2' for NCBI SRA format
strand1: ''  #'' for single-end file name without R1, 'R1' for single-end or paired-end file name end with R1 or R1_001
strand2: 'R2'  #for pair-end file end with R2 or R2_001, keep it even for single-end

#the sequencing file suffix, can be 'fq.gz', but must be gz file
input_format: 'fastq.gz' 

#how many threads used in mapping
number_of_threads: 16

#PVseek filters the mapping results based on two thresholds: the number of reads mappred to the virus (readNumThd) and the percentage of virus genome covered by the reads (genomeCovThd)
#please set up the appropriate read number threshold (readNumThd) and virus genome coverage threshold (genomeCovThd) according to your positive controls and negative controls. Please be aware that the lower the threshold, the more false positives.
readNumThd: 100 #minimu read number (100) for a virus to be selected
genomeCovThd: 0.20 #minimum genome coverage (20%) for a virus to be selected

#the trimming tool fastp parameters
fastp_se_param: "--length_required 30 --cut_right --cut_window_size 4 --cut_mean_quality 20" #use Trimmomatic sliding window method for single reads
#fastp parameters for other platforms, please do not remove them
fastp_pe_param: "--length_required 30 --cut_right --cut_window_size 4 --cut_mean_quality 20" #use Trimmomatic sliding window method for paired-end reads
fastp_srna_param: "--length_required 15 --length_limit 40 --trim_poly_x --poly_x_min_len 5"  #for small RNA reads
fastp_hiplex_param: "--length_required 100 --cut_right --cut_window_size 4 --cut_mean_quality 20" #for HiPlex/Amplicon reads
fastp_nanopore_param: "--average_qual 9 --length_required 200 --trim_front1 10 --disable_quality_filtering" #for Nanopore reads

#mapping tools. 'bwa' and 'bowtie2' are for Illumina paired-end or single read, and HiPlex; 'bowtie' is for small RNA read; 'minimap2' is for Nanopore
mappingTool: bwa

#mapping tool parmeters, please do not delete them even you do not use them
bwa_param: " -B 4 "  #default bwa setting #" -k 12 -A 1 -B 3 -O 1 -E 1 " #bwa loose mapping; 
bowtie_param: "-n 1 -k 1 -M 100 --best --strata"
bowtie2_param: "--very-sensitive-local -k 1 --score-min L,20,1.0" #bowtie2 sensitive mapping
minimap2_param: "-L --secondary=no -ax map-ont"

#virus coverage graph
#if enabled with "yes", coverage graph will be plotted and consensus sequences will be generated
coverage: "no"  #"yes" 

#databases, please change them to the right file
virusDb: /path/to/PVseek/db/plantvirus_genome.fasta 
virusTaxon: /path/to/PVseek/db/plantvirus.gb_taxon.txt 
viralRefInfo: /path/to/PVseek/db/plantvirus.info.txt  
badSeqIds: /path/to/PVseek/db/unwantedSeqId.txt 

#gobal variables, please do not change
fastqDir: ""
workDir: ""
samples: ""

run_info:
  raw: raw                                #raw fastq file directoy
  log: logs                               #log files diretory
  trim: trimmed                           #trimmed directory
  map: mapping                            #mapping reads directory   
  report: report                          #report directory    

```

## Run PVseek

Download PVseek from github
```shell
cd [software_dir]
git clone https://github.com/healthyPlant/PVseek.git
```

The fastq files need to follow one of the following specific naming conventions:

For single-end reads:
```
sampleName_R1_001.fastq.gz #Illumina default output
sampleName_R1.fastq.gz
sampleName_1.fastq.gz
sampleName.fastq.gz
sampleName.fq.gz
```

For paired-end reads:
```
sampleName_R1_001.fastq.gz, sampleName_R2_001.fastq.gz #Illumina default output
sampleName_R1.fastq.gz, sampleName_R2.fastq.gz
sampleName_1.fastq.gz, sampleName_2.fastq.gz #NCBI SRA format
sampleName_R1.fq.gz, sampleName_R2.fq.gz
sampleName_1.fq.gz, sampleName_2.fq.gz
```
**Important: Please do not include any "_R1", "_R2", "_1", "_2", ".", "_S1" or other "_S#" in the sampleName. if they are part of the sampleName, please replace underscore ("\_") using dash ("-").**

**Important: Please do not mix paired-end and single-end files in the same fastq folder.**

After setting all necessary key/values in the config file, you can run PVseek using the following command.
```shell
snakemake  --configfile /path/to/myfolder/config.yaml -s /path/to/PhytoPipe/Snakefile --config workDir=/path/to/output/folder fastqDir=/path/to/input/fastq/folder --cores [number of cores ex. 16]
```
**Important:** For workDir and fastqDir paths, full paths must be used. Only fastq/fq.gz files are accepted.


## Test installation
[The VIROMOCKchallenge datasets](https://gitlab.com/ilvo/VIROMOCKchallenge) can be used to test PVseek. The full datasets can be downloaded from [DRYAD](https://datadryad.org/stash/dataset/doi:10.5061/dryad.0zpc866z8). The Dataset8 in the folder /path/to/software/PVseek/test/data can be used for quick test installation.

Before running the command, Please change the database file paths to the user's local PVseek directory in the config file "config_pe.yaml" in the PVseek folder. The other values can be kept.
```
#databases
virusDb: /path/to/PVseek/db/plantvirus_genome.fasta 
virusTaxon: /path/to/PVseek/db/plantvirus.gb_taxon.txt 
viralRefInfo: /path/to/PVseek/db/plantvirus.info.txt  
badSeqIds: /path/to/PVseek/db/unwantedSeqId.txt
```

Then run the following command using the previously edited config_pe.yaml.
```shell
snakemake  --configfile /path/to/PVseek/config_pe.yaml -s /path/to/PVseek/Snakefile --config workDir=/path/to/test fastqDir=/path/to/PVseek/test/data --cores 8 
# The result is in the folder /path/to/test. The report file is in the folder /path/to/test/report.
```

The report files are in the test/report folder. 

## Output

The pipeline will create a folder-structure containing results from each part of the analysis in the given workDir.

### workDir/  
- raw/
  - fastq files or soft links for fastq files
- trimmed/
  - fastp result for each sequence file: sequence QC report (sample.fastp.html and sample.fastp.json) and trimmed sequences (sample.trimmed.fastq.gz)
- mapping/
  - Output from mapping reads to a viral genome database. The bam file (sample.bam), coverage for each reference sequence (sample.coverage.txt), mapped read to each reference sequence (sample.mappedRead.txt), unfiltered mapping summary for each sample (sample.mappedRef.full.txt), filtered mapping summary (sample.mappedRef.filtered.txt), and coverage graphs are in the subfolder coverage if the key 'coverage' is enabled ("yes") in config.yaml. 
- report/
  - report files: filtered result file report.txt and unfiltered result file report.unfiltered.txt 
  - read qc file: qcReadNumber.txt
- logs/ 
  - Individual log files for each tool

## Detailed output description

### qcReadNumber.txt 
This file contains read QC before and after trimming. The fields in the file are:
```
    1. Sample
    2. RawReads 
    3. RawYield(Mbases) 
    4. RawQ20Rate
    5. RawQ30Rate
    6. RawAverageLength
    7. TrimmedReads
    8. TrimmedYield(Mbases)
    9. TrimmedQ20Rate
    10. TrimmedQ30Rate
    11. TrimmedAverageLength
    12. PercentReadAfterTrim
```
### report.txt
This file contains filtered mapping results.
```
    1. Sample
    2. TaxonId: the virus taxonomy ID from NCBI
    3. ReadInTaxon: total mapped read number for different sequences of a virus taxon
    4. Reference: reference accession in NCBI
    5. RefCoverage: the ratio of reference sequence covered by reads (0 - 1.0)
    6. Virus: virus species name
    7. TaxonPath: virus taxonomy full lineage
    8. RefDescription: reference sequence annotation
```
### report.unfiltered.txt
This file contains unfiltered mapping result. If you think some viruses are missing in report.txt, they could be filtered. You could find them in this file and adjust your filters (readNumThd and genomeCovThd) in config.yaml.

## <a name="faq"></a> Frequently asked questions (FAQs)

1. [How to map reads to a viral reference?](#map)
2. [How to filter viruses?](#filter)
3. [How to evaluate primers used in HiPlex?](#primer)
4. [Could PVseek detect novel viruses?](#novel)

#### <a name="map"></a>1. How to map reads to a viral reference?
PVseek maps reads to a viral reference database using different mapping tools for different sequencing platforms. The bash script mapReadToRef.sh in the scripts folder can be used to map a sample reads to a virus reference, draw a coverage graph and generate a consensus sequence.  
Here is the command, 
```
bash /path/to/PVseek/scripts/mapReadToRef.sh [script directory] [sample name] [reference accession] [viral reference fasta file] [mapping tool] [read1] [read2]
```
"script directory" is /path/to/PVseek/scripts.  
"sample name" and "reference accession" is from the PVseek report. The accession must be in "viral reference fasta file" (virusDb in config.yaml)  
"mapping tool" options are bwa, bowtie, bowtie2, minimap2.  
"read1" is the path to read1 file.  
"read2" is the path to read1 file. It's optional if a only single read file is available.  

This script is integrated in the pipeline. If you enable coverage ("coverage: yes") in config.yaml,  viral gneome coverage graphs will be generated in /workDir/mapping/coverage folder.

#### <a name="filter"></a>2. How to filter viruses?
It's hard to setup a general threshold for PVseek since virus titer, sequencing platform, and sequencing quality etc. all impact the result. PVseek uses two thresholds to filter mapping results: minimum mapped read number for a virus (readNumThd) and the virus genome covered by the reads (genomeCovThd).
The recommended thresholds for different platfroms are

|platform|readNumThd|genomeCovThd|
|:----------------:|:--------:|:----------:|
| paired-end/single|50|0.20|
| small RNA|10|0.10|
| HiPlex|1000|0|
| Nanopore|10|0.3|

Please setup appropriate values in config.yaml according to your positive and negative controls.

#### <a name="primer"></a>3. How to evaluate primers used in HiPlex?
PVseek has scripts to draw graphs to view amplicon coverages and to generate data tables (the average depth of the middle 20 positions is used to represent each amplicon's depth).   
If your primer sequences are in a tab delimited file, two columns: primer name and sequence (the primer is named by "virus Acronym_F#" for the forward primer (ex. AHVd_F1) and "virus Acronym_R#" for the reverse primer (ex. AHVd_R1), forward and reverse primers must in the same order in the file), then you can convert them to fasta format files by running the following command  
```
python /path/to/PVseek/scripts/createPrimerFiles.py -i [tab primer file] -o [output folder]
```

After you have primer files, you can evaluate primers following the below steps.  

  
First, find primer positions in a reference using bwa and bedtools by running
```
python /path/to/PVseek/scripts/mapPrimer2Ref.py -n REFERENCE_ACCESSION -d DATABASE -f  FORWARD_PRIMER_FILE -r REVERSE_PRIMER_FILE -o OUTPUT_FOLDER
```
REFERENCE_ACCESSION is from the PVseek report, ex. NC_003463.1.  
DATABASE is the "virusDb" value in config.yaml. It's the reference sequence file for HiPlex.  
FORWARD_PRIMER_FILE is a fasta format file forward primers for a virus.  
REVERSE_PRIMER_FILE is a fasta format file reverse primers for a virus.  
The output are bed files for primer positions: REFERENCE_ACCESSION.primer_name_F.bed and REFERENCE_ACCESSION.primer_name_R.bed  
Our Pomes HiPlex primer files are in the folder /path/to/PVseek/db/HiPlex_primers.    

Second, draw amplicons coverage, align primers to a reference, and output depths of each amplicons by running 
```
python /path/to/PVseek/scripts/plotAmplicons.py -a SAMPLE_NAME -n REFERENCE_ACCESSION -d DATABASE -s READS -f FORWARD_PRIMER_BED_FILE -r REVERSE_PRIMER_BED_FILE -o OUTPUT_FOLDER
```
SAMPLE_NAME and REFERENCE_ACCESSION are from the PVseek report.  
DATABASE is the reference sequence file for HiPlex.  
FORWARD_PRIMER_BED_FILE and REVERSE_PRIMER_BED_FILE are bed files from first step.  
READS is the trimmed read file.  
The outputs are SAMPLE_NAME.virus.REFERENCE_NAME.amplicon.png and SAMPLE_NAME.virus.REFERENCE_NAME.ampDepth.txt.  

The above command is just for a sample. To draw all samples amplicon graphs, please prepare VIRALINFORFILE then run batchPlotAmplicons.py.  
VIRALINFORFILE has 6 tab delimited columns:  
1. Name (ex. Apple dimple fruit viroid)  
2. Acronym (ex. ADFVd)  
3. TaxonId (ex. 73494)  
4. Reference (ex. NC_003463.1)  
5. ForwardPrimerFile (ex. ADFVd_primer_F.fa)  
6. ReversePrimerFile (ex. ADFVd_primer_R.fa)   

Primer file names must be Acronym_primer_F.fa and Acronym_primer_R.fa, and are in the same folder.  
TaxonId and Reference are from the PVseek result.  
Our Pome HiPlex VIRALINFORFILE is /path/to/PVseek/db/Pomes_HiPlex_viruses.txt.  

Here is the batch command  
```
python /path/to/PVseek/scripts/batchPlotAmplicons.py -w WORKDIR -v VIRALINFORFILE -d DATABASE -s SCRIPT -p PRIMERFOLDER -j JOB -o OUTPUT_FOLDER
```
WORKDIR is the working directory used for PVseek.  
VIRALINFORFILE is a relationship table between a virus and its primers.  
DATABASE is the reference sequence file for HiPlex.  
SCRIPT is /path/to/PVseek/scripts.  
PRIMERFOLDER has all fasta format primer files.  
JOB is the number of parallel jobs to run at the same time, ex. 8  

After all amplicon.png and ampDepth.txt files are generated. The virus amplicon depth can be summarized using catAmpDepth.sh.  
```
bash /path/to/PVseek/scripts/catAmpDepth.sh [primer name file] [amplicon graph folder] [project name] [PVseek workDir]
```
"primer name file" has a virus acronym for a primer per line, ex. ADFVd. Our Pome HiPlex primer name file is /path/to/PVseek/db/Pomes_HiPlex_virus_primerName.txt.  
"amplicon graph folder" has single virus amplicon depth (*.ampDepth.txt), it is the second step OUTPUT_FOLDER.  
"project name" is an output prefix.  
"PVseek work dir" is the PVseek output folder. It has report/report.txt.  

The output are project.virus.ampDepth.txt files for each targeted virus. They show which amplicon has a good depth in all samples for a virus.

#### <a name="novel"></a>4. Could PVseek detect novel viruses? 
The PVseek pipeline can't detect novel viruses. Please use assembly based method for novel virus detection, for example [PhytoPipe](https://github.com/healthyPlant/PhytoPipe). 
