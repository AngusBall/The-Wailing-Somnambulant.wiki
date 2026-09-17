# Introduction

Hey so it's a meta-analysis and a big one at that! which means I have a whole load of random ass data across a variety of primers and insturments. Thats a problem when we want to compare taxonomy. Before this you successfully converted everything to an ASV, great! oh yknow I'll finish this explination later lets just into it (he never came back to finish the explination)


# Getting MaLiAmPi up and running

MaLiAmPi has like negative 1 documentation\
\
thanks\
\
We want to enter with an ASV table; however, maliampi only wants an entry point with fastq files or phylotypes. Okay how do we get phylotypes? we use the phylotypes code written by the same people as maliampi. Cool what do we need for phylotypes? we need a jplace file. what is a jplace file? Its a json file that stores genetic sequences fit onto a reference evollutionary tree. OKAY how do we get one of these? We run phylogenetic placement by our lonesome with epa-ng (default package for maliampi). God forbid any of this easy\

## EPA-NG
heres a link to their git: [EPA-NG](https://github.com/pierrebarbera/epa-ng)




















## Downloading nextflow.io
Okay MaLiAmPi (this is the last time i will properly capitalize it) needs a couple things. Java 17, docker and nextflow\
\
Nextflow can be installed simply
```
cd Nextflow
curl -s https://get.nextflow.io | bash
./nextflow run hello
```

You'll also want to make Nextflow an executable path
```
export PATH="$PATH:~/home/coder/project/R/nonR_libraries/Nextflow"
```

Did it work?
```
./nextflow info
```

## you'll also need docker





