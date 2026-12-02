# Introduction

Hey welcome to the first project from my PhD. It's called Taiga in G Major cause It's a meta-analysis on global boreal forest microbial community structure. It was originally much smaller in scope (called podzols in G minor) so I had to up the name!. Here is the home page. I will try to organize all my code chunks here to create a meaningful flow through of ideas and processing goals; however, I'm mostly doing this for myself so I can look back and remember what I did ...so why are you here?

# Organization of code and sub-goals

Goal 1: Download metadata off of NCBI\
 \
Goal 2: Process metadata in R and select for abstracts manually\
 \
Goal 2: Download files off of ENA/NCBI\
 \
Goal 3: Process files with DADA2 to create an ASV table\
 \
Goal 4: Assign taxonomy to ASVs\
\
Originally I wanted to use phylogenetic placement to assign taxonomy, but this became too too much computing power. Some notes on my attempt on this can be found here: [[Assigning taxonomy with MaLiAmPi]] \
I then Assigned taxonomy with MAPseq, from this I have created reference tree mapping based OTUs. I will use the reference sequences to create a phylogenetic tree [[Phylogenetic tree mapping]]

Goal 5: Bootstrapping metadata!
- We need metadata from our lat long coordinates, lets go get it in this handy R script

 \
Goal X: Generic analysis across biomes\
 \
Goal X: Complicated ecological analysis\



# code blocks

[[Assigning taxonomy with MaLiAmPi]]
