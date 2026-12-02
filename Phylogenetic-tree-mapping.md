# Introduction
Hi, nothing is every easy isn't it? Once you learn how to do this properly, you feel like you _have_ to do them properly. Alas here I will try again. \
We have assigned taxonomy with MAPSeq which uses reference tree OTU matching. This means each OTU has a representative sequence. we _could_ just use fasttree or similar to make reference tree and call it good. But when have I ever been smart

# So whats the plan?
1) Align sequences with Greengenes using UPP2
\
2) Use pre-existing trained models to use cDEPP to create a distance matrix
\
3) Use APPLEs or something to assigned sequences to the tree
\
4) done?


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


## UPP2

Okay! now we're onto something. You've successfully downloaded the aligned sequences and the tree. Now you need to use UPP2 to align your sequences onto the larger alignment of sequences from the tree. We're using UPP2 to do this bc cDEPP used UPP and UPP2 is more computationally efficient or something. 
```
https://github.com/gillichu/sepp
```
NOTE: This is a fork of the main sepp package and it is out of date excluding for UPP2 (presumably) so uhhh just dont use this repo to do other things too.\

[[UPP2]]

