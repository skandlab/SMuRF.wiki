### Introducing SMuRF 3.0

_Machine learning-based R package for consensus somatic mutation prediction_

**STRELKA2 - MUTECT2 - FREEBAYES - VARDICT - VARSCAN**

_______________________________________________________________

#### Introduction

SMuRF 3.0.0 incorporates the output of 5 somatic variant callers from the bcbio-nextgen 1.2.9 pipeline. Users without access to Strelka2 outputs may download SMuRF v1.6.4 [here](https://github.com/skandlab/SMuRF/releases/tag/SMuRFv1.6.4).

</br>

#### Updates

- Compatible with bcbio-nextgen 1.2.9 pipeline

</br>


</br>

![Fig.1](https://github.com/EvaPang2022/SMuRF_image/blob/main/icgc20.png?raw=true)

</br>
</br>

**Performance of SMuRF 3.0**. Precision-recall profiles for individual somatic mutation callers and SMuRF evaluated on SNV and INDELs using 20% withheld test data. SMuRF models were trained on 80% matched tumour-normal WGS data from a chronic lymphocytic leukemia (CLL) patient and a medulloblastoma (MB) patient [(Alioto _et al._, Nat. Comms 2015)](https://www.nature.com/articles/ncomms10001). To generate variations in sequencing coverage and tumour purity, noise was injected into the training and testing data; 1: normal samples down-sampled to 30x coverage, 2: lowered purity tumour samples spiked in with either 12x, 30x and 42x normal reads respectively (80%, 50% and 30% purity).

</br>

#### DREAM Benchmarks

- Benchmark using independent data from the DREAM Somatic Mutation Challenge [(Ewing _et al._, Nat. Methods 2015)](https://www.nature.com/articles/nmeth.3407) shows that SMuRF 3.0 performs better than MuTect2, Strelka2, VarScan, VarDict and FreeBayes.
</br>

![Fig.3](https://github.com/EvaPang2022/SMuRF_image/blob/main/Slide1.PNG?raw=true)

![Fig.1](https://github.com/EvaPang2022/SMuRF_image/blob/main/Slide2.PNG?raw=true)

![Fig.2](https://github.com/EvaPang2022/SMuRF_image/blob/main/Slide3.PNG?raw=true)

**Legend**: SMuRF-3.0 (red), SMuRF-v2.0.12 (black)

</br>
