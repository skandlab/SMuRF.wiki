

# Prerequisites

SMuRF depends on the output from the bcbio-nextgen _variant2_ workflow with the following options set in the bcbio-nextgen configuration YAML file: 

* ``mark_duplicates: true``
* ``recalibrate: false``
* ``realign: gatk``
* ``remove_lcr: false``
* ``variantcaller: [mutect2,freebayes,vardict,varscan]``

Furthermore, to ensure compatibility, make sure you are using the SMuRF software version matching your bcbio-nextgen installation (e.g. version 1.0.2).

# Running SMuRF 

Information on running SMuRF.