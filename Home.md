# Welcome to the annotate_my_genomes wiki!
  
  The pipeline is designed for:
  
- Use as input GTF file coming from StringTie using long/hybrid sequencing reads settings (for documentation, please see http://ccb.jhu.edu/software/stringtie/ and the documentation in this repository).
- Conciliate current gene annotation from an organism with this GTF and expand this annotation by annotating novel transcripts with GAWN (Genome Annotation Without Nightmares, please see https://github.com/enormandeau/gawn). A concilliated GTF file is generated with annotated gene names and corresponding StringTie assembled transfrags (transcripts). As example:
```
gene_id "YF5"; transcript_id "STRG.40.1" ---> 40 = assembled transfrag; 1 = isoform number.
```
- The resulting GTF file will be validated by using several tools such as AGAT: Another Gff Analysis Toolkit (https://github.com/NBISweden/AGAT), and gff utilities (http://ccb.jhu.edu/software/stringtie/gff.shtml). 
- Perform gene prediction on reconstructed transcripts with Augustus software. Please see (http://augustus.gobics.de/)
- Assess coding potential of each assembled transcript with FEELnc tool (https://github.com/tderrien/FEELnc).
- Assign to each transcripts and genes gene ontology terms (GO) and output formatted tables compatibles with WEGO annotation server: (http://wego.genomics.org.cn/). 
- Complement annotation using UCSC/NCBI annotation, using genome coordinates from UCSC genomes. 

# I) Installation of dependences 
## Mandatory Dependences:

### (1) gcc and g++ compilers, version >= 6 
Ubuntu/linux may come with GCC/G++ compilers <= version 6. To complile augustus gene prediction tool properly, users must upgrade old gcc/g++ compilers by adding a relevant ppa repository, updating and install as follows: 

```
# add repository
sudo apt-get update 
sudo apt-get install build-essential software-properties-common -y
sudo add-apt-repository ppa:ubuntu-toolchain-r/test

# Install gcc and g++
sudo apt-get install gcc-7 g++-7
sudo apt-get install gfortran-7

# Set it up so the symbolic links gcc, g++ point to the newer version:
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-7 60 --slave /usr/bin/g++ g++ /usr/bin/g++-7 
sudo update-alternatives --config gcc

# To check new GCC and G++ versions, do the following: 
g++ --version
gcc --version
```

### (2) Obtaining and installing latest Anaconda (Anaconda3 2020.02)
```
apt-get install libgl1-mesa-glx libegl1-mesa libxrandr2 libxrandr2 libxss1 libxcursor1 libxcomposite1 libasound2 libxi6 libxtst6
wget https://repo.anaconda.com/archive/Anaconda3-2020.02-Linux-x86_64.sh
chmod 755 Anaconda3-2020.02-Linux-x86_64.sh
./Anaconda3-2020.02-Linux-x86_64.sh
```

### (3) Installing parallel library

via Ubuntu/debian repository:
```
sudo apt-get install -y parallel
```
via conda (conda-forge channel):
```
conda install -c conda-forge parallel
```

### (4) Obtaining and installing StringTie (v2.0 release needed)

```
git clone https://github.com/gpertea/stringtie
cd stringtie
make release
sudo cp stringtie /usr/local/bin/
```

### (5) Obtaining and installing gffcompare and gffread

```
# In the same directory, do
git clone https://github.com/gpertea/gclib
git clone https://github.com/gpertea/gffcompare
git clone https://github.com/gpertea/gffread
cd gffcompare  
make release
sudo cp gffcompare trmap /usr/local/bin/
cd ..
cd gffread
make release
sudo cp gffread /usr/local/bin/
cd ..
```

### (6) Installing up-to-date ncbi-blast+ version (>=v2.7.1)
#### If you have ncbi-blast+ version > 2.7.1 is OK, your binaries will work, but GAWN pipeline strongly recommends > v2.7.1+

```
# To remove older ncbi-blast+ binaries from your system 
sudo apt-get remove ncbi-blast+

# Installing ncbi-blast+ version > 2.7
wget https://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/ncbi-blast-2.X.X+-x64-linux.tar.gz
# In example:  wget https://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/ncbi-blast-2.11.0+-x64-linux.tar.gz      # 2021-25-01 version
gunzip ncbi-blast-2.X.X+-x64-linux.tar.gz
tar -xvf ncbi-blast-2.X.X+-x64-linux.tar
cd ncbi-blast-2.X.X+/bin/
sudo cp ./bin/* /usr/local/bin/
```
### (7) Installing GMAP genomic aligner program 
#### (for documentation, please see http://research-pub.gene.com/gmap/)

```
sudo apt-get install gmap
```

### (8) Obtaining and Installing BEDTools
Complete instructions can be found in https://bedtools.readthedocs.io/en/latest/content/installation.html. Users with privileges can accomplish with sudo: 
```
sudo apt-get install bedtools
```

### (9) Installing AGAT: Another Gff Analysis Toolkit (AGAT). Suite of tools to handle gene annotations in any GTF/GFF format.
For more information, please visit: https://github.com/NBISweden/AGAT

The the easiest way can be done via conda:
```
conda install -c bioconda agat
```
Standard install:
```
# debian requirements
sudo apt install libbio-perl-perl libclone-perl libgraph-perl liblwp-useragent-determined-perl libstatistics-r-perl libjson-perl libcarp-clan-perl libsort-naturally-perl libfile-share-perl libfile-sharedir-perl libfile-sharedir-install-perl libexpat1-dev cpanminus bioperl

# Perl requirements
sudo cpanm install XML::Parser::PerlSAX Bio::Perl Clone Graph::Directed LWP::UserAgent Statistics::R JSON Carp Sort::Naturally File::Share File::ShareDir::Install Bio::Tools::GFF module Bio::DB::Fasta Bio::DB::Taxonomy Bio::Ontology::OntologyEngineI Bio::OntologyIO::obo Bio::Seq Bio::SeqIO Bio::Tools::CodonTable --force

# Installing AGAT
git clone https://github.com/NBISweden/AGAT.git # Clone AGAT
cd AGAT                                         # move into AGAT folder
perl Makefile.PL                                # Check all the dependencies*
make                                            # Compile
make test                                       # Test
sudo make install                               # Install
```

### (10) Installing dependences for FEELnc : FlExible Extraction of LncRNA 
#### (for documentation, please see https://github.com/tderrien/FEELnc)

```
## debian requirements
sudo apt-get install libcurl4 libcurl4-openssl-dev -y
sudo apt-get install libxml-dom-xpath-perl

## Perl Requirements: Parallel and BioPerl (with sudo privileges)

sudo perl -MCPAN -e shell
install Parallel::ForkManager
install BioPerl
quit

# Installing KmerInShort 

git clone --recursive https://github.com/rizkg/KmerInShort
cd KmerInShort
mkdir build;  cd build;  cmake ..;  make -j 8
sudo cp KmerInShort /usr/local/bin/

# Installing fasta_ushuffle

git clone git://github.com/agordon/fasta_ushuffle.git
cd fasta_ushuffle
make
sudo cp ushuffle /usr/local/bin/
sudo cp fasta_ushuffle /usr/local/bin/
```

Clone the FEELnc git and install it

```
git clone https://github.com/tderrien/FEELnc.git
cd FEELnc
# Export PERL5LIB and FEELNCPATH variables
export FEELNCPATH=${PWD}
export PERL5LIB=$PERL5LIB:${FEELNCPATH}/lib/ #order is important to avoid &Bio::DB::IndexedBase::_strip_crnl error with bioperl >=v1.7
export PATH=$PATH:${FEELNCPATH}/scripts/
export PATH=$PATH:${FEELNCPATH}/utils/

# for LINUX
#----------
export PATH=$PATH:${FEELNCPATH}/bin/LINUX/
# or
cp ${FEELNCPATH}/bin/LINUX/ ~/bin/
```

### (11) Obtaining and installing up-to-date SAMtools with htslib (version >= 1.9)
(Old samtools version can also work). Users needs to install version up to date of these three packages. Users can first install htslib v1.9 and then samtools with bcftools v1.9, respectively. For downloading these packages, see http://www.htslib.org/download/). The latter can be accomplish by downloading the three packages, decompressing it, and doing the following:
```
# Debian requirement
sudo apt-get install -y libbz2-dev 
# Installation
wget https://github.com/samtools/htslib/releases/download/1.10.2/htslib-1.10.2.tar.bz2
bzip2 -d htslib-1.10.2.tar.bz2
tar -xvf htslib-1.10.2.tar
rm htslib-1.10.2.tar
cd htslib-1.10.2    # and similarly for samtools
sudo ./configure --prefix=/usr/local/bin
sudo make
sudo make install
# this step is only for samtools
sudo cp samtools /usr/local/bin/

# Similarly as htslib, samtools and bcftools can be downloaded as follows:

wget https://github.com/samtools/samtools/releases/download/1.10/samtools-1.10.tar.bz2
wget https://github.com/samtools/bcftools/releases/download/1.10.2/bcftools-1.10.2.tar.bz2
```
And installed as htslib. 
Then in a terminal type
>samtools

to check 1.10 version (using htslib v1.10)


## Optional Dependences (to run all the downstream analysis):

### (1) Obtaining and installing R (>=3.6.0) and associated packages
See https://cloud.r-project.org/ for R installation in linux/ubuntu/windows/(Mac) OS X. R version 3.2.3 comes from default in Ubuntu 16.04 LTS but users with newer Ubuntu distributions must upgrade R. A way to accomplish this can be through conda:

```
conda config --set channel_priority false        # To make conda install the newest version of a package
conda config --prepend channels conda-forge      # adding conda-forge package
conda install r-base=4.0.2                       # for the latest R version, through conda-forge channel (4.0.2)
conda install r-base=3.6.3                       # for an specific R version
```
or via ubuntu packages, removing old R distributions and adding a newer R repository

```
# Removing R from system
sudo apt-get remove r-base-core

# Editing sources.list 
sudo su
echo "deb https://cloud.r-project.org/bin/linux/ubuntu xenial-cran35/" >> /etc/apt/sources.list
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys E084DAB9

# Installing R (version 3.6.3)
sudo apt update; sudo apt install r-base
exit
R
```
will install R version 3.6.3 (2020-02-29) -- "Holding the Windsock"

The following R packages are required for the script usages:
- car >=3.5.0       
- edgeR
- EnhancedVolcano

To install these packages, do the following: 

```
-debian requirements (for R library curl)
sudo apt-get install libcurl4 libcurl4-openssl-dev -y

In R:
R
# car
install.packages("car")

# edgeR and EnhancedVolcano packages can be installed via Bioconductor
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")

BiocManager::install("edgeR")
BiocManager::install("EnhancedVolcano")
```

### (2) Installing Salmon
Salmon is a ultra-fast transcript quantification tool of RNA-seq data. More information about install can be found here: https://salmon.readthedocs.io/en/latest/. This tool can be installed through bioconda as follows:

```
conda config --add channels conda-forge
conda config --add channels bioconda
conda create -n salmon salmon
```
This will install the latest salmon in its own conda environment. The environment can then be activated via:

```
conda activate salmon
```

### (3) Installing prinseq
PRINSEQ. PReprocessing and INformation of SEQuence data can be installed from here: http://prinseq.sourceforge.net/ or through bioconda as follwows:
```
conda install -c bioconda prinseq
```

### (4) Installing seqkit
SeqKit - a cross-platform and ultrafast toolkit for FASTA/Q file manipulation (https://bioinf.shenwei.me/seqkit/) can be installed from repository as follows:
```
wget https://github.com/shenwei356/seqkit/releases/download/v0.12.1/seqkit_linux_386.tar.gz
gunzip seqkit_linux_386.tar.gz
tar -xvf seqkit_linux_386.tar
sudo cp seqkit /usr/local/bin/
```

### (5) Installing rnaQUAST
A software designed for quality evaluation and assessment of de novo transcriptome assemblies. For information, please visit http://cab.spbu.ru/software/rnaquast/ . Install can be resolved via bioconda: 

```
conda install -c bioconda rnaquast
# Testing installation
rnaQUAST.py --test
```

### (6) Obtaining and installing EMBOSS toolkit (Open Source software for molecular biology)
Complete instructions can be found at the webpage: https://ssbio.readthedocs.io/en/latest/instructions/emboss.html. A way to install it can be the following:
```
sudo apt-get install emboss
```
### (7) Obtaining and installing Clustal Omega (DNA/Protein alignment program)
Description can be found at the webpage: http://www.clustal.org/omega/. A way to install it can be the following:
```
sudo apt-get install clustalo
```

# II) Obtaining StringTie GTF file for annotation. 
### As an example, we will provide all steps to obtain suitable GTF file for annotation from different sequencing technologies.  

#### Example 1: Alignment of long sequencing reads using minimap aligner (e.g.: against galGal6 genome from UCSC, using 30 threads). You can use gmap as well. 
```
# Installing minimap2
git clone https://github.com/lh3/minimap2
cd minimap2 && make
sudo cp minimap2 /usr/local/bin/

# Convert PacBio subreads (bam files) to fastq
samtools bam2fq m54027_190807_082031.subreads.bam > reads.fastq

# Download Gallus gallus v6 fasta file (use genome-download program from this repository, located in ./bin folder)
./genome-download galGal6

# Aligning with minimap2, using 15 threads
minimap2 -ax splice galGal6.fa reads.fastq > aln_galGal6.sam -t 15
samtools view -S -b aln_galGal6.sam -@ 15 > aln_galGal6.bam
samtools sort aln_galGal6.bam -@ 15 > aln_galGal6.sorted.bam
samtools index aln_galGal6.sorted.bam -@ 15

# Obtaining GTF (transcripts.gtf) from the above alignment using StringTie (-L: long read settings)
stringtie -p 1 -L -v -a 4 -o transcripts.gtf aln_galGal6.sorted.bam
```

#### Example 2: Short and long read sequencing. If users also sequenced with Illumina, short reads can be aligned by using hisat2 (https://ccb.jhu.edu/software/hisat2/manual.shtml) and merged with minimap alignments as follows:
```
# Install hisat2
wget ftp://ftp.ccb.jhu.edu/pub/infphilo/hisat2/downloads/hisat2-2.0.4-Linux_x86_64.zip
unzip hisat2-2.0.4-Linux_x86_64.zip
sudo cp hisat2-2.0.4/hisat2* /usr/local/bin/

# build hisat2 index with 15 threads
hisat2-build galGal6.fa -p 15 ./galGal6

# align short illumina reads agains galGal6 genome from USCS, using 15 threads
hisat2 -x ./galGal6 -p 15 -1 41-A3_S1_R1_001.fastq.gz -2 41-A3_S1_R2_001.fastq.gz | samtools view -bS - > 41.bam

# merge with PacBio alignments (aln_galGal6.bam) with illumina alignments (41.bam), using 15 threads:
samtools merge PacBio_Illumina_merged.bam aln_galGal6.bam 41.bam -@ 15 -f

# Sort and Index, using 15 threads
samtools sort -o PacBio_Illumina_merged.sorted.bam PacBio_Illumina_merged.bam -@ 15
samtools index PacBio_Illumina_merged.sorted.bam

# Obtaining GTF (transcripts.gtf) from the above alignment using StringTie
stringtie -p 1 -v -a 4 -o transcripts.gtf PacBio_Illumina_merged.sorted.bam

# If the above fails, users can increase -j and -c parameters (useful for large BAM file processing)
stringtie -p 1 -j 2 -c 2 -v -a 4 -o transcripts.gtf PacBio_Illumina_merged.sorted.bam
```

# III) Usage examples

#### To download reference genome sequences (UCSC), use genome-download program from this repository. To check UCSC genome names, please visit: https://genome.ucsc.edu/cgi-bin/hgGateway

(Optional) Edit NCPUS value in gawn_config.sh file in "genome_1" folder. Default is 10

- For mouse assembly using "target.gtf" in genome_1 folder, using 15 threads for cpu processing:
```
./genome-download mm10
./annotate-my-genomes target.gtf mm10.gtf mm10.fa 15
```
- For rabbit assembly using "target.gtf" in genome_1 folder, using 15 threads for cpu processing:
```
./genome-download oryCun2
./annotate-my-genomes target.gtf oryCun2.gtf oryCun2.fa 15
```
## Adding NCBI annotations
Users can add annotations from NCBI by using the three outputs from ./genome-download program by using ./add-ncbi-annotation. 
As example, the pipeline will work as follows (chicken assembly, inside test folder):
```
# Downloading galGal6 genome and correspondent UCSC/NCBI GTF annotations
./genome-download galGal6

# Running the pipeline on StringTie.gtf, using NCBI GTF (galGal6_ncbiRefSeq.gtf), UCSC GTF (galGal6.gtf), genome (galGal6.fa) and 15 threads for processing:
./add-ncbi-annotation StringTie.gtf galGal6_ncbiRefSeq.gtf galGal6.gtf galGal6.fa 15
```
final_annotated.gtf (located in output_files_NCBI) will contained the merged NCBI-updated annotation (in UCSC coordinates)

##  Overlap NCBI annotations to IsoSeq transcripts
- IsoSeq protocol is a very-well established computational framwork to obtain high-quality assembled transcripts from PacBio IsoSeq chemistry as depicted here: https://github.com/PacificBiosciences/IsoSeq
- A suitable protocol to obtain polished transcripts from PacBio raw reads can be found here: https://github.com/PacificBiosciences/IsoSeq_SA3nUP/wiki/Tutorial:-Installing-and-Running-Iso-Seq-3-using-Conda
- To install all dependences and anaCogent5.2 enviroment, follow these instructions:
https://github.com/PacificBiosciences/IsoSeq_SA3nUP/wiki/Tutorial:-Installing-and-Running-Iso-Seq-3-using-Conda#installing-isoseq-using-anaconda

As example, we will obtain high-quality IsoSeq transcripts (polished.hq.fasta) from "subreads.bam" PacBio IsoSeq raw reads, as follows: 
```
# Activate conda enviroment
conda activate anaCogent5.2

# Consensus sequences from IsoSeq raw reads using 15 threads
ccs subreads.bam ccs.bam --noPolish --minPasses 1 -j 15

# bam to fastq conversion of ccs reads
samtools bam2fq ccs.bam > ccs.fastq

# Cluster and Polishing ccs reads to obtain high-quality transcripts
isoseq3 cluster ccs.bam unpolished.bam -j 15
isoseq3 polish unpolished.transcriptset.xml subreads.bam polished.bam -j 15
mkdir final_sequences
cp polished.hq.fasta.gz polished.lq.fasta.gz polished.hq.fastq.gz polished.lq.fastq.gz ./final_sequences/

# Decompress polished.hq.fasta.gz to downstream applications
gunzip polished.hq.fasta.gz
```

Users can overlap IsoSeq transcripts (polished.hq.fasta) or consensus sequences (ccs.fastq) reads with gene annotation from NCBI by using the three outputs from ./genome-download program by using ./annotate-IsoSeq. 
As example, the pipeline will work as with ccs.fastq reads (chicken assembly, inside genome_1 folder):
```
# Downloading galGal6 genome and correspondent UCSC/NCBI GTF annotations
./genome-download galGal6

# Running the pipeline on polished.hq.fasta, using NCBI GTF (galGal6_ncbiRefSeq.gtf), UCSC GTF (galGal6.gtf), genome (galGal6.fa) and 15 threads for processing:
./annotate-IsoSeq ccs.fastq galGal6_ncbiRefSeq.gtf galGal6.gtf galGal6.fa 15
```
final_annotated.gtf (located in output_files_IsoSeq) will contained the merged NCBI-updated annotation (in UCSC coordinates)


# IV) Downstream analysis using outputs:

### (1) Gene quantification procedure examples using output GTF file (final_annotated.gtf):
- Install HTSeq-count: (please see https://htseq.readthedocs.io/en/release_0.11.1/index.html)
```
sudo apt-get install build-essential python2.7-dev python-numpy python-matplotlib python-pysam python-htseq
```

- Gene-level quantification using "final_annotated.gtf" GTF file
```
htseq-count --stranded=no --format bam condition1.bam condition2.bam final_annotated.gtf > gene_counts
```
To obtain a suitable count table for R, do
```
tac gene_counts | sed "1,5{d}" | tac > count_table
```
### (2) Transcriptome metrics

To accomplish all of these examples, users will need final_annotated.gtf file (output from this pipeline) and the reference genome in fasta format. Obtaining list of genes and matched transcripts (genes-and-transcripts.tab) from final_annotated.gtf
``` 
perl -lne 'print "@m" if @m=(/((?:transcript_id|gene_id)\s+\S+)/g);' final_annotated.gtf > final_annotated.tab
sed -i 's/transcript_id //g' final_annotated.tab
sed -i 's/;/\t/g' final_annotated.tab
sed -i 's/gene_id//g' final_annotated.tab
sed -i 's/"//g' final_annotated.tab
awk '!a[$0]++' final_annotated.tab > genes_and_transcripts.tab && rm final_annotated.tab
awk '{print $1"\t"$2}' genes_and_transcripts.tab > genes-and-transcripts.tab && rm genes_and_transcripts.tab
``` 
genes-and-transcripts.tab contains the list of assembled genes and corresponding transcripts, in tabular format. This file can be used to obtain novel/known/other transcripts and further coding/lncRNA classification of these transcripts as follows:

``` 
awk '{print $1}' genes-and-transcripts.tab > genes.tab 

# Novel genes list
grep "STRG." genes.tab > novel-genes.tab

# Known genes list
grep -v "STRG." genes.tab > known-genes.tab

# Parsing final_annotated.gtf file to obtain novel/known and coding/lncRNA transcripts, respectively. 

grep -w -F -f novel-genes.tab final_annotated.gtf > novel-genes.gtf
grep -w -F -f known-genes.tab final_annotated.gtf > known-genes.gtf
grep "coding" known-genes.gtf > known-genes-coding.gtf
grep "lncRNA" known-genes.gtf > known-genes-lncRNA.gtf
grep "StringTie" known-genes.gtf > known-genes-other.gtf  # other = no lncRNA and no protein-coding
grep "coding" novel-genes.gtf > novel-genes-coding.gtf
grep "lncRNA" novel-genes.gtf > novel-genes-lncRNA.gtf
grep "StringTie" novel-genes.gtf > novel-genes-other.gtf  # other = no lncRNA and no protein-coding

# gffread can be used to obtain transcripts in each GTF file (in example, by using galGal6.fa genome)

gffread -w known-transcripts-coding.fa -g galGal6.fa known-genes-coding.gtf
gffread -w known-transcripts-lncRNA.fa -g galGal6.fa known-genes-lncRNA.gtf
gffread -w known-transcripts-other.fa -g galGal6.fa known-genes-other.gtf
gffread -w novel-transcripts-coding.fa -g galGal6.fa novel-genes-coding.gtf
gffread -w novel-transcripts-lncRNA.fa -g galGal6.fa novel-genes-lncRNA.gtf
gffread -w novel-transcripts-other.fa -g galGal6.fa novel-genes-other.gtf

# Counting coding known transcripts
grep ">" known-transcripts-coding.fa -c 
# Counting non-coding known transcripts
grep ">" known-transcripts-lncRNA.fa -c
# Counting other expressed features
grep ">" known-transcripts-other.fa -c

# Counting coding novel transcripts
grep ">" novel-transcripts-coding.fa -c
# Counting non-coding novel transcripts
grep ">" novel-transcripts-lncRNA.fa -c 
# Counting other expressed features
grep ">" novel-transcripts-other.fa -c
``` 
As expected, coding transcripts will surpass the number of non-coding genes known genes, but not in novel genes.
Looking the same as above, at the gene level:
```
# known coding genes counts
perl -lne 'print "@m" if @m=(/((?:transcript_id|gene_id)\s+\S+)/g);' known-genes-coding.gtf > known-genes-coding.tab
sed -i 's/transcript_id //g' known-genes-coding.tab
sed -i 's/;/\t/g' known-genes-coding.tab
sed -i 's/gene_id//g' known-genes-coding.tab
sed -i 's/"//g' known-genes-coding.tab
awk '{print $1}' known-genes-coding.tab > known-genes-coding.tabular && rm known-genes-coding.tab
awk '!a[$0]++' known-genes-coding.tabular > known-genes-coding.tab && rm known-genes-coding.tabular
cat known-genes-coding.tab | wc -l

# known lncRNA genes counts
perl -lne 'print "@m" if @m=(/((?:transcript_id|gene_id)\s+\S+)/g);' known-genes-lncRNA.gtf > known-genes-lncRNA.tab
sed -i 's/transcript_id //g' known-genes-lncRNA.tab
sed -i 's/;/\t/g' known-genes-lncRNA.tab
sed -i 's/gene_id//g' known-genes-lncRNA.tab
sed -i 's/"//g' known-genes-lncRNA.tab
awk '{print $1}' known-genes-lncRNA.tab > known-genes-lncRNA.tabular && rm known-genes-lncRNA.tab
awk '!a[$0]++' known-genes-lncRNA.tabular > known-genes-lncRNA.tab && rm known-genes-lncRNA.tabular
cat known-genes-lncRNA.tab | wc -l

# known other-features counts
perl -lne 'print "@m" if @m=(/((?:transcript_id|gene_id)\s+\S+)/g);' known-genes-other.gtf > known-genes-other.tab
sed -i 's/transcript_id //g' known-genes-other.tab
sed -i 's/;/\t/g' known-genes-other.tab
sed -i 's/gene_id//g' known-genes-other.tab
sed -i 's/"//g' known-genes-other.tab
awk '{print $1}' known-genes-other.tab > known-genes-other.tabular && rm known-genes-other.tab
awk '!a[$0]++' known-genes-other.tabular > known-genes-other.tab && rm known-genes-other.tabular
cat known-genes-other.tab | wc -l

# novel coding gene counts
perl -lne 'print "@m" if @m=(/((?:transcript_id|gene_id)\s+\S+)/g);' novel-genes-coding.gtf > novel-genes-coding.tab
sed -i 's/transcript_id //g' novel-genes-coding.tab
sed -i 's/;/\t/g' novel-genes-coding.tab
sed -i 's/gene_id//g' novel-genes-coding.tab
sed -i 's/"//g' novel-genes-coding.tab
awk '{print $1}' novel-genes-coding.tab > novel-genes-coding.tabular && rm novel-genes-coding.tab
awk '!a[$0]++' novel-genes-coding.tabular > novel-genes-coding.tab && rm novel-genes-coding.tabular
cat novel-genes-coding.tab | wc -l

# novel lncRNA genes counts
perl -lne 'print "@m" if @m=(/((?:transcript_id|gene_id)\s+\S+)/g);' novel-genes-lncRNA.gtf > novel-genes-lncRNA.tab
sed -i 's/transcript_id //g' novel-genes-lncRNA.tab
sed -i 's/;/\t/g' novel-genes-lncRNA.tab
sed -i 's/gene_id//g' novel-genes-lncRNA.tab
sed -i 's/"//g' novel-genes-lncRNA.tab
awk '{print $1}' novel-genes-lncRNA.tab > novel-genes-lncRNA.tabular && rm novel-genes-lncRNA.tab
awk '!a[$0]++' novel-genes-lncRNA.tabular > novel-genes-lncRNA.tab && rm novel-genes-lncRNA.tabular
cat novel-genes-lncRNA.tab | wc -l  

# novel other-features counts
perl -lne 'print "@m" if @m=(/((?:transcript_id|gene_id)\s+\S+)/g);' novel-genes-other.gtf > novel-genes-other.tab
sed -i 's/transcript_id //g' novel-genes-other.tab
sed -i 's/;/\t/g' novel-genes-other.tab
sed -i 's/gene_id//g' novel-genes-other.tab
sed -i 's/"//g' novel-genes-other.tab
awk '{print $1}' novel-genes-other.tab > novel-genes-other.tabular && rm novel-genes-other.tab
awk '!a[$0]++' novel-genes-other.tabular > novel-genes-other.tab && rm novel-genes-other.tabular
cat novel-genes-other.tab | wc -l  
```

### (3) I need the transcript sequences matching each gene. Also validate conserved regions with qPCR. What can I do?:

A gene list in tabular format can also be used to extract: 
- Transcripts sequences associated to each gene. 
- Align transcript sequences in order to obtain consensus sequences

This can be accomplished by copying final_annotated.gtf file and an user-provided gene list in tabular format (such as gene_list.tab) to get_transcripts folder/ . Execute the following (e.g.: for chicken genome):

```
# Get gene list in tabular format (gene_id.tab) from final_annotated.gtf. In this example we will obtain all genes in the transcriptome:

perl -lne 'print "@m" if @m=(/((?:gene_id)\s+\S+)/g);' final_annotated.gtf > gene_id.tab
sed -i 's/gene_id//g' gene_id.tab && sed -i 's/"//g' gene_id.tab && sed -i 's/;//g' gene_id.tab
awk '{print $1}' gene_id.tab > gene_id.1.tab
awk 'seen[$0]++ == 1' gene_id.1.tab > gene_id.tab
rm gene_id.1.tab

# Downloading masked Gallus gallus v6 genome
./genome-download galGal6

# generate "commands" file using provided list of genes 
awk '{print "./get-transcripts final_annotated.gtf galGal6.fa " $0}' gene_id.tab > commands

# Execute "commands" file
bash commands
``` 

- {gene_id}.fa contains transcripts per gene in fasta format. {gene_id}.gtf contains transcripts per gene in GTF format.

- {gene_id}.cons files contain conserved regions within transcripts and could suitable for PCR primer picking. Users can go to https://www.ncbi.nlm.nih.gov/tools/primer-blast/ , paste this sequences and pick appropiate primers, specifying the genome to discard off-targets. Aditionally, users can compare a precomputed primer list for each gene here: https://gecftools.epfl.ch/getprime

### (4) Identifying paralogs in novel proteins from transcriptome

Since transcriptome_annotation_table.tsv contain most closed matched to each protein in the transcriptome (using uniprot databases from different species), users can employ donwload_proteome_uniprot.pl script to download up-to-date proteome of the species of interest (providing taxid to the script) to refine these results. Then, by using novel-transcripts-coding.fa file (generated in the previous step), the predicted transcriptome can be blasted against the reference proteome to find paralogs/missed genes as follows:
```
# Donwload gallus gallus proteome (taxid 9031)
perl download_proteome_uniprot.pl 9031

# Augustus prediction of novel-transcripts-coding.fa sequences

wget http://augustus.gobics.de/binaries/augustus.2.5.5.tar.gz
gunzip augustus.2.5.5.tar.gz
tar -xvf augustus.2.5.5.tar
cd augustus.2.5.5/src/
make
cd ..
cd ..
export AUGUSTUS_CONFIG_PATH=./augustus.2.5.5/config/
./augustus.2.5.5/src/augustus --species=human --progress=true --UTR=off --uniqueGeneId=true --gff3=on novel-transcripts-coding.fa > augustus.gff3

# Converting gff3 to GTF format, collecting coding sequences and proteins with gffread and AGAT

gffread augustus.gff3 -T -o coding_transcripts.gtf
agat_sp_extract_sequences.pl -g augustus.gff3 -f novel-transcripts-coding.fa -o novel-transcripts-coding-cds.fa
agat_sp_extract_sequences.pl -g augustus.gff3 -f novel-transcripts-coding.fa -o novel-transcripts-coding-prot.fa --protein

# making blast database
makeblastdb -in 9031.fasta -dbtype 'prot' -out 9031

# Blasting protein sequences (using 15 threads, max targets= 1, output format=xml)
blastp -db 9031 -max_hsps 1 -max_target_seqs 1 -out blast_results -query novel-transcripts-coding-prot.fa -num_threads 15 -outfmt 5

# Parsing blast results (min_identity 90, min_alignment_length 100). Thanks to: https://github.com/sandyjmacdonald
git clone https://github.com/sandyjmacdonald/blast_parser.git  # requires BioPython installed. 
python ./blast_parser/blast_parser.py -i blast_results -e 1e-20 -p 90 -a 100 > parsed_results.txt
# Removing queries with no hits
awk -F'\t' '$2!=""' parsed_results.txt > parsed_results.tab
```
parsed_results.tab will contain matched proteins to the provided reference. Proteins with identity closed to 100% are good paralog candidates (if not missed genes in the reference).

### (5) get-homologues-est analysis (find orthologs in other species)

We will find orthologs chicken transcripts using human annotated transcripts, as follows:

``` 
# Install get-homologues: for documentation see https://github.com/eead-csic-compbio/get_homologues 
git clone https://github.com/eead-csic-compbio/get_homologues.git
cd get_homologues/
perl install.pl   # press Y in every step
 
# Inside get_homologues folder create a subfolder (chicken_vs_human), obtain human cds sequences with gffread, as follows:
mkdir chicken_vs_human 
cd chicken_vs_human 
/path/to/annotate_my_genomes/bin/genome-download hg38
gffread -w hg38_cds.fa -g hg38.fa hg38_ncbiRefSeq.gtf && rm hg38.fa

# Place cds.fa or NCBI_transcripts.fa from annotate_my_genomes output files into the current directory. As example:
cp /path/to/annoate_my_genomes/genome_1/output_files_NCBI/NCBI_transcripts.fa ./

# Execute get_homologues using 10 threads with min sequence identity of 70% and min coverage of shortest sequence of 70 %
cd ..
perl get_homologues-est.pl -d chicken_vs_human -M -c -z -A -n 20 -S 70 -C 70
``` 
- Subdirectory inside "chicken_vs_human_est_homologues"  will contain the results. 

To perform the same analysis against Human, Mouse, Rat, Cow and Frog genomes, do:
``` 
# Inside get_homologues folder create a subfolder (chicken_vs_human)
mkdir chicken_vs_all
cd chicken_vs_all

/path/to/annotate_my_genomes/bin/genome-download hg38
gffread -w hg38_cds.fa -g hg38.fa hg38_ncbiRefSeq.gtf && rm hg38.fa

/path/to/annotate_my_genomes/bin/genome-download mm10
gffread -w mm10_cds.fa -g mm10.fa mm10_ncbiRefSeq.gtf && rm mm10.fa

/path/to/annotate_my_genomes/bin/genome-download rn6
gffread -w rn6_cds.fa -g rn6.fa rn6_ncbiRefSeq.gtf && rm rn6.fa

/path/to/annotate_my_genomes/bin/genome-download bosTau9
gffread -w bosTau9_cds.fa -g bosTau9.fa bosTau9_ncbiRefSeq.gtf && rm bosTau9.fa

/path/to/annotate_my_genomes/bin/genome-download xenTro9
gffread -w xenTro9_cds.fa -g xenTro9.fa xenTro9_ncbiRefSeq.gtf && rm xenTro9.fa

cp /path/to/annotate_my_genomes/genome_1/output_files_NCBI/NCBI_transcripts.fa ./

# Execute get_homologues using 10 threads, -min sequence identity of 70% and min coverage of shortest sequence of 70%
cd ..
perl get_homologues-est.pl -d chicken_vs_all -M -c -z -A -n 10 -S 70 -C 70
``` 
- Subdirectory inside "chicken_vs_all_est_homologues"  will contain the results. 

### (6) Plotting transcript GC content.

In a folder, place 
- plot_transcriptsGC.sh script (provided in this repo, in folder ./data_examples)
- plot_transcriptGC.R script (provided in this repo, in folder ./data_examples)
- transcripts.gtf (obtained with StringTie, not with annotate_my_genomes pipeline)
- genome.fasta

and execute in a terminal (in this example, using chicken genome):

```
bash plot_transcriptsGC.sh final_annotated.gtf galGal6.fa
```
File with the plot of all transcripts is called "transcript_GC_content.pdf" and GC_nuc file with contain all AT/GC content per transcript. 


### (7) I want to plot my differentially expressed genes (DEGs) between two conditions (no replicates) using annotate_my_genomes output GTF
Suppose you want to plot DEGs between two conditions (in this case, we will plot gene counts from 4-day RNA (HH23) and 7-day RNA (HH30) obtained with PacBio technology). To quantify at the gene level, you will need in a folder:

- bam files (sorted with SAMtools)
- final_annotated.gtf file (obtained with annotate_my_genomes pipeline)

and execute in a terminal: 

```
htseq-count -t transcript --stranded=no --format bam HH23.bam HH30.bam final_annotated.gtf > gene_counts
```

This file is present in this repo and you can test it. After this, open a terminal and type:

```
# Open R
R
data <- read.table("gene_counts", header=F)
data1 <- data[,-1]
rownames(data1) <- data[,1]
colnames(data1) <- c("4d","7d")
head(data1)

##### Differential expression #####

library(edgeR)
library(EnhancedVolcano)

d <- DGEList(counts=data1, group=c(1,2), lib.size=colSums(data1))
bcv <- 0.2
et <- exactTest(d, dispersion=bcv^2)
out <- topTags(et, n=Inf, adjust.method="BH")
keep <- out$table$FDR <= 0.05 & abs(out$table$logFC) >= 0.5
out[keep,]
write.table(out, file = "edgeR-4d_vs_7d.csv", sep = ",", col.names = NA, qmethod = "double")

##### Plotting #####
pdf("DEGs_plotting.pdf", height=11, width=15)
EnhancedVolcano(out$table,
  lab = rownames(out$table),
  x = 'logFC',
  y = 'FDR',
  xlim = c(-8, 8),
  title = 'HH23 versus HH30',
  pCutoff = 10e-04,
  FCcutoff = 3,
  transcriptLabSize = 4.0,
  transcriptPointSize = 2.0)
dev.off()
```
edgeR-4d_vs_7d.csv file contain list of DEGs with adjusted-p-value and DEGs_plotting.pdf contain the relevant plot. To see parameter explanation of EnhancedVolcano, see this page: https://bioconductor.org/packages/release/bioc/vignettes/EnhancedVolcano/inst/doc/EnhancedVolcano.html


## (8) I want to plot my differentially expressed genes (DEGs) between two conditions (with replicates)

In this case, we will replicate the above analysis using triplicate sequencing gene count of 12 and 16 days from GSE114129 study (https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE114129), also provided in this repo as "gene_counts_GSE114129":

```
# BASH
htseq-count -t transcript --stranded=no --format bam E12_1.bam E12_2.bam E12_3.bam E16_1.bam E16_2.bam E16_3.bam final_annotated.gtf > gene_counts

# Open R
R
data <- read.table("gene_counts_GSE114129", header=F)
data1 <- data[,-1]
rownames(data1) <- data[,1]
colnames(data1) <- c("E12_1","E12_2","E12_3","E16_1","E16_2","E16_3")
head(data1)

##### Differential expression #####

library(edgeR)
library(EnhancedVolcano)

d <- DGEList(counts=data1, group=c(1,1,1,2,2,2), lib.size=colSums(data1))
d <- estimateCommonDisp(d)
d <- estimateTagwiseDisp(d)
et <- exactTest(d)
out <- topTags(et, n=Inf, adjust.method="BH")
keep <- out$table$FDR <= 0.05 & abs(out$table$logFC) >= 0.5
out[keep,]
write.table(out, file = "edgeR-12_vs_16.csv", sep = ",", col.names = NA, qmethod = "double")

##### Plotting #####
pdf("DEGs_plotting.pdf", height=11, width=15)
EnhancedVolcano(out$table,
  lab = rownames(out$table),
  x = 'logFC',
  y = 'FDR',
  xlim = c(-8, 8),
  title = 'E12 versus E16',
  pCutoff = 10e-04,
  FCcutoff = 1.5,
  transcriptLabSize = 4.0,
  transcriptPointSize = 2.0)
dev.off()
```

## (9) Ex90N50 value of my transcriptome:

By definition, Ex90N50 value refers the contig N50 value based on the set of transcripts representing 90% of the expression data. By using an assembled transcriptome (i.e.: NCBI_transcripts.fa) and illumina reads, this can be calculated as follows:

1) Use salmon to quantify reads mapped to each transcriptome:
```
# Activate proper conda enviroment
conda activate salmon
#
salmon index -t NCBI_transcripts.fa -i NCBI_index -p 40
salmon quant -i ./NCBI_index/ -l A -1 forward.illumina.fastq.gz -2 reverse.illumina.fastq.gz -o NCBI_quantification
```
2) Then, to find the transcripts that accounts the 90% of the expressed transcripts, do:

```
cd NCBI_quantification/
sort -k 5 -nr quant.sf > sorted
awk 'NR==FNR{a = a + $5;next} {c = ($5/a)*100;print $1"\t"$5"\t"c }' sorted sorted > percentages
awk '{s+=$3} END {print s}' percentages
awk '\
    BEGIN { \
        s = 0; \
    } \
    { \
        s += $3; \
        if (s >= 90) { \
            print $0; \
            exit; \
        } \
    }' percentages
```
The latter will output the last transcript that should be account for Ex90N50 calculation. In example:  

```
STRG.10135.3    1675.780        0.00157262
```
Third column of this line (0.00157262) can be used to filter 90% of the expressed transcriptome as follows:  
```
awk '$3>=0.00157262 {print $1}' percentages > percentages_filtered
```
3) Last, intersect transcriptome (fasta) with "percentages_filtered" file and calculate N50 as follows:
```
seqkit fx2tab NCBI_transcripts.fa > NCBI_transcripts.tab
grep -w -F -f percentages_filtered NCBI_transcripts.tab > transcripts_filtered.tab
seqkit tab2fx transcripts_filtered.tab > Ex90N50.fa
prinseq-lite.pl -fasta Ex90N50.fa -stats_all
```
N50 value (in this case Ex90N50) will be reported along with other statistics. 


### (10) rnaQUAST evaluation of my transcriptome:
rnaQUAST analysis (https://github.com/ablab/rnaquast) will challenge the assembled transcriptome (i.e. NCBI_transcripts.fa coming from final_annotated.gtf) againts reference genome (i.e. galGal6.fa) and reference GTF (i.e. galGal6_ncbiRefSeq.gtf). The two last requirements can be obtained by using genome-download program as depicted here: https://github.com/cfarkas/annotate_my_genomes#usage-examples.
```
rnaQUAST.py --transcripts NCBI_transcripts.fa --reference galGal6.fa --gtf galGal6_ncbiRefSeq.gtf -t 16 -o ./comparisons
```
"comparisons" folder contains useful metrics including detected paralogs in the transcriptome.


### (11) Differential exon usage analysis with DEXSeq 
We will present a custom differential exon usage analysis between two replicates of chicken subcommisural organ transcriptomes at HH23/HH30 stages by employing DEXSeq (https://bioconductor.org/packages/release/bioc/html/DEXSeq.html). For simplicity, we will name HH23 samples as 41-42 and HH30 samples as 71-72 (4 and 7 indicates days of development). Prior to quantify illumina BAM files, we need to convert the GTF file to GFF with a custom python scripts from DEXseq (provided in this repository as dexseq_prepare_annotation_fixed.py) as follows:   

```
## Obtaining gff file for counting by filtering unstranded transcripts in GTF file
awk 'BEGIN{OFS="\t"}{if($7!=".") print $0}' final_annotated.gtf > filtered.gtf

## Obtaining GFF script for counting
python dexseq_prepare_annotation_fixed.py filtered.gtf filtered.gff
```

Now we can count genes as follows: 

```
# Counting Reads with DEXSeq counting script (also provided in this repository)

python ./dexseq_count.py filtered.gff 41.sorted.bam DEXSeq_41.txt --format=bam
python ./dexseq_count.py filtered.gff 42.sorted.bam DEXSeq_42.txt --format=bam
python ./dexseq_count.py filtered.gff 71.sorted.bam DEXSeq_71.txt --format=bam
python ./dexseq_count.py filtered.gff 72.sorted.bam DEXSeq_72.txt --format=bam
```

The analysis is performed in R by loading the DEXSeq library and the quantified exon files (in .txt format) as follows:
```
R
library(DEXSeq)
sampleTable = data.frame(row.names = c( "DEXSeq_41.txt", "DEXSeq_42.txt", "DEXSeq_71.txt", "DEXSeq_72.txt"),
condition = c("HH23", "HH23", "HH30", "HH30"),
libType = c( "single-end", "single-end", "single-end", "single-end") )
sampleTable
suppressPackageStartupMessages( library( "DEXSeq" ) )
countFiles = list.files(pattern=".txt$", full.names=TRUE)

countFiles
flattenedFile = list.files(pattern="gff$", full.names=TRUE)
flattenedFile

dxd = DEXSeqDataSetFromHTSeq(countFiles, sampleData=sampleTable, design= ~ sample + exon + condition:exon, flattenedfile=flattenedFile )
colData(dxd)
head( counts(dxd), 5 )
split( seq_len(ncol(dxd)), colData(dxd)$exon )
head( featureCounts(dxd), 5 )
head( rowRanges(dxd), 3 )
sampleAnnotation( dxd )

dxd = estimateSizeFactors( dxd )
dxd = estimateDispersions( dxd )
plotDispEsts( dxd )
dxd = testForDEU( dxd )
dxd = estimateExonFoldChanges( dxd, fitExpToVar="condition")
dxr1 = DEXSeqResults( dxd )
dxr1
elementMetadata(dxr1)$description
table ( dxr1$padj < 0.1 )
table ( tapply( dxr1$padj < 0.1, dxr1$groupID, any ) )
write.csv( dxr1, file="HH23_vs_HH30.csv" )
#to plot, use groupID names#

# For figure 4
pdf("chr21_CDC42-.pdf", height=6, width=15)
plotDEXSeq( dxr1, "chr21_CDC42-", legend=TRUE, cex.axis=1.2, cex=1.3, lwd=2 )
dev.off()
pdf("chr2_MAP4+.pdf", height=6, width=15)
plotDEXSeq( dxr1, "chr2_MAP4+", legend=TRUE, cex.axis=1.2, cex=1.3, lwd=2 )
dev.off()


##### Plotting #####
library(EnhancedVolcano)
pdf("DEXSeq_HH23_vs_HH30_plotting.pdf", height=16, width=15)
EnhancedVolcano(dxr1,
  lab = rownames(dxr1),
  x = 'log2fold_HH23_HH30',
  y = 'padj',
  xlim = c(-8, 8),
  title = 'HH23 vs HH30',
  pCutoff = 0.001,
  FCcutoff = 1,
  transcriptLabSize = 4.0,
  transcriptPointSize = 2.0)
dev.off()
```
The latter commands gave typical plots of differential exon usage (See chr21_CDC42- and chr2_MAP4+ pdf files) including a plot of the global differentially exon usage within transcriptomes, provided by the EnhancedVolcano package.   

