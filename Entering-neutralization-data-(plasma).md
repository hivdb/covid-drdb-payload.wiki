Neutralization data is concerned with the capacity of various sera (CP, vaccines, etc.) at 'neutralizing' against the variants of SARS-CoV-2. When collecting information for the neutralization studies, key information is needed, including the following (with details below):
- neutralization agents particular to each sera, whether they are of convalescent plasma, vaccines, or any combination thereof.
- specific isolates of SARS-CoV-2 that are subjected to the various neutralization agents, as well as the list of mutations particular to each isolation
    - In the case of sera collected from convalescent plasma, the variant that caused the infection needs to be identified as well
- potency of neutralization agents against the specific isolates involved
- immunization and infection history of the patients that have donated plasma for the study

1. reading and annotating, note-taking
2. put information together, create tables, and format them.

## where to find the data

## Granularity

### how paper shows the data

- table of neutralization
- vector image
- rasterized image

### figure types

- point only figures
- point and link figures
- curse figure

## steps for adding information
To contribute the information listed above in each study, the data must be represented in a set of tables with specific formatting requirements in order to be added to the project database.

- [`tables/articles.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/articles.csv)
    - `ref_name`
    - `doi`
    - `url`
    - `first_author`
    - `year`
    - `date_added`
    - `date_updated`
- tables/isolates.csv
    -  `iso_name`
    -  `var_name`
    -  `site_directed`
    -  `gisaid_id`
    -  `genbank_accn`
    -  `expandable`
- tables/isolate_mutations.csv
    - `iso_name`
    - `gene`
    - `position`
    - `amino_acid`
    - `count`
    - `total`
- tables/subject_history/{ref_name}-pth.csv
    - `ref_name`
    - `subject_name`
    - `event`
    - `event_date_cmp`
    - `event_date`
    - `location`
    - `iso_name`
    - `vaccine_name`
    - `severity`
- tables/rx_plasma/{ref_name}-plasma.csv
    - `ref_name`
    - `rx_name`
    - `subject_name`
    - `collection_date`
    - `cumulative_group`
- tables/rx_potency/{ref_name}-pot.csv
    - `ref_name`
    - `rx_name`
    - `iso_name`
    - `section`
    - `assay_name`
    - `potency_type`
    - `potency`
    - `cumulative_count`
    - `potency_upper_limit`
    - `potency_lower_limit`
    - `potency_unit`
    - `date_added`
- tables/ref_isolate_pairs/{ref_name}-pair.csv
    - `ref_name`
    - `control_iso_name`
    - `iso_name`