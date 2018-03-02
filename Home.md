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

Obtain the tutorial data by [downloading it from the tutorial release page](https://github.com/STAR-Fusion/STAR-Fusion-Tutorial/releases/tag/v0.0.1), or you can obtain it using 'git' like so:

    # Optionally, obtain data set using git:
    % git clone https://github.com/STAR-Fusion/STAR-Fusion-Tutorial.git



## Software requirements

To run the full tutorial, you would need the following software installed (unless you use Docker (see below)):

* [STAR-Fusion](https://github.com/STAR-Fusion/STAR-Fusion/wiki)
* [STAR aligner](https://github.com/alexdobin/STAR)
* [Trinity](https://github.com/trinityrnaseq/trinityrnaseq/wiki)
* [GMAP](http://research-pub.gene.com/gmap/)
* [NCBI BLAST+](ftp://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/)

>Note, each tool above may have it's own additional software installation dependencies, such as samtools, jellyfish, salmon, etc...   It's easiest to just use our Docker image, if that's an option, as everything's already installed in it.

###  Using Docker

Our [trinityctat/ctatfusion](https://hub.docker.com/r/trinityctat/ctatfusion/) Docker image contains all the above tools and their dependencies.  If you have Docker installed, you can use it very effectively here.

    # First, cd into the STAR-Fusion-Tutorial directory (or whatever it's named in your download)
    # Then, run Docker like so:
    
    docker run --rm -it -v `pwd`:/data trinityctat/ctatfusion:latest bash

    # The above should put you into the Docker environment.  
    # Then go to the /data directory, where you'll find the tutorial data
    cd /data

## Preparing a CTAT Genome Lib

Using the Trinity CTAT ecosystem of tools requires a CTAT genome lib, which is effectively a resource package containing a target genome, reference annotations, and various meta data files that support fusion-finding.  Normally (outside of this tutorial context), you would use a pre-compiled CTAT genome lib provided to you (as indicated in the STAR-Fusion documentation). If you have a different target than the entire human genome, as is the case here, then we would need to build a custom CTAT fusion lib.

To build our custom tutorial-supporting CTAT genome lib, run the following along with using the provided tutorial data files: 

>Below, we refer to ${STAR_FUSION_HOME} as the path to the base installation directory for STAR-Fusion.   In the Docker image, this is set as an environmental variable, so you can refer to it directly as $STAR_FUSION_HOME.  If you're not using Docker, consider setting this as an environmental variable for convenience.  

    % ${STAR_FUSION_HOME}/FusionFilter/prep_genome_lib.pl \
            --genome_fa minigenome.fa \
            --gtf minigenome.gtf \
            --fusion_annot_lib CTAT_HumanFusionLib.mini.dat.gz

    # takes ~5 minutes

Running the above will create a 'ctat_genome_lib_build_dir/' directory and populate it with the reference data, perform blast searches to identify sequence similar sequences, and build some databases that will be leveraged by CTAT fusion tools.


 


