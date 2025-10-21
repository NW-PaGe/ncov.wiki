The file structure of the repository is as follows with `*`  denoting folders that are the build's expected outputs.

```
├──logs/*
├──my_profiles/
├──narratives/
├──nextstrain_profiles/
├──results/
├──scripts/
├──tests/
├──workflow/
├──Snakefile
├──ncov_wa/
|   ├──config/
|   |   ├──auspice_config.json         #  Variables to include in Color-By feature
|   |   ├──builds.yaml                 #  The builds file that customizes the Nextstrain build; includes subsampling scheme, filters and sites to be masked
|   |   ├──colors.tsv                  #  File the designates the colors for division, region, and location in Auspice
|   |   ├──config.yaml                 #  File that includes dependencies and path to the builds.yaml
|   |   ├──description.md
|   ├──data/
|   |   ├──county_metadata.csv         #  Most recent CSV line list of  GenBank accession and associated Washington County. This file need to be updated before running build.
|   |   ├──headers.tsv                 #  TSV file with the headers of interest for the metadata file.  This file is needed for the smk workflow to use the metadata file for Washington filtering.
|   |   ├──tmp.tsv                     # Temporary file used in filtering Washington sequences step
|   ├──scripts/
|   |   ├──filter_wa_metadata.sh                            # Bash script that filters the remote metadata set to WA metadata. This is called in the workflow/filter_wa_datas.smk file
|   |   ├──filter_wa_sequences.sh                           # Bash script that filters the remote dataset sequences to WA sequences. This is called in the workflow/filter_wa_data.smk file
|   |   ├──pull_full_data.sh                                # Bash script that pulls in the full remote dataset. This is called in the workflow/filter_wa_data.smk file
|   |   ├──wa-nextstrain-update-location-genbank.py         # Python script that joins the county_metadata.csv file to the WA metadata
|   ├──workflow/
|   |   ├──filter_wa_data.smk                              # Pulls the full remote dataset and then filters for WA data to be the input into the Nextstrain build
|   |   ├──add_to_builds.smk                               # Calculates dates and specifies date scheme for timeframe of data the build should include
```

