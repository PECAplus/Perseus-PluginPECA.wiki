# Description

PECA-N (Network) module is modified from PECA to incorporate user-provided biological network data into the inference of rate parameter changes in co-regulated genes, where it is assumed that functionally related genes tend to be co-regulated along the time course. 

# Parameters

## Working Directory

See [PECA Core Working Directory](#heading=h.w6ot40ipphv0)

## About Data

See [PECA Core About Data](#heading=h.blj4i5lwm1ul)

## Smoothing

See [PECA Core Smoothing](#heading=h.cr5s5co06zir)

## Module Info

Specifies info about the user-provided biological network data. Similar to PECA with GSEA option checked, time-dependent functional enrichment analysis will be performed on the output matrix and a similar additional resulting matrix will be produced.

### Function Annotation File

See [PECA Core Function Annotation File](#heading=h.h15d9tpk94k9)

### Minimum Size of Pathways

Specifies the minimum number of significant genes needed in a pathway for it to be considered (default 1). The value should be a non-negative integer.

### Maximum Size of Pathways

Specifies the maximum number of genes needed in a pathway for it to be considered (default 20). The value should be a non-negative integer.

### Enrichment Analysis FDR Cutoff

See [PECA Core Enrichment Analysis FDR Cutoff](#heading=h.jzksf2s7d0z8)

### Minimum % of Genes to Consider a Pathway

See [PECA Core Minimum % of Genes to Consider a Pathway](#heading=h.40in8e6uzeqm)

### Minimum Number For Hypothesis Testing

See [PECA Core Minimum Number For Hypothesis Testing](#heading=h.ol9sgf47cfoj)

## Select Data

See [PECA Core Select Data](#heading=h.c2xc5jtnr1va)

## MCMC Parameters

See [PECA Core MCMC Parameters](#heading=h.re4q74rpxfs4)

# Output

Produces two matrices as output:

> <sub>1. See [PECA Core General Output](#heading=h.t8d5f1ehsoyd)

> <sub>2. Enrichment Analysis Matrix (contains an extra GO_EdgeCount column compared to PECA Core Enrichment Analysis Matrix):

For matrix 2:

The text column contains: the gene name column provided from [Gene Name Column](https://docs.google.com/document/d/1v46yjeTMdryhBfDTc_f8ixbqk1OojArlNT7zquf8AUk/edit#heading=h.ftah2ydkxo03), GO_name, GO_id

> <sub>*GO_name is the name of the Gene Ontology*

> <sub>*GO_id is the ID of the Gene Ontology*

The numeric columns contain: MaxSig(Up), MaxSig(Down), Max(Both), GO_size, GO_size_background, GO_EdgeCount, Up(X), Down(X), Sig(X), where X is the interval between the time intervals corresponding to signedCPSX

> <sub>*MaxSig(Up) is the maximum value of -log_10(Up(X)) for all X*

> <sub>*MaxSig(Down) is the maximum value of -log_10(Down(X)) for all X*

> <sub>*Max(Both) is the maximum value of -log_10(Sig(X))for all X*

> <sub>*GO_size is the number of genes in the pathway*

> <sub>*GO_size_background is the number of genes in the pathway that appears in the experimental data*

> <sub>*GO_EdgeCount is the sum of the number of outward edges from all the pathways considered for the given gene* 

> <sub>*Up(X) is the p-value calculated from the number of up-regulated genes*

> <sub>*Down(X) is the p-value calculated from the number of down-regulated genes*

> <sub>*Sig(X) is the p-value calculated from the number of up and down-regulated genes*

The output format is almost the same as PECA Core, but the values are different since PECA-N incorporates biological network data when inferring rate parameter changes.