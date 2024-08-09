Welcome to the GSEXP wiki!


## Tool commands and options


### Generic I/O options
* *-p*	Sample labeling file for group information.
* *-I*	Input variant call file (VCF).
* *-o*	Output file for the analysis. In most cases, this will be the signature profiling results from corresponding analysis modules.
* *-d*	Sample-specific depth threshold file for variant filtering.
* *-t* 	Number of cores to use for multi-threading enabled analysis modules.

### Generic filter options
* *--min-depth*	Minimum read depth for a variant to be included in the analysis. When invoked along with a valid sample-specific depth threshold file, the ultimate filter threshold will be set as the smaller one of the two. This is a sample-level filter.

* *--min-sample*	Minimum number of valid samples allowed for inclusion of each sample group. The default value is set as three if not specified. This is a group-level filter.

* *--min-tar*	Minimum number of valid samples allowed for a sample group to be qualified as a valid candidate signature-carrying group. This option overwrites the “min-sample” option when invoked together. This is a group-level filter.

* *--min-ref*	Minimum number of valid samples allowed for a sample group to be qualified as a valid candidate non-signature-carrying group. This option overwrites the “min-sample” option when invoked together. This is a group-level filter.

* *--min-total-sample*	Minimum number of total valid samples for a locus to be qualified as a candidate signature locus. This is locus-level filter.

* *--ann-flag*	Target annotation flag for a locus to be considered as a candidate locus. When invoked, the tool will search the annotation field of each variant locus and qualify locus with a matched pattern with the specified flag as candidate signature locus. This is a locus-level filter.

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