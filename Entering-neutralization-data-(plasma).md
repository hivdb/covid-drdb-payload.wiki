## Data Collection ##
Every neutralization study has some combination of neutralizing agents (convalescent plasma, vaccines) that are tested against a single or combination of variants of SARS-CoV-2, in order to measure their respective neutralization potency. With the numerous variety of immunity profiles against the numerous variants of SARS-CoV-2, in order to distinguish the context of each study will require specific information to be collected. This includes the immunization and infection history of the sera-donating patients (and in the case of convalescent plasma, this includes the variant that caused the infection), the identity of the isolates and mutation listings of each variant of SARS-CoV-2 tested, and the technical conditions/set-up for measuring the neutralization potency of each sera against each isolate. 

### Metadata of the study ###
- `ref_name` - First author
- `doi` - typically found at the top of the paper; only the portion that begins with `10.XXXX/` and onwards is needed 
- `year` of publication

### Plasma, sera, and patient history ###


In order to contribute the collected information to the project database, the data must be organized in a set of tables, each with a set of formatting requirements. 

When reading each paper, take note of the following:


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