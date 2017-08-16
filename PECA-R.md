# Description

**PECA-R** (**Rate**) is a model that separates estimation of rate parameters from absolute concentration data, approximating synthesis and degradation rates from via two assumptions. See manuscript for PECAplus for detailed descriptions. 

NOTE: if the data was derived from SILAC experiments, use PECA-pS instead. If one has SILAC data but wishes to use PECA-R for analysis, one has to derive 'artificial' absolute concentrations by summing over the two channels (e.g. heavy and light). 

NOTE: the degradation rates for each interval can be easily average over the entire time course and converted to half-lives using the following formula:

XXX

# Parameters

## Working Directory

Specifies the directory where input files, output matrices and plots produced by PECA will be saved. It can be specified manually by typing in the path or the folder can be provided by using the "Select" button. 

## About the Data

### Time Points

Specification of the time points in the datasets(default: 0 1 2 4 6 9 12). Time points can be in any units such as, minutes or hours, but units need to be the same across the entire list. They should be all numeric values, each separated by a whitespace.

### Number of Replicates

Specification of the number of replicates in the datasets for mRNA data and label-free proteomics data (default: 1)

## Smoothing

If checked, Gaussian Process (GP) smoothing will be applied to the datasets (default: unchecked).

### Gaussian Process Variance Parameter 

Determines the variation of values from the mean (default 2.0). A small value will result in the function values changing quickly.

### Gaussian Process Scale Parameter

Scaling factor that determines the smoothness of the curve (default 1.0). A small value will result in a function that stays close to the mean value.

## Select Data

### Gene Name Column

The selected text column will be used as the gene ID identifiers in PECA analysis (default: first text column).

### mRNA Concentration Data

The selected expression/numerical columns that should be used as mRNA data.

*The columns should be ordered by timepoints and then by replicate*

*Order*:
* time point 1 replicate 1
* … 
* time point N replicate 1
* time point 1 replicate 2
* …
* time point N replicate 2

### Data Input Form 1 

Specification for the data input form of Absolute mRNA Concentration Data, i.e. what data transformation has been applied already (default: Raw). 

* Raw: unprocessed, untransformed data.

* ln: log_e transformed data.

* log_2: log_2 transformed data.

* log_10: log_10 transformed data.

* log_custom: log_X transformed data, where X is a specified positive real value

### Protein Concentration Data //ask

The selected expression/numerical columns that should be used as 'artificial' protein concentrations.

Same order as [mRNA Data](#mrna-concentration-data). The number of columns should also match mRNA Data.

### Data Input Form 2

Specification for the data input form of Data 1 (default: Raw).

[Same as Data Input Form 1](#heading=h.oibjx0e2q5o6)

## MCMC Parameters

See [PECA Core MCMC Parameters](#heading=h.re4q74rpxfs4)

# Output

See [PECA-pS Output](#heading=h.ipg2h2o8u820)