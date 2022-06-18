For plasmas or serums, the samples were extracted after SARS-CoV-2 infection or after immunization with any kind of vaccine. The neutralization titers are the most important data. Other metadata are also required because they reflect the subject conditions of plasma neutralization. The subject history for example contains **infection variant**, **vaccine**, **dosage**, **disease severity**, **age**, **infection or immunization date**, etc.

## Steps

1. [Read the paper and annotate key information](#step-1-reading-and-annotating-for-specific-information)
2. [Extract neutralization data](#step-2-extracting-neutralization-data)
  - [2.1 Data sources](#21-common-data-sources)
  - [2.2 A note on figures](#22-a-note-on-embedded-figures)
  - [2.3 neutralization titer figure with paired points](#23-neutralization-titer-figure-with-paired-points)
  - [2.4 Dose-response curve](#24-dose-response-curve)
3. [Format data](#format-data)
  - [3.1 Metadata tables](#metadata-tables)
    - [3.1.1 common tables](#common-tables)
    - [3.1.2 `vaccines`](#vaccines)
  - [3.2 Neutralization potency tables]()
    - [3.2.3 `rx_potency`]()
    - [3.2.3 `rx_fold`]()
    - [3.2.4 `ref_isolate_pairs`]()
    - [3.2.2 `subject_plasma`]()
    - [3.2.1 `subject_infections`]()
    - [3.2.1 `subject_vaccines`]()
    - [3.2.1 `subjects`]()
4. [Submit data]()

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

## Step 2: Extracting neutralization data

### 2.1 Common data sources

Neutralization potency data are represented in different ways among papers. Here is a list of different kinds of representations from more accurate (finer granularity) to less accurate.

1. table with plasma id and variant/mutation names
2. dose-response curve of each plasma
3. neutralization titer figure with paired points
4. neutralization titer figure with unpaired points
5. neutralization titer figure with only average value(geomean, mean, etc), in this case, we call it `aggregate data`
6. neutralization titer value from text
7. neutralization titer fold change value

#### 2.1.1 Source data files

Some journals such as _Nature_ also publish the source data of each figure. Authors sometimes also release their source data on GitHub and mentioned that in the paper. Always try to find the source data first. It has the best accuracy and the most detailed data. Even better, it will save you time.

#### 2.1.2 Figures
Most of the papers provide figures plotted with titer/IC50 data points. Those individual data points can be extracted using image processing software and converted back to titer/IC50 data. Adobe Photoshop is recommended for extracting coordinates from bitmap figures. Adobe Illustrator is recommended for extracting coordinates from vectorized figures. Extracting from figures is difficult but usually inevitable. Before you dive into the figures, try to locate other forms of data sources with the same amount of information, such as the source data files (usually in Excel file form) or tables from the same paper.

#### 2.1.3 Summary tables
Summary tables intend to have less information (especially for CP and VP) but are the easiest form for extracting data.


The key information you should pay attention to is:

- `isolate`(s) or `mutation`(s): the control and test variants/mutations in the neutralization testing
- subject and plasma meta-info (dosage, infected variants, collection date or days between immunization, infection, and plasma extraction)
   - for subjects sharing the same meta-info, the plasmas can share the same `subject_name`, which means the `subject_name` is representing a group of people.
- assay (virus isolate or pseudovirus)
- the lower test threshold and upper test threshold

Some papers may repeatedly report the same data using different representations. To reduce the duplication, we require to enter the data with finer granularity.

Given the variety of data-processing and data-visualization programs available to researchers, the figures in each paper will differ in their style, resulting in the need for data extraction techniques particular to each paper.

#### 2.1.4 Granularity
In general, there are four levels of granularity for potency data. To summarize them:

| Aggregation  \  Pairing  | Yes | No |
|--------------------------|-----|----|
| No                       | I   | II |
| Yes                      | III | IV |

The "aggregation" means if the potency data (in this case, most likely to be titer of CP or VP) is aggregated from multiple tests. A common case of aggregated potency data is the study only provides a geometric mean of neutralization titers of plasmas from a group of vaccinated persons. In this case, we are not able to enter non-aggregated data.

The "pairing" means if there are "lines" connected to the results of the control virus (usually D614G, Wuhan, or WA1) and experimental virus (e.g. Delta, Omicron, E484K, etc) when multiple tests against the same virus pairs are available. If the data is non-aggregated but unpaired, we can still have the distribution of the titer but not the fold.

The level I (no aggregation paired data) granularity provides the most detailed data and it is the most preferred data form. If level I is not achievable, level II (no aggregation unpaired data) or level III (aggregated data paired data) is acceptable although level II is still preferred over level III.

Level IV is designated for data set where only fold changes are available. Unlike level I, II, and III data, which can be deposited into the `rx_potency` table, the level IV data can be only deposited into the `rx_fold` table.

### 2.2 A note on embedded figures
The format in which each figure is rendered will be a rasterized image or a vectorized image.

In the case of vectorized images, you can extract the neutralization data using image editors (Adobe Illustrator, Adobe Photoshop, Inkscape, GIMP, etc.) or programming languages (JavaScript, Python, etc.) to open the PDF or image files, from which you can calculate potency values based on the x-y coordinates of each data point.

In the case of rasterized images, you can also __use image editors to mark the points and determine the coordination of each data point__.

### 2.3 neutralization titer figure with paired points

Most commonly, publications use lines to `link/pair` points if the data are from same plasma. You can use numeric suffix like `_1`, `_2` to distinguish different plasmas, or add the section name like `_figure1A_`, `_Fig2B_` to more accurately distinguish plasmas.

Some publications may overlay the paired points data with a [box-plot](https://en.wikipedia.org/wiki/Box_plot). We prefer the paired points if you can measure the value, but if it's hard to distinguish points, you can enter the average value (geomean, mean, etc) in the box plot. Please ignore the confidence interval, currently, we don't store it.

### 2.4 Dose-response curve
In dose-response curve, please pay attention to the titer at 50% neutralization. If the curve doesn't cross the 50% neutralization, that means it's hard to detect the neutralization potency, you may use the lower test threshold as the neutralization titer value.

## Step 3: Formatting data and entering into database
In order to contribute the collected information to the database, the data must be organized in a set of `csv format` tables, each with a set of formatting requirements.

Below lists all the existing tables that you need to update or new tables you need to create. We provide you the description and format of each fields and also an example. All examples show the entry for the study `Haveri21b`, so that you may see a complete example as they relate through all the tables.

The primary key or joint primary keys of a table are highlighted in a bold font face.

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


- the `subject_name` represents an individual or a group of people share the same infection or immunization history (e.g `CP_WT`, `CP_alpha`, etc.).
- if the `subject_name` represents an individual, then the `rx_name` can be the same as `subject_name`
- if the `subject_name` represents a group of people, then the `rx_name` should have suffix like `_1`, `_2` to distinguish plasmas from different people in the same group. (e.g `CP_WT_1`, `CP_WT_2`, ..., `CP_alpha_1`, `CP_alpha_2`, ..., etc.).
- if it's not possible to distinguish a group of people, then all plasma can share same `rx_name`. In this condition, the `rx_name` can be the same as `subject_name`.

#### 3.2.1 [`tables/subject_history/`](/hivdb/covid-drdb-payload/blob/master/tables/subject_history){ref_name}-pth.csv

| Column name      | Description | Format | Default Value |
| ---------------- | ----------- | ------ | ------------- |
| **`ref_name`**       | unique identifier for this paper in the database | `<surname><2-digit year of publication><alphabetical letter if surname is the same>` | |
| **`subject_name`**   | subject identifier represents an individual or a group of people share the same history | Please use underscore to seperate words |  |
| **`event`**          | Immunization events (`1st dose`, `2nd dose`, etc.) and related plasma extraction events (`1st dose isolation`, `2nd dose isolation`, etc.). Infection event (`infection`) and convalescent plasma extraction event (`isolation`).   |        |               |
| `event_date_cmp` | If accurate date is provided in the paper please use '=', otherwise please use '~' |        |  |
| `event_date`     | Date of the event   |        |               |
| `location`       | Country of event |        |               |
| `iso_name`       | infected `iso_name` of convalescent patients |        | If the `event` field is not `infection`, it should be `NULL` |
| `vaccine_name`   | vaccine name from the `vaccine_name` column in the [`vaccines.csv`](/hivdb/covid-drdb-payload/blob/master/tables/vaccines.csv) table are allowed. |        | if the event is not an immunization, it should be `NULL` |
| `severity`       |   Hospitalized or Non-Hospitalized          |        |    default `NULL`           |

The `subject_history.iso_name` field is for recording the infected variants. It's different from `iso_name` in `rx_potency` or `rx_isolate_pairs` which records the control and test variants/mutations in neutralization testing. Most of the time the publication only provides the Pango name or WHO name of the infection, you can find `B.1.1.7 full genome`, `B.1.617.2 full genome` in the `isolates` table, and use them in `subject_history.iso_name`. In rare case, the GISAID ID is available for the specific anonymous patient, you can use the GISAID virus name in `subject_history.iso_name` field. **Note:** `iso_name` will be `NULL` for all events that are **not** `infection`.




For `event`s that represent the immunization (`1st dose`, `2nd dose`, `3rd dose`), the `vaccine_name` column must be specified (in this case, all vaccines were `BNT162b2`). **Note:** for `event` values containing `isolation`, leave `NULL` in the `vaccine_name` column.

For `event`s that represent the extraction of plasma (always represented with values containing `isolation`, in this case `3rd dose isolation`, `isolation`, and `1st dose isolation`), the `event_date` for each `subject_name` will be used for the `collection_date` column in the `rx_plasma` table. **Note:** for `infection` events, the corresponding isolation/extraction event will be simply `isolation`, but for extractions following immunizations the `event` will specify the dose along with `isolation` (`1st dose isolation`, `2nd dose isolation`).

What if the paper didn't mention any date or month? For vaccination, because most of the vaccines were approved for emergency use around Jan 2021, We can assume the first shot was on Jan 1st, 2021. The second shot was 1 month later, the third shot was about 6 months after the second shot. For convalescent plasma, if the patient was infected by the original variant or B.1 variant, the estimated date could be before Sep 30th, 2020. For the Alpha variant and Beta variant, it's about Jan 2021. For the Delta variant, it's about July 2021. For the Omicron variant, it's about Jan 2022. The goal is to record the date as accurately as possible if we can find any information from the paper like days between two shots, days after infection, month of vaccination, etc. 


#### 3.2.2 [`tables/rx_plasma/`](/hivdb/covid-drdb-payload/blob/master/tables/rx_plasma){ref_name}-plasma.csv

Whereas the [`subject_history`](/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#34-tablessubject_historyref_name-pthcsv) table lists the infection and immunization history for groups of patients (abstracted by `subject_name`), the `rx_plasma` table relates the test plasma samples to the subject meta-info.

| Column name        | Description | Format | Default Value |
| ------------------ | ----------- | ------ | ------------- |
| **`ref_name`**         | unique identifier for this paper in the database | `<surname><2-digit year of publication><alphabetical letter if surname is the same>` | |
| **`rx_name`**          | point-level identifier within each `subject_name` | Please use underscore to seperate words |               |
| **`subject_name`**     | subject identifier represents an individual or a group of people share the same history | Please use underscore to seperate words |               |
| `collection_date`  |             | `YYYY-MM-DD` |               |
| `cumulative_group` | Please copy `subject_name` value here_ | Please use underscore to seperate words |               |

The `rx_name` is a free-text field. Here are some suggestions about naming the `rx_name`

- `CP` for convalescent plasma, you may also include the infection variant name if known (e.g. `CP_WT`, `CP_Alpha`, `CP_Beta`)
- A shorthand of vaccine name for vaccinee plasma after immunization (e.g. `BNT` for `BNT162b2`)
- Suffix with time duration (in [`dejnirattisai22-plasma.csv`](/hivdb/covid-drdb-payload/blob/master/tables/rx_plasma/dejnirattisai22-plasma.csv), day 28 is represented by `d28` and month 6 by `mo6`, etc.)
- Suffix with figure letter/number (in [`lechmere21-plasma.csv`](/hivdb/covid-drdb-payload/blob/master/tables/rx_plasma/lechmere21-plasma.csv), figure 2A is represented by `2A` and figure 3B by `3B`, etc.)

**NOTE:** a valid entry in the `plasma` table must represent each (`rx_name` - `subject_name`) pair **only once**. If you find duplicates, that could be

- the `rx_name` is used to represent different plasma samples, you can use suffixes to distinguish them
- the `rx_name` is used to represent same plasma sample from different sectionso of the publication, you may add section name in the `rx_name` to distinguish them


For each plasma entry, the `collection_date` field should match the date of corresponding `-isolation` event in `subject_history`.
- If the plasma is convalescent plasma, it should match the date of `isolation` event
- If the plasma is `1st dose` vaccinee plasma, it should match the date of `1st dose isolation` event. You can apply this rule for other `xxx dose`.



In the case that _individual points_ are available, each `subject_name` corresponds to a set of _individual points_, each with a distinct `rx_name` value. In this example, the `WT_BNT` group specified `subject_name` column represents a set of 63 data points (likely representing 63 different plasma isolation/collection events) in the `rx_name` column, all beginning with `CP_WT_` and ending with their enumeration (`1`, `2`, ... `63`). In other words, these all belong to the same `subject_name`, implying that they all have the same `event`s that are listed in the `subject_history` table; take note of the `2020-09-20` value in the `collection_date` column that corresponds with the `event_date` for the `isolation` `event` for the `WT_BNT` `subject_name` group in the `subject_history` table.

Notice also that the `WT_BNT` `subject_name` also corresponds to a set of 63 points in the `rx_name` column, all beginning with `WT_BNT_1dose_` and ending with their enumeration (`1`, `2`, ... `63`). This set of `WT_BNT_1dose_` values under `rx_name` differ from their `CP_WT_` counterparts, as noted by their differing `collection_date`s (`2020-09-20` and `2021-04-19`, respectively). These `WT_BNT_1dose_` points correspond with the `1st dose isolation` `event` in the `subject_history` table. In summary, **to represent multiple `isolation` `event`s for a `subject_name` group, use distinct `rx_name` labels.**

In the case that data for _aggregates of points_ is collected (i.e a mean or median, etc.), then each _aggregate_ will be treated as a single data point. In this example, the `BNT_Elderly` entry under the `rx_name` column may be a summary of data for a group of patients.


## Submit data

Please see how to submit the data in [Enter neutralization data (submit data)](/hivdb/covid-drdb-payload/wiki/Enter-neutralization-data-(submit-data))
