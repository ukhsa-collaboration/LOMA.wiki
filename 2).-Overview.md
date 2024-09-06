# Table of contents 
* [Simplified schematic overview](#Schematic)
* [Description](#Description)

## Simplified schematic overview <a name="Schematic"></a>

![docs_images_loma_schematic_simplified](https://github.com/ukhsa-collaboration/LOMA/blob/main/docs/images/loma_schematic_simplified.png)

## Description <a name="Description"></a>

The pipeline will perform the following steps: 

### 1). Read quality control
* Assess pre-QC read quality using [`NanoPlot`](https://github.com/wdecoster/NanoPlot) and [`Seqtk`](https://github.com/lh3/seqtk). 
* Remove adaptors from reads using [`Porechop`](https://github.com/rrwick/Porechop).
* Filter long reads by quality using [`Filtlong`](https://github.com/rrwick/Filtlong).
### 2). Read-based taxonomic annotation
* Read-based taxonomic classification using [`Kraken2`](https://github.com/DerrickWood/kraken2).
* Read-based taxonomic classification using [`Centrifuger`](https://github.com/mourisl/centrifuger).
* Bayesian Reestimation of Abundance of [`Kraken2`](https://github.com/DerrickWood/kraken2) and [`Centrifuger`](https://github.com/mourisl/centrifuger) outputs using [`Bracken`](https://github.com/jenniferlu717/Bracken).
* Standardise taxonomic profiles output by [`Kraken2`](https://github.com/DerrickWood/kraken2), [`Centrifuger`](https://github.com/mourisl/centrifuger) and [`Bracken`](https://github.com/jenniferlu717/Bracken) using [`taxpasta`](https://taxpasta.readthedocs.io/en/latest/).
* Read-based taxonomic classification using [`Sylph`](https://github.com/bluenote-1577/sylph).
* Merge taxonomic classification results into summary reports. 
### 3). Host read removal
* Identify host-contaminant reads using [`Kraken2`](https://github.com/DerrickWood/kraken2).  and/or [`Minimap2`](https://github.com/lh3/minimap2) against a host reference  or genome, respectively. 
* Remove host-contaminant reads using [`SeqKit`](https://github.com/shenwei356/seqkit). 
* Assess post-QC read quality using [`NanoPlot`](https://github.com/wdecoster/NanoPlot) and [`Seqtk`](https://github.com/lh3/seqtk). 
* Merge pre- and post-read QC metrics into a summary report. 
### 4). Assembly
* Assembly post-QC host-decontaminated reads using [`Flye`](https://github.com/mikolmogorov/Flye).
* Map reads to the full metagenome assembly using [`Minimap2`](https://github.com/lh3/minimap2) and polish (contig error correction) with [`Racon`](https://github.com/isovic/racon) (0-4 rounds of correction).
* Polish full metagenome assembly using  [`Medaka`](https://github.com/nanoporetech/medaka).
### 5). Contig analysis
*  Identify viral, proviral and plasmid sequences in across all contigs using [`geNomad`](https://github.com/apcamargo/genomad).
*  Identify closest taxonomic hits to each contig using [`skani`](https://github.com/bluenote-1577/skani).
*  Calculate contig length and GC content using [`SeqKit`](https://github.com/shenwei356/seqkit).
*  Calculate read depth (coverage) using [`Samtools`](https://github.com/samtools/samtools).
### 6). Assembly
* Classify contigs into classes: archaea, bacteria, prokarya, eukarya, organelle (mitochondria, plastid) or unknown using [`Tiara`](https://github.com/ibe-uw/tiara).
* Perform metagenomic binning, separate out contigs into individual metagenome assembled genomes (MAGs), using both [`SemiBin2`](https://github.com/BigDataBiology/SemiBin) and [`MetaDecoder`](https://github.com/liu-congcong/MetaDecoder).
* Generate consensus bins from [`SemiBin2`](https://github.com/BigDataBiology/SemiBin) and [`MetaDecoder`](https://github.com/liu-congcong/MetaDecoder) and outputs using [`DAS Tool`](https://github.com/cmks/DAS_Tool) 
### 7). Bin quality control
* Assess the quality of genome bins using [`CheckM`](https://github.com/Ecogenomics/CheckM).
* Assign taxonomic classifications to each MAG using [`GTDB-Tk`](https://github.com/Ecogenomics/GTDBTk).
* Assess the quality of genome bins using [`CheckM`](https://github.com/Ecogenomics/CheckM).
* Calculate assembly statistics using [`assembly_stats.py`](https://gitlab.phe.gov.uk/Duncan.Berger2/nxf_ont_metagenomic_pipeline/-/blob/master/bin/assembly_stats.py).
* Merge bin QC and contig QC results into summary reports. 
### 8). Typing
Subset MAGs of interest (target species) using [`filter_gtdbtk.py`](https://gitlab.phe.gov.uk/Duncan.Berger2/nxf_ont_metagenomic_pipeline/-/blob/master/bin/filter_gtdbtk.py) and dependent on taxonomic classification pass them on to individual subworkflows (run per-MAG).
##### 8a). Bacteria
* Identify virulence genes using [`VirulenceFinder`](https://bitbucket.org/genomicepidemiology/virulencefinder).
* Assign sequence type to MAGs using [`MLST`](https://github.com/tseemann/mlst).
* Assign sequence type to MAG specific readsets using [`Krocus`](https://github.com/andrewjpage/krocus).
* Screen for genes of interest using [`BLASTN`](https://blast.ncbi.nlm.nih.gov/Blast.cgi).
* Screen for genes of interest using [`Genefinder`](h).
* Identify plasmids using [`PlasmidFinder`](https://cge.food.dtu.dk/services/PlasmidFinder/).
##### 8b). *Listeria monocytogenes*
* Perform *in silico* serogroup typing prediction using [`LisSero`](https://github.com/MDU-PHL/LisSero).
##### 8c). *Salmonella*
* Perform *in silico* *Salmonella* serotyping using [`SeqSero2`](https://github.com/denglab/SeqSero2).
* Predict serovar, antigen gene and cgMLST alleles using [`SISTR`](https://github.com/phac-nml/sistr_cmd).
* Identify antimicrobial resistance genes and lineages of *S. Typhi* and *S. Paratyphi B* using [`Mykrobe`](https://github.com/Mykrobe-tools/mykrobe).
##### 8d). *Escherichia coli* / *Shigella spp.*
* Differentiate Shigella/Enteroinvasive *Escherichia coli* and identify serotype using [`ShigEIFinder`](https://github.com/LanLab/ShigEiFinder).
* Determine *Shigella* serotype using [`ShigaTyper`](https://github.com/CFSAN-Biostatistics/shigatyper).
* Determine *E. coli* serotype using [`ECTyper`](https://github.com/phac-nml/ecoli_serotyping).
* Identify serotype of Shigatoxin producing *E. coli* using [`STECFinder`](https://github.com/LanLab/STECFinder).
* Identify antimicrobial resistance genes and lineages of *S. sonnei* using [`Mykrobe`](https://github.com/Mykrobe-tools/mykrobe).

#### 9). Antimicrobial resistance
* Identify AMR genes (incl. point mutations) and virulence/stress resistance genes using [`AMRFinderPlus`](https://github.com/ncbi/amr).
* Identify AMR and virulence resistance genes across multiple databases using [`ABRicate`](https://github.com/tseemann/abricate).
* Identify AMR genes (incl.point mutations) using [`RGI`](https://github.com/arpcard/rgi).
* Identify AMR genes using [`ResFinder`](http://genepi.food.dtu.dk/resfinder).
* Identify AMR conferring point mutations using [`PointFinder`](https://bitbucket.org/genomicepidemiology/pointfinder).
* Merge the AMR results into a summary report. 

Finally, all major results are merged into a single summary report, which include the per-bin typing information produce in step 8).

