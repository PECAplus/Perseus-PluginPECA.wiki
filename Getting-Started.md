# Contents

- [Getting PluginPECA](#getting-pluginpeca)
- [Quick Start with PECA Core](#quick-start-with-peca-core)
  - [Loading the Input Matrix](#loading-the-input-matrix)
  - [Run PECA Core](#run-peca-core)
- [Quick Start with PECA-pS](#quick-start-with-peca-ps)
  - [Loading the Input Matrix](#loading-the-input-matrix-1)
  - [Run PECA-pS](#run-peca-ps)

# Getting PluginPECA

Follow the instructions on [Perseus Download and Installation Guide](http://www.coxdocs.org/doku.php?id=perseus:common:download_and_installation) to install PERSEUS.

Follow the instructions on [PluginPECA Installation](https://github.com/PECAplus/Perseus-PluginPECA#installing) to install PluginPECA.

Confirm that PluginPECA has been successfully installed by checking whether the `PECA` button is available under `Processing`

![](https://github.com/PECAplus/Perseus-PluginPECA/wiki/images/PECAButton.png)

# Quick Start with PECA Core

A quick start guide for **PECA Core** using [Sample Files](https://github.com/PECAplus/Perseus-PluginPECA/tree/master/Samples#peca-core-parameters) (also applies in a similar way to **PECA-N**, differing in that the GSA parameters and an extra `Edge File` parameter are required for PECA-N).

## Loading the Input Matrix

1. Select `Generic Matrix Upload` under `Load`  

![](https://github.com/PECAplus/Perseus-PluginPECA/wiki/images/genericUpload.png)

2. Select the file path of `N_Sample.txt` for `File` option

3. Insert the `ENSG` column under `Text` columns and insert the rest of the columns (i.e. R1t0, R1t0.5, ..., LFQ.intensity.8_30h_RS3) under `Main` columns.

4. Press `OK`

![](https://github.com/PECAplus/Perseus-PluginPECA/wiki/images/getInputCore.png)

## Run PECA Core

1. Select `PECA Core` under `PECA` button

![](https://github.com/PECAplus/Perseus-PluginPECA/wiki/images/selectPECACore.png)

2. Fill out the PECA Core Parameters based on the [Sample Parameters for PECA Core](https://github.com/PECAplus/Perseus-PluginPECA/tree/master/Samples#peca-core-parameters)

![](https://github.com/PECAplus/Perseus-PluginPECA/wiki/images/coreparameters1.png)
![](https://github.com/PECAplus/Perseus-PluginPECA/wiki/images/coreparameters2.png)

3. Press 'OK' to start running.  
NOTE THAT If you have any anti-virus software running, you might be prompted to give access to `peca.exe`, `fdr.exe` and `gsa.exe`. Please grant access to all of them.

4. At the end of the processing, you will obtain two output matrices (if GSA Analysis option has been selected) as described by [Output](https://github.com/PECAplus/Perseus-PluginPECA/wiki/PECA-Core#output).  
The left output matrix is [General Output](https://github.com/PECAplus/Perseus-PluginPECA/wiki/PECA-Core#general-output) and the right output matrix is [GSA Output](https://github.com/PECAplus/Perseus-PluginPECA/wiki/PECA-Core#gsa-output-if-gsa-had-been-checked)

![](https://github.com/PECAplus/Perseus-PluginPECA/wiki/images/coreoutput.png)

# Quick Start with PECA-pS

A quick start guide for **PECA-pS** using [Sample Files](https://github.com/PECAplus/Perseus-PluginPECA/tree/master/Samples#peca-ps-parameters) (also applies in a similar way to **PECA-R**, differing in Data Input Form parameters that there is only one protein expression series for R as described [here](https://github.com/PECAplus/Perseus-PluginPECA/wiki/PECA-R#protein-expression-data)).
 
## Loading the Input Matrix

1. Select `Generic Matrix Upload` under `Load`  

![](https://github.com/PECAplus/Perseus-PluginPECA/wiki/images/genericUpload.png)

2. Select the file path of `pS_Sample.txt` for `File` option

3. Insert the `Gene_Group` column under `Text` columns and insert the rest of the columns (i.e. R1_LPS_0h, R1_LPS_01h, ..., HL_LPS_R2_12h) under `Main` columns.

4. Press `OK`

![](https://github.com/PECAplus/Perseus-PluginPECA/wiki/images/getInputPS.png)

## Run PECA-pS

1. Select `PECA-pS` under `PECA` button

![](https://github.com/PECAplus/Perseus-PluginPECA/wiki/images/selectPECAPS.png)

2. Fill out the PECA-pS Parameters based on the [Sample Parameters for PECA-pS](https://github.com/PECAplus/Perseus-PluginPECA/tree/master/Samples#peca-ps-parameters)

![](https://github.com/PECAplus/Perseus-PluginPECA/wiki/images/psparameters1.png)
![](https://github.com/PECAplus/Perseus-PluginPECA/wiki/images/psparameters2.png)
![](https://github.com/PECAplus/Perseus-PluginPECA/wiki/images/psparameters3.png)

3. Press 'OK' to start running.  
NOTE THAT If you have any anti-virus software running, you might be prompted to give access to `peca.exe`, `fdr.exe` and `gsa.exe`. Please grant access to all of them.

4. At the end of the processing, you will obtain one output matrices (if GSA Analysis option has not been checked) as described by [Output](https://github.com/PECAplus/Perseus-PluginPECA/wiki/PECA-pS#output).  
![](https://github.com/PECAplus/Perseus-PluginPECA/wiki/images/psoutput1.png)

If GSA Analysis option has been selected, you will obtain three output matrices.  

The left output matrix is [General Output](https://github.com/PECAplus/Perseus-PluginPECA/wiki/PECA-pS#general-output), the middle output matrix is [GSA Output on Synthesis Rates](https://github.com/PECAplus/Perseus-PluginPECA/wiki/PECA-pS#gsa-output-if-gsa-had-been-checked) and the right output matrix is [GSA Output on Degradation Rates](https://github.com/PECAplus/Perseus-PluginPECA/wiki/PECA-pS#gsa-output-if-gsa-had-been-checked)

![](https://github.com/PECAplus/Perseus-PluginPECA/wiki/images/psoutput2.png)