## Intro
For monoclonal antibodies (mAbs), the most important drugs are the mAbs in clinical trials or under Emergency Use Authorization (EUA).

## Steps

1. [Read the paper and annotate key information]()
2. [Extract neutralization data]()
  - [2.1 A note on embedded figures](#21-a-note-on-embedded-figures)
  - [2.2 Dose-responsive curve](#22-dose-responsive-curve)
3. [Format data and entering into database](#step-3-formatting-data-and-entering-into-database)
  - [3.1 Update existing tables](#31-update-existing-tables)
    - [3.1.1 `tables/articles.csv`](#311-tablesarticlescsv)
    - [3.1.2 `tables/isolates.csv`](#312-tablesisolatescsv)
    - [3.1.3 `tables/variants.csv`](#313-tablesvariantscsv)
    - [3.1.4 `tables/isolate_mutations.csv`](#314-tablesisolate_mutationscsv)
    - [3.1.5 `tables/antibodies.csv`](#315-tablesantibodiescsv)
  - [3.2 Create specific tables for the publication](#32-create-specific-tables-for-the-publication)
    - [3.2.1 `tables/rx_antibodies/`](#321-tablesrx_antibodiesref_name-mabcsv)
    - [3.2.2 `tables/rx_potency/`](#322-tablesrx_potencyref_name-potcsv)
    - [3.2.3 `tables/ref_isolate_pairs/` ](#323-tablesref_isolate_pairsref_name-paircsv)
4. [Submitting data](#step-4-submitting-data)


If you have any issues or questions, please [create a new issue](https://github.com/hivdb/covid-drdb-payload/issues/new/choose).


## Read the paper and annotate key information

Please pay attention to the information below:

- basic information of the paper
    - first author's name
    - [`doi`](https://en.wikipedia.org/wiki/Digital_object_identifier), for publications without DOI, please provide URL
    - `year` of publication
- names of mAbs
    - mAbs which have many names we will use one as the main name, others as synonym names.
- Neutralizing `potency`, the most important data is `50% neutralization concentration (IC50)`, we also record IC80, IC90 data if available.
- `isolate`s of SARS-CoV-2 variants or `mutation`s that are tested for neutralization susceptibility
    - please check the control and test `isolate` or `mutation`
- neutralization assay: live virus or pseudovirus

In a publication, you can find the information in the `Abstract` section, `Method` section, `Result` section, or supplementary content.

## Extract neutralization data

Neutralization potency data are represented in different ways among papers. Here is a list of different kinds of representations from more accurate (finer granularity) to less accurate.

1. table with mAbs and corresponding IC50 values
2. dose-responsive curve
3. neutralization concentration value from text
4. neutralization concentration fold change value

The key information is the same:

- `isolate`(s) or `mutation`(s): the control and test variants/mutations in the neutralization testing
- mAb name
- assay (virus isolate or pseudovirus)
- the lower test threshold and upper test threshold

If the paper reported IC50 value, it should be stored in the `rx_potency` table, the fold change will be calculated by our program. If the paper only provided fold change compared with control, it should be stored in the `rx_fold` table.

Some papers may repeatedly report the same data using different representations. To reduce the duplication, we require to enter the data with finer granularity.

Given the variety of data-processing and data-visualization programs available to researchers, the figures in each paper will differ in their style, resulting in the need for data extraction techniques particular to each paper.

### 2.1 A note on embedded figures
The format in which each figure is rendered will be a rasterized image or a vectorized image.

In the case of vectorized images, you can extract the neutralization data using image editors (Adobe Illustrator, Adobe Photoshop, Inkscape, GIMP, etc.) or programming languages (JavaScript, Python, etc.) to open the PDF or image files, from which you can calculate potency values based on the x-y coordinates of each data point.

In the case of rasterized images, you can also __use image editors to mark the points and determine the coordination of each data point__.

### 2.2 Dose-responsive curve
In dose-responsive curve, please pay attention to the titer at 50% neutralization. If the curve doesn't cross the 50% neutralization, that means it's hard to detect the neutralization potency, you may use the lower test threshold as the neutralization titer value.

## Step 3: Formatting data and entering into database
In order to contribute the collected information to the database, the data must be organized in a set of `csv format` tables, each with a set of formatting requirements.

Below lists all the existing tables that you need to update or new tables you need to create. We provide you with the description and format of each fields and also an example. All examples show the entry for the study `Chen21`, so that you may see a complete example as they relate through all the tables.

The primary key or joint primary keys of a table are highlighted in a bold font face.

### 3.1 Update existing tables 

#### 3.1.1 [`tables/articles.csv`](/hivdb/covid-drdb-payload/blob/master/tables/articles.csv)

A unique reference ID (RefID) is assigned to each study. A full list of assigned RefID and the study identifiers can be found [here][References.docx]. **To add a new study, you can use a temporary RefID following this format**:

```
<Last name of first author><Two digit year>[Suffix to avoid conflicts]
```

> For examples, Diamond21 stands for a study published in 2021 and the last name of its first author is "Diamond". Li21c stands for a study published in 2021, the last name of the first author is "Li", and it is the third paper of the year 2021 we added has "Li" as its first author's last name. However, we don't append "a" to a RefID, means we don't use "Li21a" - the name should be "Li21".
>
> For study published by organizations without knowing the name of first author, we use the organization name. E.g. FDA21, WHO21, etc.
>
> Note: always search the [reference list][References.docx] for conflicts before you coined a RefID. The RefID will become permanent and added to the reference list once we accepted your pull request.

Once you have a temporary RefID, you can add the reference item to [`tables/articles.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/articles.csv). Open the CSV file using a text editor or a spreadsheet editor such as Microsoft Excel. A new row with following seven columns should be added with the information of the new study:


| Column name   | Description | Format | Default Value | Required?                                              |
| ------------- | ----------- | ------ | ------------- |--------------------------------------------------------|
| **`ref_name`**| RefID       |               | | Yes |
| `doi`         | DOI identifier, start with "10." |       |               | Yes for most peer-reviewed and MedRxiv/BioRxiv studies  |
| `url`         |  URL/Link     |        | `NULL` | Yes if DOI is not available  |
| `first_author`|  First author's name |  `Last, Initials (no dots)` |               |  Yes    |
| `year`        | Year of publication | `YYYY` |               | Yes |
| `date_added`  | Date when this study is added | `YYYY-MM-DD` |               | Yes |
| `date_updated`| Date when this study is updated      | `YYYY-MM-DD` | `NULL`      | |

> If you are using Microsoft Excel, you need to covert all date columns to format "YYYY-MM-DD" and save the CSV files in "CSV UTF-8 (Comma Delimited)" format.

[References.docx]: https://office365stanford-my.sharepoint.com/:x:/g/personal/philiptz_stanford_edu/EWUA2O46j6dPqByWwTpfqIABcUMKVcqrkYNKwSiOPd6c_g?e=mW064T


Sample: [`tables/articles.csv`](/hivdb/covid-drdb-payload/blob/master/tables/articles.csv)

Entry for `Chen21` added to end of `articles.csv` on 2022-02-19, and its entry has last been updated on 2021-06-27

#### 3.1.2 [`tables/isolates.csv`](/hivdb/covid-drdb-payload/blob/master/tables/isolates.csv)

Each neutralization result should be linked to an **isolate**. Each **isolate** should include one or more **mutations**. Each **isolate** can be assigned to a **variant**. Another Wiki page has described the naming convention: [Variants, isolates and mutations](https://github.com/hivdb/covid-drdb-payload/wiki/Variants,-isolates-and-mutations). To add the isolates and mutations to our database, you should first find out what the mutations are:

- Source 1: **GISAID/GenBank**. Many neutralization papers provide GISAID/GenBank accession/name for the viruses used in their studies. You can find out the full length sequences and use our program to extract mutation lists: https://covdb.stanford.edu/sierra/sars2/by-sequences/.
- Source 2: **Author**. Some papers provide the full list of mutations for the viruses. This is our alternative source of the mutation lists if the GISAID/GenBank accessions are not available from the paper. [You may need to convert the gene and position to the DRDB acceptable gene and position](https://github.com/hivdb/covid-drdb-payload/wiki/Variants,-isolates-and-mutations#sars-cov-2-genome--gene-position-conversion-table).
- Source 3: **Consensus**. Some reports only mention the name of the variants or PANGO lineages. We had to use the consensus mutations from Outbreak.info. You may reuse the isolates named "XXX full genome" or "XXX Spike" if they have been created.

If mutations can be found from multiple sources of the above, the smaller source number is preferred (GISAID/GenBank > Author > Consensus).

Both the [`tables/rx_potency/`](/hivdb/covid-drdb-payload/blob/master/tables/rx_potency) and the [`tables/ref_isolate_pairs/`](/hivdb/covid-drdb-payload/blob/master/tables/ref_isolate_pairs) tables have the `iso_name` column, which is used to specify the variants/mutations of SARS-CoV-2 tested in the paper.

If the variants/mutations are not available in the `isolates.csv` table, you should add it along with its mutation list in the `isolate_mutations.csv` table.

| Column name     | Description | Format | Default Value |
| --------------- | ----------- | ------ | ------------- |
| **`iso_name`**      | Isolate name ([naming rule](https://github.com/hivdb/covid-drdb-payload/wiki/Variants,-isolates-and-mutations#naming-rules-1)) |        | |
| `var_name`      | Variant name |        | `NULL` |
| `site_directed` | `TRUE` for virus with single mutation created from lab, else `FALSE` |        | |
| `gisaid_id`     | GISAID ID **without** the prefix `EPI_ISL_` | | `NULL` |
| `genbank_accn`  | Genbank accession number |        | `NULL` |
| `expandable`    | `TRUE` for most case; `FALSE` for non-SARS-CoV-2 viruses            |        | `TRUE` |


Sample: [`tables/isolates.csv`](/hivdb/covid-drdb-payload/blob/master/tables/isolates.csv)

`Unknown variant` is a special `iso_name` when none of mutation list, variant name is avaialble in the publication.

Some entries have an `iso_name` that is the mutation list itself as shown here with `S:417N+484K+501Y+614G`.

Other entries are the reference mutations of a variant such as `B.1.1.7 full genome`.



#### 3.1.3 [`tables/variants.csv`](/hivdb/covid-drdb-payload/blob/master/tables/variants.csv)

If you added a new variant that doesn't exist in [`tables/variants.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/variants.csv), editing `tables/variants.csv` and appending a new row with following columns:

| Column               | Description                                                           | Required |
|----------------------|-----------------------------------------------------------------------|----------|
| `var_name`           | Variant name ([naming rule](https://github.com/hivdb/covid-drdb-payload/wiki/Variants,-isolates-and-mutations#naming-rules))                                                                       | Yes      |
| `as_wildtype`        | `TRUE` if this variant should be treated as a wild type; else `FALSE` | Yes      |
| `consensus_availability` | Auto-generated column, always put `FALSE` when adding new items   | Yes      |


#### 3.1.4 [`tables/isolate_mutations.csv`](/hivdb/covid-drdb-payload/blob/master/tables/isolate_mutations.csv)

Each isolate listed in the `isolates.csv` table has a list of mutations that are recorded in the `isolate_mutations.csv` table.

If you are adding a new isolate(s) to the `isolates.csv` table, then you also need to add the mutation list into the `isolate_mutations.csv` table.

To add the mutation list of an isolate, editing [`tables/isolate_mutations.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/isolate_mutations.csv) and appending one row per each mutation with following columns:

| Column name     | Description | Format | Default Value |
| --------------- | ----------- | ------ | ------------- |
| **`iso_name`**      | isolate name |        |               |
| `gene`          | Gene name (see [SARS-CoV-2 genome / gene position conversion table # column 4](https://github.com/hivdb/covid-drdb-payload/wiki/Variants,-isolates-and-mutations#sars-cov-2-genome--gene-position-conversion-table))            |        |               |
| `position`      | Amino acid position within a gene           |        |               |
| `amino_acid`    | One character amino acid. Mixtures with two AAs may be input as two rows. Mixtures with three or more should not be entered. `ins` for insertion, `del` for deletion, and `stop` for stop codon            |        |               |
| `count`         | Number of AA reads (rarely used)              |        | `NULL` |
| `total`         | Number of position reads (rarely used)            |        | `NULL` |





#### 3.1.5 [`tables/antibodies.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/antibodies.csv)

| Column name         | Description | Format | Default Value |
| ------------------- | ----------- | ------ | ------------- |
| `ab_name`           | mAb main name            |        |               |
| `abbreviation_name` |             |        | default `NULL`              |
| `availability`      | Please see [Steps for updating an mAb's availability and priority](https://github.com/hivdb/covid-drdb-payload/wiki/Steps-for-updating-an-mAb's-availability-and-priority)     |        | default `NULL`              |
| `mature_month`      |             |        | default `NULL`              |
| `institute`         |             |        | default `NULL`              |
| `origin`            |             |        | default `NULL`              |
| `priority`          | Please see [Steps for updating an mAb's availability and priority](https://github.com/hivdb/covid-drdb-payload/wiki/Steps-for-updating-an-mAb's-availability-and-priority)    |        | default `NULL`              |
| `visibility`        |             |        | default `FALSE`              |
| `date_added`        | the date when this entry has been submitted to the database | `YYYY-MM-DD` |               |



### 3.2 Create specific tables for the publication

#### 3.2.1 [`tables/rx_antibodies/`](https://github.com/hivdb/covid-drdb-payload/tree/master/tables/rx_antibodies){ref_name}-mab.csv

For mAbs, a CSV file should be created under folder [`tables/rx_antibodies`](https://github.com/hivdb/covid-drdb-payload/tree/master/tables/rx_antibodies). The naming convention is `<refid>-mab.csv` (e.g. `bloom21-mab.csv`), all lowercase. Template CSV [`templates/rx_antibodies.csv`](https://github.com/hivdb/covid-drdb-payload/tree/master/templates/rx_antibodies.csv) can be copy & paste to the destination and further edited:

| Column               | Description                      | Required      |
|----------------------|----------------------------------|---------------|
| `ref_name`           | The RefID of the study           | Yes           |
| `rx_name`            | A unique name within the study scope. Should be the mAb name used by the author (synonyms is encouraged to be left as is in `rx_name`). A combination of mAbs should be concatenated using the symbol "+".                        | Yes           |
| `ab_name`            | Name of the mAb. All valid mAbs can be found out from [`tables/antibodies.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/antibodies.csv). **Synonyms should be convert to prime name** following the [`tables/antibody_synonyms.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/antibody_synonyms.csv) table. Can be multiple rows for a combination of mAbs. | Yes |

If the antibody doesn't exist in [`tables/antibodies.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/antibodies.csv), you can add it. Avoid using Excel to open the `antibodies.csv` file, it may distort some antibody names such as `2-17`.



#### 3.2.2 [`tables/rx_potency/`](/hivdb/covid-drdb-payload/blob/master/tables/rx_potency){ref_name}-pot.csv

| Column name           | Description | Format | Default Value |
| --------------------  | ----------- | ------ | ------------- |
| **`ref_name`**            | unique identifier for this paper in the database | `<surname><2-digit year of publication><alphabetical letter if surname is the same>` | |
| **`rx_name`**             | point-level identifier (for paired point data) or group-level identifier (aggregate data) | Please use underscore to seperate words |               |
| **`iso_name`**            | the isolate that is tested against the mAb of this `rx_name`  | **Must be a value from the `iso_name` column in the [`isolates.csv`](/hivdb/covid-drdb-payload/blob/master/tables/isolates.csv) table** |               |
| `section`             | Figure, table, supplementary content or paragraph number from which this data is extracted | `Figure {figure number, including 'S' for supplemental data}` or `Table {table number}` |               |
| **`assay_name`**          |  | **Must be a value from the `assay_name` column in the [`assays.csv`](/hivdb/covid-drdb-payload/blob/master/tables/assays.csv) data table** |               |
| **`potency_type`**        | NT50, NT80, NT90, etc   |        |               |
| `potency`             | neutralization titer            |        |               |
| `cumulative_count`    | Number of data points share the same potency result. If this is an individual point, then `1`, otherwise it's the group size |        |               |
| `potency_upper_limit` | Upper limit of neutralization assay test | `integer` |               |
| `potency_lower_limit` | Lower limit of neutralization test threshold            | `integer greater than or equal to 1`; any value lower than this are brought to `1` |               |
| `potency_unit`        | most of time it's `ng/ml` |               | 
| `date_added`          | the date when this paper has been submitted to the database | `YYYY-MM-DD` |       

The following tables are created for each paper. 

#### 3.2.3 [`tables/ref_isolate_pairs/`](/hivdb/covid-drdb-payload/blob/master/tables/ref_isolate_pairs){ref_name}-pair.csv

This table records which variants/mutations is the _control_, and which variants/mutations is the _test_. Most of the time the _control_ is wildtype SARS-CoV-2 or with the `B.1` `D614G` mutation.


| Column name        | Description | Format | Default Value |
| ------------------ | ----------- | ------ | ------------- |
| **`ref_name`**         | unique identifier for this paper in the database | `<surname><2-digit year of publication><alphabetical letter if surname is the same>` | |
| **`control_iso_name`** | control isolate name | **Must be a value from the `iso_name` column in the [`isolates.csv`](/hivdb/covid-drdb-payload/blob/master/tables/isolates.csv) table** |               |
| **`iso_name`**         | test isolate name   | **Must be a value from the `iso_name` column in the [`isolates.csv`](/hivdb/covid-drdb-payload/blob/master/tables/isolates.csv) table** |               |


## Step 4: Submit data

Please see how to submit the data in [Entering neutralization data (submit data)](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(submit-data))
