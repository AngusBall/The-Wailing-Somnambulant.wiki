# Introduction

Hey so it's a meta-analysis and a big one at that! which means I have a whole load of random ass data across a variety of primers and insturments. Thats a problem when we want to compare taxonomy. Before this you successfully converted everything to an ASV, great! oh yknow I'll finish this explination later lets just into it (he never came back to finish the explination)


# Getting MaLiAmPi up and running

MaLiAmPi has like negative 1 documentation\
\
thanks\
\
We want to enter with an ASV table; however, maliampi only wants an entry point with fastq files or phylotypes. Okay how do we get phylotypes? we use the phylotypes code written by the same people as maliampi. Cool what do we need for phylotypes? we need a jplace file. what is a jplace file? Its a json file that stores genetic sequences fit onto a reference evollutionary tree. OKAY how do we get one of these? We run phylogenetic placement by our lonesome with epa-ng (default package for maliampi) scratch that we'll use DEPP it's faster than EPA-ng and explicitly used by the greengenes database. God forbid any of this easy. Scratch that again. the backbone of greengenes2 is only in a sepp format. Lets see how that plays out.

## Greengenes2

This is a minor comment. Greengene2 has two releases so far. a 2024.09 and a 2022.10 release. If you read the changelog of the greengenes2 2024.10 relase it says 
> This release does not include new backbone or modified topology. \
>    Approximately 2.3M additional V4 ASV fragments, previously placed with \
>    DEPP, where included which were not part of the 2022.10 release. 

This means THAT from our perspective on aligning taxonomy the 2022.10 release is just as valid as the 2024.09 release since the backbone does not change (uhh you align your sequences to the backbone). Okay cool. Regardless of which algorithmic placer we use, we'll need a file with all the sequences in it. One with all the taxonomy, and one with the backbone. 
\
You can find the the greengenes (2) releases here:\
```
https://ftp.microbio.me/greengenes_release/
```
\
\
\
The backbone is this file and is described thusly:
>2022.10.backbone.sepp-reference.qza\
>    A SEPP compatible reference for 16S rRNA fragment insertion.
\
Unzip the stupid qiime2 artifact, it also contains the aligned sequences.\

## Models... so Many models...

In the cDEPP paper, there is this quote "Multiple models are trained for different regions as evidence shows that the performance of DEPP would degrade if used with highly gappy aligned queries". GREAT. We have ASV's from all over the 16S region. In effect we will need a couple different models. In the Greengenes2 database, they only provide the alignment for the V4 region. At the very least we need to be able to get the V1-3 and V6-8 regions.\

Greengenes2 describes this as "In silico extracted V4 sequences from the backbone based on the EMP 16S primers". But doesn't exactly say _how_ they did it. I did email asking for exactly how this did this to be the most comparable. But at the very least qiime2 has some built in methods. Lets a gooo download qiime2.\


### Qiime2 DOES NOT WORK
This isn't too hard ngl\
```
conda activate rachis-qiime2-2026.7
```
```
cd Documents/story/Maastricht/Taiga_in_G_Major/data/On\ taxonomy\ calling/Raw\ from\ greengenes2/
```


Then we need to convert our aligned backbone into different V sections.

```
qiime feature-classifier extract-reads \
  --i-sequences aligned_16s_backbone.qza \
  --p-f-primer GTGGGTAA \
  --p-r-primer GGCTAAT \
  --p-min-length 100 \
  --p-max-length 400 \
  --p-n-jobs 7 \
  --o-reads extracted_v4_backbone.qza
```
NOTES: do NOT use the reverse complement primer sequence for the reverse primer\
 \
 \
 \
Okay So What regions do we actually need? \
We have the V123 region from the primers 27F/519R \
We have the V3(V4) region from primers like 341/519, 347/806, 341/785, 341/806 \
We have the V4 region from primers like 530/803, 515/806 and modifications/derivatives \
We have the V45 region from primers like 519/926, 515/928 \
And finally we have the V678 region from primers 926/1392 \
 \
In total, I'm deciding, based on vibes, and quantity of samples per primer to create 6 models (unless this blows up my computer). \
Model 1: V123 region with primers 27F/519R. These are the only primers in this section so easy choice. \
Model 2: V3 region with primer 341/519. This is the shortest V3 region.\
Model 3: V34 region with primers 341/806. This is because most samples in the V34 region come from this primer set.\
Model 4: V4 region with primers 515/806 from the EMP cause duh.
Model 4.5: I will check what read lengths I have for the V4 region since there was some single read samples in this area. I will make some concatenated sequences if this is necessary (see cDEPP paper, they did this)\
Model 5: V45 region with primers 515/926, most samples in this region come from this primer set\
Model 6: V678 region: using primers 926/1392. Its the only option \

The code is thus:\
We need to import the aligned backbone, this is found by unzipping the backbone.sepp file\
```
qiime tools import \
  --input-path GG2_aligned_fullbackbone.fasta \
  --output-path GG2_aligned_fullbackbone.qza \
  --type 'FeatureData[AlignedSequence]'
```

Then we can process it\


Model 1: V123 with 27F/519R
```
qiime feature-classifier extract-reads \
  --i-sequences GG2_aligned_fullbackbone.qza \
  --p-f-primer AGAGTTTGATCMTGGCTCAG\
  --p-r-primer GWATTACCGCGGCKGCTG\
  --p-n-jobs 7 \
  --o-reads extracted_v123_backbone.qza
```

Model 2: V3 with 341/519
```
qiime feature-classifier extract-reads \
  --i-sequences GG2_aligned_fullbackbone.qza \
  --p-f-primer CCTAYGGGDBGCWSCAG\
  --p-r-primer GWATTACCGCGGCKGCTG\
  --p-n-jobs 7 \
  --o-reads extracted_v3_backbone.qza
```

Model 3: V34 region with primers 341/806.
```
qiime feature-classifier extract-reads \
  --i-sequences GG2_aligned_fullbackbone.qza \
  --p-f-primer CCTAYGGGDBGCWSCAG\
  --p-r-primer GGACTACNVGGGTHTCTAAT\
  --p-n-jobs 7 \
  --o-reads extracted_v34_backbone.qza
```
Model 4: V4 region with primers 515/806
```
qiime feature-classifier extract-reads \
  --i-sequences GG2_aligned_fullbackbone.qza \
  --p-f-primer GTGYCAGCMGCCGCGGTAA\
  --p-r-primer GGACTACNVGGGTHTCTAAT\
  --p-n-jobs 7 \
  --o-reads extracted_v4_backbone.qza
```
Model 5: V45 region with primers 515/926,
```
qiime feature-classifier extract-reads \
  --i-sequences GG2_aligned_fullbackbone.qza \
  --p-f-primer GTGYCAGCMGCCGCGGTAA\
  --p-r-primer CCGYCAATTYMTTTRAGTTT\
  --p-n-jobs 7 \
  --o-reads extracted_v45_backbone.qza
```
Model 6: V678 region: using primers 926/1392
```
qiime feature-classifier extract-reads \
  --i-sequences GG2_aligned_fullbackbone.qza \
  --p-f-primer CCTATCCCCTGTGTGCCTTGGCAGTCTCAGAAACTYAAAKGAATTGRCGG\
  --p-r-primer CGTATCGCCTCCCTCGCGCCATCAGACGGGCGGTGTGTRC\
  --p-n-jobs 7 \
  --o-reads extracted_v678_backbone.qza
```

SOOOOOO about all that, apparently feature-classifier extract-reads does not work for FeatureData[AlignedSequence]. RIP. Mother is maybe an option. lets try this one more time.

### MOTHER

Downloading is really easy. I'm using the windows version. 


Generic example. This is my first idea as to run. input the aligned backbone, the oligo primers and keep all the sequences.
```
pcr.seqs(fasta=GG2_aligned_fullbackbone.fasta, oligos=v123.oligos, nomatch=keep)
```
Where GG2_aligned_fullbackbone.fasta is the alligned greengenes full 16S region backbone and v3.oligos are the primers you use in the format [here](https://mothur.org/wiki/oligos_file/). While I'm adding links here the info on [pcr.seqs](https://mothur.org/wiki/pcr.seqs/)\
nomatch= keep keeps sequences that don't match to the primer set. In theory these sequences would therefore not be amplified by the PCR but I don't want to remove them on a poor justification such as that. \
 \
 \
HOWEVER, most sequences did not end up being a match. When I ran: (default on nomatch is to remove)
```
pcr.seqs(fasta=GG2_aligned_fullbackbone.fasta, oligos=v123.oligos)
```
Only 60 909 sequences passed! Approx. 1/6 of the sequences. This is likely because I required exact primer matching to the er well primers. This is no worries however. Because from these 60 909 sequences its very easy to determine the extent of the V3 region from these primers as compared to the total alignment. Quite literally start counting dots from the left to get your start cut value and then count till the end of the sequence to get your end value. \
er by count I mean use notepad++\
in the first example from the v123 region, every sequence started 20 nucleotides from the left and ended at 555 nucleotides from the left 
We can then use direct measurements to get a final alignment with all the sequences
```
pcr.seqs(fasta=GG2_aligned_fullbackbone.fasta, start=20, end=555, nomatch=keep)
```
Except this doesn't work for some reason!!! So many sequences still get busted up. This is due to leading and trailing dots or something?? You can see others with this issue [here](https://forum.mothur.org/t/pcr-seqs-nomatch-keep-not-giving-expected-output/22308). The recommendation is to use chop.seqs. sounds good enough to me.
```
chop.seqs(fasta=GG2_aligned_fullbackbone.fasta, keep=front, countgaps=true, numbases=555)
```
```
chop.seqs(fasta=GG2_aligned_fullbackbone.chop.fasta, keep=back, countgaps=true, numbases=535)
```
then rename GG2_aligned_fullbackbone.chop.chop.fasta to something meaningfull.

PS. I spot checked this a couple times using the original PCR primer sequences. PS2. why in the second one you use numbases=535?? We are keeping bases from the back up to 20 bases from the front so its 555-20=535+1. \
 \
Sweet, now as they say: find what you liek and then do it on purpose \
 \
V3 with 341/519
30k sequences passed primer, 387-555
```
pcr.seqs(fasta=GG2_aligned_fullbackbone.fasta, oligos=v3.oligos)
chop.seqs(fasta=GG2_aligned_fullbackbone.fasta, keep=front, countgaps=true, numbases=555)
chop.seqs(fasta=GG2_aligned_fullbackbone.chop.fasta, keep=back, countgaps=true, numbases=168)
```
V34 region with primers 341/806.
99% sequences passed, 387-823
```
pcr.seqs(fasta=GG2_aligned_fullbackbone.fasta, oligos=v34.oligos)
chop.seqs(fasta=GG2_aligned_fullbackbone.fasta, keep=front, countgaps=true, numbases=823)
chop.seqs(fasta=GG2_aligned_fullbackbone.chop.fasta, keep=back, countgaps=true, numbases=436)
```
V4 region with primers 515/806
90% of seqs, 570-823
```
pcr.seqs(fasta=GG2_aligned_fullbackbone.fasta, oligos=v4.oligos)
chop.seqs(fasta=GG2_aligned_fullbackbone.fasta, keep=front, countgaps=true, numbases=823)
chop.seqs(fasta=GG2_aligned_fullbackbone.chop.fasta, keep=back, countgaps=true, numbases=254)
```
V45 region with primers 515/926,
570-959
```
pcr.seqs(fasta=GG2_aligned_fullbackbone.fasta, oligos=v45.oligos)
chop.seqs(fasta=GG2_aligned_fullbackbone.fasta, keep=front, countgaps=true, numbases=959)
chop.seqs(fasta=GG2_aligned_fullbackbone.chop.fasta, keep=back, countgaps=true, numbases=390)
```
V678 region: using primers 926/1392
AS is this primer had no matches, gonna allow pdiffs and rdiffs to be one

```
pcr.seqs(fasta=GG2_aligned_fullbackbone.fasta, oligos=v678.oligos, pdiffs =1, rdiffs=1)
chop.seqs(fasta=GG2_aligned_fullbackbone.fasta, keep=front, countgaps=true, numbases=XXX)
chop.seqs(fasta=GG2_aligned_fullbackbone.chop.fasta, keep=back, countgaps=true, numbases=XXX)
```

## UPP2

Okay! now we're onto something. You've successfully downloaded the aligned sequences and the tree. Now you need to use UPP2 to align your sequences onto the larger alignment of sequences from the tree. We're using UPP2 to do this bc cDEPP used UPP and UPP2 is more computationally efficient or something. 
```
https://github.com/gillichu/sepp
```
NOTE: This is a fork of the main sepp package and it is out of date excluding for UPP2 (presumably) so uhhh just dont use this repo to do other things too.\

Okay, from your dada2 output you have successfully created a fasta file containing all your ASV's. These could be anywhere along the 16S region; however, they are mostly in the V3/V4 region 

## DEPP
heres a link to their git: [depp](https://github.com/yueyujiang/DEPP)\
and git from the cdepp paper: [cdeep git](https://github.com/yueyujiang/dataset_cdepp/tree/main)\
\

Okay to use DEPP we need to 1) train DEPP on the greengenes2 tree with ASV sequence files and tree 2) then I can place our ASV files

You'll need to install DEPP and apples
```
wget https://tera-trees.com/data/depp/latest/depp_env.yml && conda env create -f depp_env.yml && rm depp_env.yml
```

```
conda activate depp_env
```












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





