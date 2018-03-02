# Tutorial for the CTAT Fusion Toolkit, leveraging STAR-Fusion, FusionInspector, and Trinity

The [Trinity Cancer Transcriptome Analysis Toolkit (CTAT)](https://github.com/NCIP/Trinity_CTAT/wiki) includes a suite of tools focused on identifying and characterizing fusion transcripts in cancer.  The tools and comprehensive workflow for fusion study via Trinity CTAT is illustrated below:

<img src="images/TrinityCTAT-Fusion_overview.png" />

Tools leveraged within CTAT include [STAR-Fusion](https://github.com/STAR-Fusion/STAR-Fusion/wiki), [FusionInspector](https://github.com/FusionInspector/FusionInspector/wiki), and [Trinity](https://github.com/trinityrnaseq/trinityrnaseq/wiki). The tutorial below demonstrates the use of each of these utilities in identifying and characterizing cancer fusion transcripts.  Note that the STAR-Fusion software incorporates FusionInspector and several companion utilities that will be used for fusion analysis. 

The Trinity CTAT Fusion workflow involves first running STAR-Fusion to identify candidate fusion transcripts based on discordant read alignments.  Predicted fusions are then 'in silico validated' using FusionInspector, which performs a more refined exploration of the candidate fusion transcripts, runs Trinity to de novo assemble fusion transcripts from the RNA-Seq reads, and provides the evidence in a suitable format to facilitate visualization.  Predicted fusions are annotated according to prior knowledge of fusion transcripts relevant to cancer biology (or previously observed in normal samples and less likely to be relevant to cancer), and assessed for the impact of the predicted fusion event on coding regions, indicating whether the fusion is in-frame or frame-shifted along with combinations of domains that are expected to exist in the chimeric protein.

## Tutorial Data

The tutorial includes a small data set that can be leveraged using modest computational resources, so it should run on a any hardware having at least 4G of RAM (so suitable for most contemporary personal computing machines).  The tutorial data consists of the following files:

    Genome data:
        minigenome.fa    : small genome sequence consisting of ~750 genes.
        minigenome.gtf   : transcript structure annotations for these genes.

    RNA-Seq data:
        rnaseq_1.fastq.gz :  RNA-Seq read 1 data ('left' read)
        rnaseq_2.fastq.gz :  RNA-Seq read 2 data ('right' read)

    Meta data:
        CTAT_HumanFusionLib.mini.dat.gz : a small fusion annotation library




