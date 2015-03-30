# Comparison of H3K27ac profile and H3K4me1 profile in region chr7:61968807­61969730

## Introduction 

Highly active enhancer regions are thought to be important for the cell fate (Andersson et al. 2014, FANTOM5 consortium, Hnisz et al. 2013). Highly active enhancers regions have been selected in GM12878 cells. Similarity of ChIP-seq profiles has been tested using two histone post-transcriptional modifications linked to highly active enhancers H3K27ac (DCC accession: ENCFF000ASG) and H3K4me1 (DCC accession: ENCFF000ARY) from the Encyclopedia of DNA Elements (ENCODE) data (Dunham I et al. 2012). Accordingly with the literature, similarity between the profiles of these two histone marks has been identified.

### 1. Loading _similaRpeak_ package

First, the _similaRpeak_ package must be loaded.

     library(similaRpeak)

### 2. Loading profiles data

A region, chr7:61968807-61969730, shows interesting profiles for both histones.

Let's load the data for this region:

     data(chr7Profiles)
     str(chr7Profiles)
     ## List of 1
     ##  $ chr7.61968807.61969730:List of 2
     ##   ..$ H3K27ac: num [1:924] 31 31 31 31 30 29 27 24 24 26 ...
     ##   ..$ H3K4me1: num [1:924] 319 317 310 300 284 274 259 257 258 253 ... 




## References

Andersson R, Gebhard C, Miguel-Escalada I, Hoof I, Bornholdt J, et al. (2014) An atlas of active enhancers across human cell types and tissues. Nature, 507(7493), 455-461.

Dunham I, Kundaje A, Aldred SF, et al. An integrated encyclopedia of DNA elements in the human genome. Nature. 2012 Sep 6;489(7414):57-74.

Forrest AR, Kawaji H, Rehli M, Baillie JK, de Hoon MJ, et al. (2014) A promoter-level mammalian expression atlas. Nature, 507(7493):462-470.

Hnisz D, Abraham BJ, Lee TI, Lau A, Saint-André V, et al. (2013) Super-enhancers in the control of cell identity and disease. Cell, 155(4), 934-947.