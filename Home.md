Welcome to the GSEXP wiki!

## Descriptions

## Files and formats


## Tool commands and options
### Analysis modules
* **SigFreq**  
  
  Fixed-frequency based signature profiling module. This module uses fixed frequency-based brackets to determine the signature category of each sample group. This analytic module provides the most straightforward and intuitive result on characteristic genetic variants that sets certain sample groups apart from others. Typically, higher stringency of the frequency brackets brings higher specificity at the risk of losing sensitivity. We recommend users to start signature analyses with this module especially when fewer prior information is known about the signature enrichment pattern of the cohort being studied.
  
  options:

  *--group-num*	Number of groups included for shared signature discovery. For example, when set as one, the tool searches for signatures exclusively owned by a single sample group. When set as two, the tool searches for signatures exclusively shared by all samples from two different sample groups. The default value is one.

  *--tar-lower*	Target group lower signature variant frequency boundary. The default value is set at 0.5.

  *--tar-upper*	Target group upper signature variant frequency boundary. The default value is set at 1.0.

  *--ref-lower*	Reference group lower non-signature variant frequency boundary. The default value is set at 0.0.

  *--ref-upper*	Reference group upper non-signature variant frequency boundary. The default value is set at 0.5.

  *--flip*	By default, the tool set variant alleles as candidate signature alleles. Users need to invoke this option to evaluate the signature candidacy of the reference allele.

* **SigMl**
  
  Machine learning based signature profiling module. This module evaluates the cross-group distribution pattern of candidate signature variants from repetitive independent subsampling and learns the optimized classification boundary using the signature profile generated with fixed-frequency based profiling module under stringent frequency constraints. 

  options:

  *--subsample-frac*	Fraction of subsamples used for training the classification boundary. The default value is set at 1.0. 

  *--subsample-run*	Number of subsampling runs to perform for the training of classification boundary. The default value is set at 10.

  *--subsample-seed*	Random seed used for subsampling. The default value is set as “123”.

  *-o-likelihood*	Name of output likelihood table file per locus and per group.

  *--group-num*	Number of groups included for shared signature discovery. For example, when set as one, the tool searches for signatures exclusively owned by a single sample group. When set as two, the tool searches for signatures exclusively shared by all samples from two different sample groups. The default value is one.

  *--tar-lower*	Target group lower signature variant frequency boundary. The default value is set at 0.5.

  *--tar-upper*	Target group upper signature variant frequency boundary. The default value is set at 1.0.

  *--ref-lower*	Reference group lower non-signature variant frequency boundary. The default value is set at 0.0.

  *--ref-upper*	Reference group upper non-signature variant frequency boundary. The default value is set at 0.5.


* **SigLh**  

  Likelihood based signature profiling module. This module uses pre-determined likelihood value 
as the classification boundary to determine if a sample group is either a signature-carrying group or non-signature-carrying group. This module requires a pre-learned likelihood value as the additional input.

  options:

  *--lh-thres* Pre-determined average likelihood threshold for signature profiling (typically obtained from other training process).

  *--flip* By default, the tool set variant alleles as candidate signature alleles. Users need to invoke this option to evaluate the signature candidacy of the reference allele.

  *-o-likelihood* Output likelihood table file per locus and per group.

* **Dist** 

  Output per-group variant frequency for all involved group. This module solely serves the purpose of printing out the frequency of variant-carrying individuals within each sample group across the genome for potential customized secondary analysis.



### Generic options

* **I/O options**

  *-p*	Sample labeling file for group information.

  *-I*	Input variant call file.

  *-o*	Output file for the analysis. In most cases, this will be the signature profiling results from corresponding analysis modules.

  *-d*	Sample-specific depth threshold file for variant filtering.

  *-t* 	Number of cores to use for multi-threading enabled analysis modules.

* **Filter options**

  *--min-depth*	Minimum read depth for a variant to be included in the analysis. When invoked along with a valid sample-specific depth threshold file, the ultimate filter threshold will be set as the smaller one of the two. This is a sample-level filter.

  *--min-sample*	Minimum number of valid samples allowed for inclusion of each sample group. The default value is set as three if not specified. This is a group-level filter.

  *--min-tar*	Minimum number of valid samples allowed for a sample group to be qualified as a valid candidate signature-carrying group. This option overwrites the “min-sample” option when invoked together. This is a group-level filter.

  *--min-ref*	Minimum number of valid samples allowed for a sample group to be qualified as a valid candidate non-signature-carrying group. This option overwrites the “min-sample” option when invoked together. This is a group-level filter.

  *--min-total-sample*	Minimum number of total valid samples for a locus to be qualified as a candidate signature locus. This is locus-level filter.

  *--var-type*  Target variant category to include in the current analysis. Available options include biSNP(bi-allelic SNP), biINDEL(bi-allelic INDEL), multiSNP(multi-allelic SNP), multiINDEL(multi-allelic INDEL) and OTHER.

  *--ann-flag*	Target annotation flag for a locus to be considered as a candidate locus. When invoked, the tool will search the annotation field of each variant locus and qualify locus with a matched pattern with the specified flag as candidate signature locus. This is a locus-level filter.

## Pipeline integration with nextflow
