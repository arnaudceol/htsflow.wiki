The location of the genomes is specified in HTS-flow configuration file, under the property **HTSFLOW_GENOMES**

How to prepare the genomes:

1. Go to the genome folder.
2. Create a subfolder in this path.

`mkdir <genome>`
`cd <genome>`

3. Create inside this folder a folder that will contains the GTF file used by the RNAseq pipeline for annotating genes.

`mkdir GTF/`

4. Download the the genome from https://support.illumina.com/sequencing/sequencing_software/igenome.html and untar it.

`wget <iGenome-url>`
`tar xzf <iGenome-file.tar.gz>`

5. Copy the genes.gtf file provided by iGenomes (Annotation/Genes/) in the GTF folder we have created.
Then you have to copy the genes.gtf file provided by iGenomes in the GTF folder you have already created. This file is usually stored in a subfolder called Annotation/Genes/.

`cp <iGenome-file>/Host/<version>/Annotation/Genes/genes.gtf GTF/`

6. Move move all the indexes already created by Illumina iGenomes for bwa (Host/VersionOfTheGenome/Sequence/Bowtie2Index/*) and bowtie2 from Sequence/ (Host/VersionOfTheGenome/Sequence/BWAIndex/*) in the current folder.

`cp <iGenome-file>/Host/<version>/Sequence/Bowtie2Index/* .`
`cp <iGenome-file>/Host/<version>/Sequence/BWAIndex/* .`

7. Move the fasta file containing the sequence information of the reference genome, (WholeGenomeFasta) to the current directory

`cp <iGenome-file>/Host/<version>/Sequence/WholeGenomeFasta/RefGen1.fa* .`

8. Build the indexes for RNAseq and ChIPSeq:

`bwa index <genome>.fa`
`bowtie2-build <genome>.fa <genome>`
