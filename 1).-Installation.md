# Table of contents 
* [Dependencies](#Dependencies)
* [Pipeline](#Pipeline)
* [Databases](#Databases)
* [Testing the installation](#test)

## Dependencies <a name="Dependencies"></a>

LOMA has two dependencies:
- A container runtime, both [Apptainer](https://apptainer.org/docs/user/latest/) and [Singularity](https://www.sylabs.io/guides/3.0/user-guide/) are supported. 
- [Nextflow](https://www.nextflow.io/docs/latest/index.html).

### Installing Apptainer

- Instructions for installing Apptainer can be found [here](https://apptainer.org/docs/admin/main/installation.html).
- If you run into issues, it can also be installed via conda, e.g.:

```
conda install conda-forge::apptainer
```

### Installing Singularity

- Instructions for installing Singularity can be found [here](https://docs.sylabs.io/guides/latest/admin-guide/installation.html).
- If you run into issues, it can also be installed via conda, e.g.:

```
conda install conda-forge::singularity
```

### Installing Nextflow

- Instructions for installing Nextflow can be found [here](https://www.nextflow.io/docs/latest/install.html).
- If you run into issues, it can also be installed via conda, e.g.:

```
conda install bioconda::nextflow
```

# Pipeline <a name="Pipeline"></a>

- Clone the repository:

```
git clone X
```

- Make key files executable:

```
cd loma ; chmod +x run_loma bin/*
```

# Databases <a name="Databases"></a>

Only one database is mandatory to run LOMA - the host reference genome assembly or the host reference Kraken2 database (can be either or both).

### Automated database installation
- To run all stages of the pipeline, LOMA requires a number of databases to be downloaded. To make this easier, a python script is included which will fetch the required databases and update the parameters file with the relevant locations of all databases. The script take the conf/params.config and a directory where you want the database to be installed as mandatory input. Then the user can specify which databases they want to download and (optionally) the URL of each database (if it differs from the defaults provided). For example:

```
get_dbs.py --config_file <loma/conf/params.config> --db_dir </PATH/TO/DB/DIRECTORY/> --genomad --host_assembly
```
- This would download a human reference genome (for host read removal) and the geNomad (for identification of mobile genetic elements) into the location specified by '--db_dir'. It would then update the 'params.config' file with the new locations. 

```

usage: get_dbs.py [-h] --config_file CONFIG_FILE --db_dir DB_DIR [--genomad] [--genomad_url GENOMAD_URL] [--host_assembly] [--host_assembly_url HOST_ASSEMBLY_URL] [--host_kraken2db]
                  [--host_kraken2db_url HOST_KRAKEN2DB_URL] [--kraken2db] [--kraken2db_url KRAKEN2DB_URL] [--sylphdb] [--sylphdb_url SYLPHDB_URL] [--checkmdb] [--checkmdb_URL CHECKMDB_URL]
                  [--virulencefinderdb] [--virulencefinderdb_URL VIRULENCEFINDERDB_URL] [--pointfinderdb] [--pointfinderdb_URL POINTFINDERDB_URL] [--resfinderdb] [--resfinderdb_URL RESFINDERDB_URL]
                  [--centrifugerdb] [--centrifugerdb_URL CENTRIFUGERDB_URL]

options:
  --config_file CONFIG_FILE                          Config file
  --db_dir DB_DIR                                    Database directory

  --genomad                                          Get geNomad database
  --genomad_url GENOMAD_URL                          geNomad database URL

  --host_assembly                                    Get host reference assembly
  --host_assembly_url HOST_ASSEMBLY_URL              URL of host assembly database URL

  --host_kraken2db                                   Get Host Kraken2 database
  --host_kraken2db_url HOST_KRAKEN2DB_URL            URL of host Kraken2 database

  --kraken2db                                        Get Kraken2 database for taxonomic assignment of reads
  --kraken2db_url KRAKEN2DB_URL                      URL of Kraken2 database for taxonomic assignment of reads

  --sylphdb                                          Get Sylph database for taxonomic assignment of reads
  --sylphdb_url SYLPHDB_URL                          URL of Sylph database

  --checkmdb                                         Get CheckM database
  --checkmdb_URL CHECKMDB_URL                        URL of CheckM database

  --virulencefinderdb                                Get VirulenceFinder database
  --virulencefinderdb_URL VIRULENCEFINDERDB_URL      URL of VirulenceFinder database

  --pointfinderdb                                    Get PointFinder database
  --pointfinderdb_URL POINTFINDERDB_URL              URL of PointFinder database

  --resfinderdb                                      Get ResFinder database
  --resfinderdb_URL RESFINDERDB_URL                  URL of ResFinder database

  --centrifugerdb                                    Get Centrifuger database
  --centrifugerdb_URL CENTRIFUGERDB_URL              URL of Centrifuger database

```
It is also possible to install some/all databases manually, this can be achieved by manually downloading each database and then specifying the database location in the conf/params.config file. The matching parameter for each database is listed in the comments next to the relevant parameters. There is also an example params.config file here.

### User supplied databases and metadata
Gene DBs

gtdb_r220_metadata1.tsv.gz"

baseDir/data/target_pathogens2.list

baseDir/data/gtdb_metadata_guide_r220.tsv

baseDir/data/gastro_fastq_to_vcf_config.json




