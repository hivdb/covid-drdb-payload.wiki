For plasmas or serums, the samples were extracted after SARS-CoV-2 infection or after immunization with any kind of vaccine. The neutralization titers are the most important data. Other metadata are also required because they reflect the subject conditions of plasma neutralization. The subject history for example contains **infection variant**, **vaccine**, **dosage**, **disease severity**, **age**, **infection or immunization date**, etc.

## Steps

1. [Read the paper and annotate key information]()
2. [Extract neutralization data]()
  - [2.1 Data source]()
  - [2.2 A note on figures]()
  - [2.3 Figures with paired points]()
  - [2.4 Dose-response curve]()
  - [2.5 Estimate date]()
3. [Format data](#format-data)
  - [3.1 Metadata tables](#metadata-tables)
    - [3.1.1 common tables](#common-tables)
    - [3.1.2 `vaccines`](#vaccines)
  - [3.2 Neutralization potency tables](#neutralization-potency-tables)
    - [3.2.1 `rx_potency`](#rx_potency)
    - [3.2.2 `rx_fold`](#rx_fold)
    - [3.2.3 `ref_isolate_pairs`](#ref_isolate_pairs)
    - [3.2.4 `subject_plasma`](#subject_plasma)
    - [3.2.5 `subject_infections`](#subject_infections)
    - [3.2.6 `subject_vaccines`](#subject_vaccines)
    - [3.2.7 `subjects`](#subjects)
4. [Submit data](#submit-data)

## Read the paper and annotate key information

The following section describes the information you should look for when reading a paper.

- basic information of the paper
    - first author's name
    - `doi`, the Digital Object Identifier, for publications without DOI, please provide URL
    - `year` of publication
- `isolate`s of SARS-CoV-2 variants or `mutation`s that are tested for neutralization susceptibility
    - please check the control and test `isolate` or `mutation(s)`
- immunization or infection history of the subject
    - Vaccine name
    - Number of shots
    - Estimated date of immunization, or days between each dose and between immunization and plasma extraction
    - Infected variants, disease severity, estimated date of infection, or days between infection and plasma extraction
    - `location` by country
- Neutralization assay: live virus or pseudovirus; the allowed `assay_name` values are specified in the [`tables/assays.csv`](/hide/covid-drdb-payload/blob/master/tables/assays.csv) table
    - the lower test threshold and upper test threshold
- Neutralizing `potency`, most of the time we focus on `50% neutralization titer (NT50)`, we also record NT80, NT90 data if available.

In the publication, you can find the information in the `Abstract` section, `Method` section, `Result` section, or supplementary content.

## Extract neutralization data

### Common data sources

Neutralization potency data are represented in different ways among papers. Here is a list of different kinds of representations from more accurate (finer granularity) to less accurate.

1. table with plasma id and variant/mutation names
2. dose-response curve of each plasma
3. neutralization titer figure with paired points
4. neutralization titer figure with unpaired points
5. neutralization titer figure with only average value(geomean, mean, etc), in this case, we call it `aggregate data`
6. neutralization titer value from text
7. neutralization titer fold change value

#### Source data files

Some journals such as _Nature_ also publish the source data of each figure. Authors sometimes also release their source data on GitHub and mentioned that in the paper. Always try to find the source data first. It has the best accuracy and the most detailed data. Even better, it will save you time.

#### Figures
Most of the papers provide figures plotted with titer/IC50 data points. Those individual data points can be extracted using image processing software and converted back to titer/IC50 data. Adobe Photoshop is recommended for extracting coordinates from bitmap figures. Adobe Illustrator is recommended for extracting coordinates from vectorized figures. Extracting from figures is difficult but usually inevitable. Before you dive into the figures, try to locate other forms of data sources with the same amount of information, such as the source data files (usually in Excel file form) or tables from the same paper.

#### Summary tables
Summary tables intend to have less information (especially for CP and VP) but are the easiest form for extracting data.


The key information you should pay attention to is:

- `isolate`(s) or `mutation`(s): the control and test variants/mutations in the neutralization testing
- subject and plasma meta-info (dosage, infected variants, collection date or days between immunization, infection, and plasma extraction)
   - for subjects sharing the same meta-info, the plasmas can share the same `subject_name`, which means the `subject_name` is representing a group of people.
- assay (virus isolate or pseudovirus)
- the lower test threshold and upper test threshold

Some papers may repeatedly report the same data using different representations. To reduce the duplication, we require to enter the data with finer granularity.

Given the variety of data-processing and data-visualization programs available to researchers, the figures in each paper will differ in their style, resulting in the need for data extraction techniques particular to each paper.

#### Granularity
In general, there are four levels of granularity for potency data. To summarize them:

| Aggregation  \  Pairing  | Yes | No |
|--------------------------|-----|----|
| No                       | I   | II |
| Yes                      | III | IV |

The "aggregation" means if the potency data (in this case, most likely to be titer of CP or VP) is aggregated from multiple tests. A common case of aggregated potency data is the study only provides a geometric mean of neutralization titers of plasmas from a group of vaccinated persons. In this case, we are not able to enter non-aggregated data.

The "pairing" means if there are "lines" connected to the results of the control virus (usually D614G, Wuhan, or WA1) and experimental virus (e.g. Delta, Omicron, E484K, etc) when multiple tests against the same virus pairs are available. If the data is non-aggregated but unpaired, we can still have the distribution of the titer but not the fold.

The level I (no aggregation paired data) granularity provides the most detailed data and it is the most preferred data form. If level I is not achievable, level II (no aggregation unpaired data) or level III (aggregated data paired data) is acceptable although level II is still preferred over level III.

Level IV is designated for data set where only fold changes are available. Unlike level I, II, and III data, which can be deposited into the `rx_potency` table, the level IV data can be only deposited into the `rx_fold` table.

### A note on figures
The format in which each figure is rendered will be a rasterized image or a vectorized image.

In the case of vectorized images, you can extract the neutralization data using image editors (Adobe Illustrator, Adobe Photoshop, Inkscape, GIMP, etc.) or programming languages (JavaScript, Python, etc.) to open the PDF or image files, from which you can calculate potency values based on the x-y coordinates of each data point.

In the case of rasterized images, you can also __use image editors to mark the points and determine the coordination of each data point__.

### neutralization titer figure with paired points

Most commonly, publications use lines to `link/pair` points if the data are from same plasma. You can use numeric suffix like `_1`, `_2` to distinguish different plasmas, or add the section name like `_figure1A_`, `_Fig2B_` to more accurately distinguish plasmas.

Some publications may overlay the paired points data with a [box-plot](https://en.wikipedia.org/wiki/Box_plot). We prefer the paired points if you can measure the value, but if it's hard to distinguish points, you can enter the average value (geomean, mean, etc) in the box plot. Please ignore the confidence interval, currently, we don't store it.

### Dose-response curve
In dose-response curve, please pay attention to the titer at 50% neutralization. If the curve doesn't cross the 50% neutralization, that means it's hard to detect the neutralization potency, you may use the lower test threshold as the neutralization titer value.

### Estimate date

For infection, if the patient was infected by the original variant or B.1 variant, the estimated date could be before 2020-09-30. For the Alpha variant and Beta variant, it's about between 2020-12-01 and 2021-04-01. For the Delta variant, it's about 2021-07-01. For the Omicron BA.1 variant, it's about between 2021-12-01 and 2022-02-28. For the Omicron BA.2 variant, it's about after 2022-03-01. This rule will be used if the paper didn't report the accurate date, the estimated date, the average date, the date range, or even the month. Because of the overlap of each wave, it's not possible to estimate the date correctly. You can also estimate the variant by infection date reported in the paper, if there's uncertainty please use `Unknown variant`. For animal model studies, the infection date can be close to the publication date.

For vaccination, because most of the vaccines were approved for emergency use around Jan 2021, We can assume the first shot was between 2021-01-01 and 2021-05-01. The second shot was about 1 month later. The first boost shot was about 6 months after the second shot. This rule will be used if the paper didn't report the accurate date, the estimated date, the average date, the date range, or even the month.

For breakthrough infection, some papers report average dates between each exposure, you can use them to estimate the dates of infection and vaccination.

## Format data

Please use [this Excel template](https://github.com/hivdb/covid-drdb-payload/files/8931853/plasma_template.xlsx) specifically for plasma to format the data.

In this section, we describe each table and its columns. The primary key or joint primary keys of a table are highlighted in bold.



### Metadata tables

### Common tables

Please read [Enter neutralization data (metadata tables)](/hivdb/covid-drdb-payload/wiki/Enter-neutralization-data-(metadata-tables))

### [`vaccines`](/hivdb/covid-drdb-payload/blob/master/tables/vaccines.csv)

| Column name       | Description                                                                | Format | Default | Comment                                  |
|-------------------|----------------------------------------------------------------------------|--------|---------|------------------------------------------|
| vaccine_name      | Vaccine name                                                               |        |         | Please don't save synonyms in this table |
| vaccine_type      | one of "mRNA, Viral vector, Protein subunit, Inactivated virus, Mixed, DNA |        |         |                                          |
| developer         | Company or institution name                                                |        |         |                                          |
| developer_country |                                                                            |        |         |                                          |
| st_shot           |                                                                            |        | `NULL`  |                                          |
| priority          |                                                                            |        | `NULL`  |                                          |

### Neutralization potency tables

#### [`rx_potency`](/hivdb/covid-drdb-payload/tree/master/tables/rx_potency)

| Column name         | Description                                                                                                                       | Format       | Default | Comment |
|---------------------|-----------------------------------------------------------------------------------------------------------------------------------|--------------|---------|---------|
| ref_name            | RefID                                                                                                                             |              |         |         |
| rx_name             | freetext to describe plasma, you can provide infected variant name, vaccine name, dosages, etc to distinguish different plasmas   |              |         |         |
| iso_name            | iso_name of tested virus, the name should be in `isolates` table                                                                  |              |         |         |
| section             | Figure, table, supplementary content or paragraph number from where the data are extracted                                        |              |         |         |
| assay_name          | Must be a value from the `assay_name` column in the [`assays.csv`](/hivdb/covid-drdb-payload/blob/master/tables/assays.csv) table |              |         |         |
| potency_type        |                                                                                                                                   |              | NT50    |         |
| potency             | Neutralization titer                                                                                                              |              |         |         |
| cumulative_count    | number of data points share the same value                                                                                        |              |         |         |
| potency_upper_limit | ULOQ (upper limit of quantification)                                                                                              |              |         |         |
| potency_lower_limit | LLOQ (lower limit of quantification)                                                                                              |              |         |         |
| potency_unit        |                                                                                                                                   |              | `NULL`  |         |
| date_added          |                                                                                                                                   | `YYYY-MM-DD` |         |         |


#### [`rx_fold`](/hivdb/covid-drdb-payload/tree/master/tables/rx_fold)

| Column name      | Description                                                                                                                       | Format       | Default | Comment |
|------------------|-----------------------------------------------------------------------------------------------------------------------------------|--------------|---------|---------|
| ref_name         | RefID                                                                                                                             |              |         |         |
| rx_name          | freetext to describe plasma, you can provide infected variant name, vaccine name, dosages, etc to distinguish different plasmas   |              |         |         |
| control_iso_name | iso_name of control virus, the name should be in `isolates` table                                                                 |              |         |         |
| iso_name         | iso_name of test virus, the name should be in `isolates` table                                                                    |              |         |         |
| section          | Figure, table, supplementary content or paragraph number from where the data are extracted                                        |              |         |         |
| assay_name       | Must be a value from the `assay_name` column in the [`assays.csv`](/hivdb/covid-drdb-payload/blob/master/tables/assays.csv) table |              |         |         |
| potency_type     |                                                                                                                                   |              | NT50    |         |
| fold_cmp         | IF test NT50 < LLOQ then use ">", else use "="                                                                                    |              |         |         |
| fold             | Fold change (control NT50 / test NT50)                                                                                            |              |         |         |
| resistance_level |                                                                                                                                   | `NULL`       |         |         |
| ineffective      |                                                                                                                                   | `NULL`       |         |         |
| cumulative_count | number of data points share the same value                                                                                        |              |         |         |
| date_added       |                                                                                                                                   | `YYYY-MM-DD` |         |         |

#### [`ref_isolate_pairs`](/hivdb/covid-drdb-payload/blob/master/tables/ref_isolate_pairs)

This table records which isolate is the _control_, and which isolate is the _test_. This table is used with the `rx_potency` table, if all data are in the `rx_fold` table, this table can be ignored.

| Column name      | Description                                | Format | Default | Comment                                                        |
|------------------|--------------------------------------------|--------|---------|----------------------------------------------------------------|
| ref_name         | RefID                                      |        |         |                                                                |
| control_iso_name | control `iso_name` from `rx_potency` table |        |         | Most of time it's wild type virus or virus with D614G mutation |
| iso_name         | test `iso_name` from `rx_potency` table    |        |         |                                                                |

#### [`subject_plasma`](/hivdb/covid-drdb-payload/blob/master/tables/subject_plasma)

The concept of `subject_name` represents an individual or a group of people sharing the same infection or immunization (exposure) history

| Column name         | Description                                                                                | Format       | Default | Comment |
|---------------------|--------------------------------------------------------------------------------------------|--------------|---------|---------|
| ref_name            | RefID                                                                                      |              |         |         |
| subject_name        | Unique identifier to represent subjects sharing same exposure history                      | Freetext     |         |         |
| rx_name             | `rx_name` in `rx_potency` table                                                            |              |         |         |
| collection_date_cmp | If the accurate plasma isolation dates are reported in the paper then use '=', else use '~'         |              | '~'     |         |
| collection_date     |                                                                                            | `YYYY-MM-DD` |         |         |
| location            | Country name where the plasma was isolated                                                 |              |         |         |
| cumulative_group    | Same as `subject_name`                                                                     |              |         |         |
| section             | Figure, table, supplementary content or paragraph number from where the data are extracted |              |         |         |

#### [`subject_infections`](/hivdb/covid-drdb-payload/blob/master/tables/subject_infections)

| Column name        | Description                                                                                | Format       | Default | Comment |
|--------------------|--------------------------------------------------------------------------------------------|--------------|---------|---------|
| ref_name           | RefID                                                                                      |              |         |         |
| subject_name       | `subject_name` from `subject_plasma` table                                                 |              |         |         |
| infection_date_cmp | If the accurate infection dates are reported in the paper then use '=', else use '~'       |              |         |         |
| infection_date     |                                                                                            | `YYYY-MM-DD` |         |         |
| infected_var_name  | `var_name` from `variants` table                                                           |              |         | If the infection variant name is not reported, use `Unknown vaccine`  |
| location           | Country name                                                                               |              |         |         |
| immune_status      |                                                                                            |              | `NULL`  |         |
| severity           | Mild, Moderate, Hospitalized, Non-Hospitalized                                             |              |         |         |
| section            | Figure, table, supplementary content or paragraph number from where the data are extracted |              |         |         |

#### [`subject_vaccines`](/hivdb/covid-drdb-payload/blob/master/tables/subject_vaccines)

| Column name          | Description                                                                                | Format       | Default | Comment |
|----------------------|--------------------------------------------------------------------------------------------|--------------|---------|---------|
| ref_name             | RefID                                                                                      |              |         |         |
| subject_name         | `subject_name` from `subject_plasma` table                                                 |              |         |         |
| vaccination_date_cmp | If the accurate immunization dates are reported in the paper then use '=', else use '~'    |              |         |         |
| vaccination_date     |                                                                                            | `YYYY-MM-DD` |         |         |
| vaccine_name         | `vaccine_name` from `vaccines` table                                                       |              |         | If the vaccine name is not reported, use `Unknown vaccine` |
| dosage               | 1st shot as 1, 2nd shot as 2, booster shot as 3, etc                                       | Integer      |         |         |
| location             | Country name                                                                               |              |         |         |
| section              | Figure, table, supplementary content or paragraph number from where the data are extracted |              |         |         |

#### [`subjects`](/hivdb/covid-drdb-payload/blob/master/tables/subjects)

| Column name     | Description                                 | Format | Default | Comment |
|-----------------|---------------------------------------------|--------|---------|---------|
| ref_name        | RefID                                       |        |         |         |
| subject_name    | `subject_name` from `subject_plasma` table  |        |         |         |
| subject_species |                                             |        | Human   |         |
| birth_year      | Calculate by `year of plasma isolate - age` |        | `NULL`  |         |
| num_subjects    | number of subjects                          |        | 1       |         |


## Submit data

Please see how to submit the data in [Enter neutralization data (submit data)](/hivdb/covid-drdb-payload/wiki/Enter-neutralization-data-(submit-data))
