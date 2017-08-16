# Description

**PECA-R** (**Rate**) is a model that separates estimation of rate parameters from absolute concentration data, approximating synthesis and degradation rates from via two assumptions. See manuscript for PECAplus for detailed descriptions. 

NOTE: if the data was derived from SILAC experiments, use PECA-pS instead. If one has SILAC data but wishes to use PECA-R for analysis, one has to derive 'artificial' absolute concentrations by summing over the two channels (e.g. heavy and light). 

NOTE: the degradation rates for each interval can be easily average over the entire time course and converted to half-lives using the following formula:

![](images/halfLife.gif), where  ![](images/lambda.gif)  is the average degradation rate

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

### Protein Concentration Data

The selected expression/numerical columns that should be used as 'artificial' protein concentrations.

Same order as [mRNA Data](#mrna-concentration-data). The number of columns should also match mRNA Data.

### Data Input Form 2

Specification for the data input form of Data 1 (default: Raw).

[Same as Data Input Form 1](#data-input-form-1)

## MCMC Parameters

PECA model parameters are estimated using a sampling-based algorithm called MCMC (Markov chain Monte Carlo), which requires the parameters below. All values should be positive integers.

### MCMC Burn-In

Defines the iterations to be thrown away at the beginning of MCMC run, i.e. the burn-in period (default: 1000).

### MCMC Thinning

Defines the interval in which iterations of MCMC are recorded (default: 10).

### MCMC Samples

Defines the total of number of post-burn-in samples to be recorded from MCMC (default: 1000).

# Output

The text column is the gene name column provided from [Gene Name Column](#gene-name-column)

The main/expression columns are the log_e transformed mRNA and SILAC data sets. 

The numeric columns contain: RX, DX, signedCPRX, where X is the dummy time point ranging from 0 to N-1, where N is # of time points, representing the index of the actual time points 

* RX is the synthesis rate for the time interval preceding the specified time point (e.g. if X = 1, then the interval is between time points 1 and 2)

* DX is the degradation rate for the time interval

* signedCPRX is the change point score for synthesis rates, where X is the interval between the time intervals above (e.g. if X=1, then the interval is between R0 and R1)

* signedCPDX is the change point score for degradation rates, where X is the interval between the time intervals above