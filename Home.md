

# Prerequisites

SMuRF depends on the output from the bcbio-nextgen _variant2_ workflow with the following options set in the bcbio-nextgen configuration YAML file: 

* ``mark_duplicates: true``
* ``recalibrate: false``
* ``realign: gatk``
* ``remove_lcr: false``
* ``variantcaller: [mutect2,freebayes,vardict,varscan]``

Furthermore, to ensure compatibility, make sure you are using the SMuRF software version that have been tested with a given bcbio-nextgen software version.

| SMuRF | Trained on bcbio-nextgen | Verified on bcbio-nextgen |
| ------------- | ------------- | --------- |
| v1.0  | v1.0.0 | v1.0.0 |
| v1.4  | v1.0.3 | v1.0.3 |

A new version of SMuRF trained/tested on bcbio-nextgen v1.0.3 will be released before mid July 2017.

# Running SMuRF 

See [vignette](http://rpubs.com/huangwt/SMuRFvignette)