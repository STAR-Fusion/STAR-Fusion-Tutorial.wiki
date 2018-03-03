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

## Predict Fusions Using STAR-Fusion

Run STAR-Fusion to predict fusions like so:

    % ${STAR_FUSION_HOME}/STAR-Fusion \
           --left_fq rnaseq_1.fastq.gz \
           --right_fq rnaseq_2.fastq.gz \
           --genome_lib_dir ctat_genome_lib_build_dir 

    # takes a couple minutes

By default, the outputs are written to a subdirectory 'STAR-Fusion_outdir', where you'll find the two primary output files:

    star-fusion.fusion_predictions.tsv  # fusion predictions including the identity of all evidence reads
    star-fusion.fusion_predictions.abridged.tsv # shortened version of the above, lacking the voluminous read identities

Take a look at the format of the abridged output file:

    % head head STAR-Fusion_outdir/star-fusion.fusion_predictions.abridged.tsv  | column -t 

```
#FusionName            JunctionReadCount  SpanningFragCount  SpliceType           LeftGene                     LeftBreakpoint        RightGene      RightBreakpoint       LargeAnchorSupport  FFPM      LeftBreakDinuc  LeftBreakEntropy  RightBreakDinuc  RightBreakEntropy  annots
TATDN1--GSDMB          81                 126                ONLY_REF_SPLICE      TATDN1^TATDN1                minigenome:6584842:-  GSDMB^GSDMB    minigenome:2142920:-  YES_LDAS            282.2894  GT              1.9219            AG               1.5628             ["CCLE","Klijn_CellLines","FA_CancerSupp","ChimerPub","INTRACHROMOSOMAL[minigenome:4.40Mb]"]
TATDN1--GSDMB          30                 126                ONLY_REF_SPLICE      TATDN1^TATDN1                minigenome:6584842:-  GSDMB^GSDMB    minigenome:2138981:-  YES_LDAS            212.7398  GT              1.9219            AG               1.9086             ["CCLE","Klijn_CellLines","FA_CancerSupp","ChimerPub","INTRACHROMOSOMAL[minigenome:4.40Mb]"]
ACACA--STAC2           31                 42                 ONLY_REF_SPLICE      ACACA^ACACA                  minigenome:1869270:-  STAC2^STAC2    minigenome:2067875:-  YES_LDAS            99.5513   GT              1.9656            AG               1.9656             ["ChimerSeq","CCLE","Klijn_CellLines","FA_CancerSupp","INTRACHROMOSOMAL[minigenome:0.07Mb]","LOCAL_REARRANGEMENT:-:[69422]"]
CCDC6--RET             28                 14                 ONLY_REF_SPLICE      CCDC6^CCDC6                  minigenome:609384:-   RET^RET        minigenome:490475:+   YES_LDAS            57.2761   GT              1.8892            AG               1.8323             ["ChimerSeq","ChimerKB","FA_CancerSupp","Cosmic","Mitelman","ChimerPub","HaasMedCancer","Larsson_TCGA","YOSHIHARA_TCGA","INTRACHROMOSOMAL[minigenome:0.08Mb]","LOCAL_INVERSION:-:+:[82786]"]
BCAS4--BCAS3           8                  84                 ONLY_REF_SPLICE      BCAS4^BCAS4                  minigenome:4187310:+  BCAS3^BCAS3    minigenome:2490128:+  NO_LDAS             125.4619  GT              1.6402            AG               1.9899             ["ChimerPub","ChimerSeq","chimerdb_pubmed","CCLE","FA_CancerSupp","INTRACHROMOSOMAL[minigenome:1.68Mb]"]
BCAS4--BCAS3           4                  84                 ONLY_REF_SPLICE      BCAS4^BCAS4                  minigenome:4187310:+  BCAS3^BCAS3    minigenome:2485565:+  NO_LDAS             120.0071  GT              1.6402            AG               1.3996             ["ChimerPub","ChimerSeq","chimerdb_pubmed","CCLE","FA_CancerSupp","INTRACHROMOSOMAL[minigenome:1.68Mb]"]
RPS6KB1--SNF8          18                 21                 ONLY_REF_SPLICE      RPS6KB1^RPS6KB1              minigenome:2354713:+  SNF8^SNF8      minigenome:2265737:-  YES_LDAS            53.185    GT              1.3753            AG               1.8323             ["Klijn_CellLines","FA_CancerSupp","ChimerSeq","CCLE","INTRACHROMOSOMAL[minigenome:0.09Mb]","LOCAL_INVERSION:+:-:[87595]"]
RP11-208G20.2--PSPHP1  12                 42                 INCL_NON_REF_SPLICE  RP11-208G20.2^RP11-208G20.2  minigenome:6394049:+  PSPHP1^PSPHP1  minigenome:6324196:+  YES_LDAS            73.6407   AA              1.3996            TA               1.8323             INTRACHROMOSOMAL[minigenome:0.07Mb],LOCAL_REARRANGEMENT:+:[69653]
TOB1--SYNRG            17                 22                 ONLY_REF_SPLICE      TOB1^TOB1                    minigenome:2296883:-  SYNRG^SYNRG    minigenome:1999668:-  YES_LDAS            53.185    GT              1.4566            AG               1.8892             ["FA_CancerSupp","CCLE","INTRACHROMOSOMAL[minigenome:0.24Mb]"]
```
The format of the fusion output is described in the [STAR-Fusion documentation](https://github.com/STAR-Fusion/STAR-Fusion/wiki#Outputs).  The first few columns identify the fused genes and the number of reads supporting the fusion prediction as split-reads or spanning fragments.

## In silico Validation Using FusionInspector

[FusionInspector](https://github.com/FusionInspector/FusionInspector/wiki) performs in silico validation of fusion transcripts by realigning reads to both the whole genome and to fusion contigs where fusion candidate genes are positioned adjacent to one another in the order of their putative fusion event.  Fusion reads that would align **discordantly** in the whole genome should instead align **concordantly** to the fusion contigs.  FusionInspector identifies such reads and re-scores the fusion predictions.  The fusion contigs along with the aligned reads are a useful product for visualizing and inspecting the evidence supporting the fusions.

FusionInspector comes bundled with the STAR-Fusion software and can be launched via the STAR-Fusion interface.  FusionInspector has two modes: 'inspect' or 'validate' mode. In 'inspect' mode, it just aligns the STAR-Fusion identified evidence reads to the fusion contigs for inspection purposes.  In 'validate' mode, it aligns all reads simultaneously to the whole genome and to the fusion contigs to identify those reads that align concordantly as fusion evidence to the fusion contigs.

Run FusionInspector via the STAR-Fusion interface like so:

    %  ${STAR_FUSION_HOME}/STAR-Fusion \
         --left_fq rnaseq_1.fastq.gz \
         --right_fq rnaseq_2.fastq.gz \
         --genome_lib_dir ctat_genome_lib_build_dir \
         --FusionInspector validate 
     
    # takes ~3.5 minutes

All FusionInspector outputs will be found in the directory 'STAR-Fusion_outdir/FusionInspector-validate/'

Examine the files found there:

    %  ls -ltr STAR-Fusion_outdir/FusionInspector-validate/

.

```
-rw-rw-r-- 1 bhaas bhaas  2929888 Mar  3 01:57 finspector.gtf
-rw-rw-r-- 1 bhaas bhaas  1097990 Mar  3 01:57 finspector.fa
-rw-rw-r-- 1 bhaas bhaas     4746 Mar  3 01:57 cytoBand.txt
-rw-rw-r-- 1 bhaas bhaas   100249 Mar  3 01:57 finspector.bed
-rw-rw-r-- 1 bhaas bhaas    24617 Mar  3 01:57 finspector.bed.sorted.bed.gz
-rw-rw-r-- 1 bhaas bhaas      775 Mar  3 01:57 finspector.bed.sorted.bed.gz.tbi
-rw-rw-r-- 1 bhaas bhaas      677 Mar  3 01:57 finspector.fa.fai
-rw-rw-r-- 1 bhaas bhaas    22316 Mar  3 02:00 finspector.junction_reads.bam
-rw-rw-r-- 1 bhaas bhaas     1912 Mar  3 02:00 finspector.junction_reads.bam.bai
-rw-rw-r-- 1 bhaas bhaas    28032 Mar  3 02:00 finspector.junction_reads.bam.bed
-rw-rw-r-- 1 bhaas bhaas     5183 Mar  3 02:00 finspector.junction_reads.bam.bed.sorted.bed.gz
-rw-rw-r-- 1 bhaas bhaas      618 Mar  3 02:00 finspector.junction_reads.bam.bed.sorted.bed.gz.tbi
-rw-rw-r-- 1 bhaas bhaas    60022 Mar  3 02:00 finspector.spanning_reads.bam
-rw-rw-r-- 1 bhaas bhaas     2472 Mar  3 02:00 finspector.spanning_reads.bam.bai
-rw-rw-r-- 1 bhaas bhaas    44395 Mar  3 02:00 finspector.spanning_reads.bam.bed
-rw-rw-r-- 1 bhaas bhaas    10384 Mar  3 02:00 finspector.spanning_reads.bam.bed.sorted.bed.gz
-rw-rw-r-- 1 bhaas bhaas      651 Mar  3 02:00 finspector.spanning_reads.bam.bed.sorted.bed.gz.tbi
-rw-rw-r-- 1 bhaas bhaas 24884733 Mar  3 02:00 finspector.consolidated.cSorted.bam
-rw-rw-r-- 1 bhaas bhaas     7688 Mar  3 02:00 finspector.consolidated.cSorted.bam.bai
-rw-rw-r-- 1 bhaas bhaas    11136 Mar  3 02:00 finspector.igv.FusionJuncSpan
drwxrwxrwx 4 bhaas bhaas     4096 Mar  3 02:00 fi_workdir
-rw-rw-r-- 1 bhaas bhaas   140803 Mar  3 02:00 finspector.fusion_predictions.final
-rw-rw-r-- 1 bhaas bhaas     4739 Mar  3 02:00 finspector.fusion_predictions.final.abridged
-rw-rw-r-- 1 bhaas bhaas     4975 Mar  3 02:00 finspector.fusion_predictions.final.abridged.FFPM
-rw-rw-r-- 1 bhaas bhaas    12708 Mar  3 02:00 finspector.fusion_inspector_web.json
-rw-rw-r-- 1 bhaas bhaas     7898 Mar  3 02:00 finspector.fusion_predictions.final.abridged.FFPM.annotated
```

