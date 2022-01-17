## Benchmarking:

  We benchmarked annotate_my_genomes performance against:
- BRAKER2 (https://github.com/Gaius-Augustus/BRAKER)
- SQANTI3 (https://github.com/ConesaLab/SQANTI3)
- Augustus (https://github.com/Gaius-Augustus/Augustus)

### Installation of each program:

At January 2022, each program was tested on Ubuntu 16.04.7 LTS (xenial) and installed as follows:

#### 1) annotate_my_genomes: 
See here: https://github.com/cfarkas/annotate_my_genomes#ii-installation

#### 2) BRAKER2:

In my machine, ```~``` equals ```/home/wslab```

```
### Create conda environment
conda config --add channels conda-forge
conda config --add channels bioconda
conda create -n braker2 braker2
conda activate braker2

### Dependencies
conda install -c anaconda perl
conda install -c bioconda perl-app-cpanminus
conda install -c bioconda perl-hash-merge
conda install -c bioconda perl-parallel-forkmanager
conda install -c bioconda perl-scalar-util-numeric
conda install -c bioconda perl-yaml
conda install -c bioconda perl-class-data-inheritable
conda install -c bioconda perl-exception-class
conda install -c bioconda perl-test-pod
conda install -c anaconda biopython
conda install -c bioconda perl-file-which # skip if you are not comparing to reference annotation
conda install -c bioconda perl-mce
conda install -c bioconda perl-threaded
conda install -c bioconda perl-list-util
conda install -c bioconda perl-math-utils
conda install -c bioconda cdbtools

### The following Perl modules are required:
sudo cpanm YAML
sudo cpanm Hash::Merge
sudo cpanm Parallel::ForkManager
sudo cpanm MCE::Mutex
sudo cpanm Thread::Queue
sudo cpanm threads

### clone repository
git clone https://github.com/Gaius-Augustus/BRAKER.git

### Unpack gmes_linux_64_4.tar.gz inside BRAKER folder and:
cd ~/BRAKER/gmes_linux_64_4
rm gm_key
mv gm_key_64 gm_key
cp gm_key ~/.gm_key

# check install as follows:
bash check_install.bash


### Installing AUGUSTUS

cd ~/BRAKER/

conda install -c anaconda cmake

sudo -i 

apt-get update
apt-get install build-essential wget git autoconf

# Install dependencies for AUGUSTUS comparative gene prediction mode (CGP)
apt-get install libgsl-dev libboost-all-dev libsuitesparse-dev liblpsolve55-dev
apt-get install libsqlite3-dev libmysql++-dev

# Install dependencies for the optional support of gzip compressed input files
apt-get install libboost-iostreams-dev zlib1g-dev

# Install dependencies for bam2hints and filterBam
apt-get install libbamtools-dev zlib1g-dev

# Install additional dependencies for bam2wig
apt-get install samtools libhts-dev

# Install additional dependencies for homGeneMapping and utrrnaseq
apt-get install libboost-all-dev

# Install additional dependencies for scripts
apt-get install cdbfasta diamond-aligner libfile-which-perl libparallel-forkmanager-perl libyaml-perl libdbd-mysql-perl
apt-get install --no-install-recommends python3-biopython

# make Augustus
cd ~/BRAKER/Augustus
make

### To run BRAKER2, export the following paths
export AUGUSTUS_CONFIG_PATH=/home/wslab/braker2_install/BRAKER/config
export GENEMARK_PATH=/home/wslab/braker2_install/BRAKER/gmes_linux_64_4/
echo $AUGUSTUS_CONFIG_PATH
echo $GENEMARK_PATH
```

#### 3) SQANTI3:

In my machine, ```~``` equals ```/home/wslab```

```
cd ~

### For general users
wget https://github.com/ConesaLab/SQANTI3/archive/refs/tags/v4.2.tar.gz
tar -xvf v4.2.tar.gz

### Create Environment
cd SQANTI3-4.2/
conda env create -f SQANTI3.conda_env.yml
source activate SQANTI3.env
conda activate SQANTI3.env

### download gtfToGenePred inside SQANTI3-4.2/utilities/
wget http://hgdownload.cse.ucsc.edu/admin/exe/linux.x86_64/gtfToGenePred -P /home/wslab/SQANTI3-4.2/utilities/
chmod +x /home/wslab/SQANTI3-4.2/utilities/gtfToGenePred 

### Clone and install cDNA_cupcake
git clone https://github.com/Magdoll/cDNA_Cupcake.git

# Requirements:
# pip install Cython
# conda install -c bioconda bcbio-gff

cd /home/wslab/SQANTI3-4.2/cDNA_Cupcake/
python setup.py build
python setup.py install
```

#### 4) IsoSeq3 (required to assemble transcripts to run SQANTI3)
```
# See here: https://github.com/PacificBiosciences/IsoSeq_SA3nUP/wiki/Tutorial%3A-Installing-and-Running-Iso-Seq-3-using-Conda

# Environment and installation:
conda create -n anaCogent5.2 python=3.7 anaconda
conda activate anaCogent5.2
conda install -n anaCogent5.2 biopython
conda install -n anaCogent5.2 -c http://conda.anaconda.org/cgat bx-python
conda install -n anaCogent5.2 -c bioconda isoseq3
conda install -n anaCogent5.2 -c bioconda pbccs
conda install -n anaCogent5.2 -c bioconda pbcoretools # for manipulating PacBio datasets
conda install -n anaCogent5.2 -c bioconda bamtools    # for converting BAM to fasta
conda install -n anaCogent5.2 -c bioconda pysam       # for making CSV reports
```

### Datasets:
The programs were tested on the following datasets:
```
1
```

