# eQTL Catalogue dataset curation

This pipeline is a simple workflow to aggregate and reformat fine-mapped eQTL datasets from the [eQTL Catalogue v7 release](https://www.ebi.ac.uk/eqtl/).

The main output file is compatible with our [eQTL benchmarking pipeline](https://github.com/EngreitzLab/eQTLEnrichment) to evaluate enhancer-gene linking models.

---

## Running the pipeline

1. Clone this repository
```
git@github.com:mayasheth/eqtl-catalogue-dataset-curation.git
```
2. Edit configuration files (see below)
3. Activate an environment with snakemake=7 and mamba installed ([example](https://github.com/EngreitzLab/scE2G/blob/main/workflow/envs/run_snakemake.yml)) 
4. Run the pipeline
```
snakemake --configfile --use-conda config/config.yml -j1
```

---

## Configuration

1. **Create sample configuration file**
This file is a TSV derived from derived from the eQTL Catalogue's [metadata file](https://github.com/eQTL-Catalogue/eQTL-Catalogue-resources/blob/master/tabix/tabix_ftp_paths.tsv) that maps datasets from the eQTL Catalogue to the biosamples/categories that you want to aggregate variants into
  - Each row corresponds to one `dataset_id` (unique `study` + `tissue` + `condition` + `quant_method` identifier)
  - Filter to `dataset_id`s you want to include (at minimum, choose a single `quant_method`)
  - Minimum required columns: `dataset_id` and `ftp_path` from the original table; column corresponding to `category_column` in the your `config/config.yml`
  - The example `config/dataset_metadata_subset.tsv` subset datasets to `quant_method == "gex"` and `condition_label == "naive"` and includes two manually curated category columns, `tissue_fine` and `tissue_coarse`

2. **Update main configuration file**
Update the following parameters of `config/config.yml`:
  - `results` - output results directory, relative to `baseDir`
  - `sample_config` - described above
  - `thresholdPIP`- minimum fine-mapping posterior inclusion threshold of variants to include in final output
  - `category_column` - name of column to aggregate datasets into
  - `baseDir` - absolute file path to local repository
  - `genes` - hg38 gene reference formatted like [this](https://github.com/EngreitzLab/eQTLEnrichment/blob/integrated/resources/genome_annotation/CollapsedGeneBounds.hg38.tsv); used to map Ensembl IDs from the input variants to gene symbols in the final output
