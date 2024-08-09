Welcome to the GSEXP wiki!


## Tool commands and options


### Generic I/O options
* -p
* -i
* -o
* -d
* -t 

### Generic filter options
* -min-sample
* -min-depth
* -min-tar
* -min-ref
* -min-total-sample
* -ann-flag

### Analysis modules
* **SigFreq**
  
  options:

  --group-num

  --tar-lower

  --tar-upper

  --ref-lower

  --ref-upper

  --flip

* **SigMl**

  options:

  --subsample-frac

  --subsample-run

  --subsample-seed

  -o-likelihood

  --group-num

  --tar-lower

  --tar-upper

  --ref-lower

  --ref-upper


* **SigLh**  

  Likelihood based signature profiling module. This module uses pre-determined likelihood value 
as the classification boundary to determine if a sample group is either a signature-carrying group or non-signature-carrying group. This module requires a pre-learned likelihood value as the additional input.

  options:

  *--lh-thres* Pre-determined average likelihood threshold for signature profiling (typically obtained from other training process).

  *--flip* By default, the tool set variant alleles as candidate signature alleles. Users need to invoke this option to evaluate the signature candidacy of the reference allele.

  *-o-likelihood* Output likelihood table file per locus and per group.

* **Dist** 

  Output per-group variant frequency for all involved group. This module solely serves the purpose of printing out the frequency of variant-carrying individuals within each sample group across the genome for potential customized secondary analysis.