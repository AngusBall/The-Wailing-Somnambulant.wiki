# Intro
Why does UPP2 get it's own page? idk Im afraid. \

# Installation

We need 
> Python: Version >= 3.6.
> SEPP: Version > 3.0.
> PASTA: Version > 1.0.

Sepp comes with UPP2, so all we need to explicitly download is PASTA and some random packages

```
pip install numpy==1.21.6
pip install dendropy==4.5.2
```

## PASTA

First try:
```
conda install bioconda::pasta
```
Or if that doesn't work you can start from first principles:
```
mkdir ~/pasta-code
cd ~/pasta-code
```
```
git clone https://github.com/smirarab/pasta.git
```
```
git clone https://github.com/smirarab/sate-tools-linux.git #for Linux
```
```
python setup.py develop  --user
```

## UPP2

Upp2 we need to download from first principles, SINCE we are using a fork from the main package
```
mkdir Upp2 
cd Upp2 
```
```
git clone https://github.com/gillichu/sepp.git
```
Might have to move into the git folder
```
python setup.py develop  --user
```




# Comamnds

From the UPP2 wiki: \

> [commandline]
> sequence_file=<query sequence file>
> alignment=<backbone alignment>
> tree=<backbone tree>
> alignmentSize=<decomposition size>
> molecule=<amino/dna/rna>
> cpu=16
> tempdir=./tmp/
> outdir=./output/
> 
> [upp2]
> decomp_only=True
> bitscore_adjust=True
> hier_upp=True
> early_stop=<True/False>

# Code

The bare code would be:
```
python run_upp.py -c <Config file>
```
Where the config file looks like
```
[commandline]
sequence_file=<query sequence file>
alignment=<backbone alignment>
tree=<backbone tree>
alignmentSize=<decomposition size>
molecule=<amino/dna/rna>
cpu=16
tempdir=./tmp/
outdir=./output/

[upp2]
decomp_only=True
bitscore_adjust=True
hier_upp=True
early_stop=<True/False>
```
Early stop is really important as it is whats actually getting us the runtime bonus \
Uhhh figure out what the correct flags are for some of these things. You might need to specify alignmentSize \

Therefore the actual code is... \
```
python run_upp.py -c upp2_greengenes_config.file
```

where the config file is
```
[commandline]
sequence_file=Oopsall_asvs_norc.fasta
alignment=greengenes2_MSA.fasta
tree=greengenes2_tree.nwk
alignmentSize=10
molecule=dna
cpu=30
tempdir=./tmp/
outdir=./output/

[upp2]
decomp_only=True
bitscore_adjust=True
hier_upp=True
early_stop=True

```
```
python run_upp.py --molecule dna -S 10 -s Oopsall_asvs_norc.fasta -t greengenes2_tree.nwk -a greengenes2_MSA.fasta -e TRUE -x 30
```


