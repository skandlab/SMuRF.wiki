### Introducing SMuRF 2.0

_Machine learning-based R package for enhanced somatic mutation prediction_

**STRELKA2 - MUTECT2 - FREEBAYES - VARDICT - VARSCAN**

_______________________________________________________________

#### Introduction

_New year, new me._ SMuRF 2.0 incorporates the output of 5 vcf callers from the latest bcbio-1.1.5 nextgen pipeline. Strelka2 is added to SMuRF 2.0 to provide higher sensivity and overall accuracy of the somatic mutations. Users without access to Strelka2 outputs may download SMuRF v1.6.4 [here](https://github.com/skandlab/SMuRF/releases/tag/SMuRFv1.6.4).

</br>

#### Upgrades

- bcbio-1.1.5 nextgen is updated from GenomeAnalysisToolkit (GATK)3 to [GATK4](https://gatk.broadinstitute.org/hc/en-us/articles/360036896772--Tool-Documentation-Index) introducing industry-standard best practices in SNP and indel discovery. New features and filters in this pipeline changes the final output in your vcf files.

- Strelka2 [(Kim _et al._ Nat Methods 2018)](https://www.nature.com/articles/s41592-018-0051-x) is a new and sensitive variant caller added to the bcbio pipeline. 

- SMuRF 2.0 requires an updated version of the h2o package (3.26.0.7 and above) to properly load the pre-trained SNV and indel models. Productionizing of the models reduces the dependency on specific h2o versions.

- Save and re-process your SMuRF output easily with the new embedded functions to quickly generate results for multiple test samples.

</br>

#### Enhanced somatic mutation calling
 
- SMuRF's pre-trained models undergo hyper-parameter optimization where its performance is estimated via 5-fold cross-validation on a validation dataset. 

- GATK4 improves the recall in both SNV and indel prediction (v1.6:GATK3, v2.0-4caller:GATK4).

- New essential features from Strelka2 are incorporated into SMuRF's training models. Strelka2's features further improves the performance of SMuRF 2.0 by providing a higher sensitivity of the detection of the somatic mutations. (v2.0-4caller, v2.0-5caller)

</br>

![Fig.1](https://github.com/tyler5huang/images/blob/master/smurf-v2-PR-curve-2.png)

</br>

#### DREAM Benchmarks

- Benchmark using independent data from the DREAM Somatic Mutation Challenge (artificial tumor data) show that SMuRF 2.0 continue to perform optimally or better (DREAM1 & DREAM2) than SMuRF v1.6  [(Ewing _et al._, Nat. Methods 2015)](https://www.nature.com/articles/nmeth.3407)

- We will continue to perform internal benchmarks on validated datasets (deep/targeted sequencing) to fine-tune SMuRF's training models.

</br>

![Fig.2](https://github.com/tyler5huang/images/blob/master/smurf-v2-DREAM-curve.png)

**Legend**: SMuRF-2.0 (red), SMuRF-v1.6 (blue)

</br>

#### SMuRF 2.0 release date

- Beta testing: _Mar 2020_
- Rollout: _April 2020_
