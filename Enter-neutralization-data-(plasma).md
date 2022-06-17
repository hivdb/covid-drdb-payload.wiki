## Intro

We're curating a database about the drug resistance of SARS-CoV-2 by extracting and organizing data from publications. The database includes treatments of monoclonal antibodies (mAb), plasmas (convalescent and vaccinee plasma), and other antiviral drugs.

**The pipeline of entering data**:

1. Read the paper
2. Extract key data points, and organize them in several Excel tables with correct table headers
3. Format the table to fit the database, and update the corresponding meta data, run the CI tool to check data consistency
4. Create pull request for approval
5. Merge data to the main branch

----

For plasmas or serums, the samples were extracted after SARS-CoV-2 infection or after immunization with any kind of vaccine. The neutralization titers are the most important data. Other metadata are also required because they would affect the titer of plasma neutralization. The subject history for example contains **infection variant**, **vaccine**, **dosage**, **disease severity**, **age**, **infection or immunization date**, etc.

Please see below the guidelines about how to contribute to the database.

1. [Reading and annotating for specific information](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#step-1-reading-and-annotating-for-specific-information)
2. [Extracting neutralization data](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#step-2-extracting-neutralization-data)
  - [2.1 Common data sources](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#21-common-data-sources)
  - [2.2 A note on embedded figures](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#22-a-note-on-embedded-figures)
  - [2.3 neutralization titer figure with paired points](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#23-neutralization-titer-figure-with-paired-points)
  - [2.4 Dose-response curve](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#24-dose-response-curve)
3. [Formatting data and entering into database](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#step-3-formatting-data-and-entering-into-database)
  - [3.1 Update existing tables](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#31-update-existing-tables)
    - [3.1.1 `tables/articles.csv`](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#311-tablesarticlescsv)
    - [3.1.2 `tables/isolates.csv`](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#312-tablesisolatescsv)
    - [3.1.3 `tables/variants.csv`](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#313-tablesvariantscsv)
    - [3.1.4 `tables/isolate_mutations.csv`](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#313-tablesisolate_mutationscsv)
  - [3.2 Create new tables](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#32-create-new-tables)
    - [3.2.1 `tables/subject_history/`](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#321-tablessubject_historyref_name-pthcsv)
    - [3.2.2 `tables/rx_plasma/`](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#322-tablesrx_plasmaref_name-plasmacsv)
    - [3.2.3 `tables/rx_potency/`](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#323-tablesrx_potencyref_name-potcsv)
    - [3.2.4 `tables/ref_isolate_pairs/` ](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#324-tablesref_isolate_pairsref_name-paircsv)
4. [Submitting data](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#step-4-submitting-data)


If you have any issues or questions, please leave your comments on [this issue](/hivdb/covid-drdb-payload/issues/10)


## Step 1: Reading and annotating for specific information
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

```
| ref_name   | doi                         | url  | first_author  | year | date_added | date_updated |
| ---------- | --------------------------- | ---- | ------------- | ---- | ---------- | ------------ |
| Baum20     | 10.1126/science.abd0831     | NULL | "Baum, A"     | 2020 | 2020-06-23 | 2021-07-14   |
| Liu20e     | 10.1038/s41586-020-2571-7   | NULL | "Liu, L"      | 2020 | 2020-07-09 | NULL         |
| Du20       | 10.1016/j.cell.2020.09.035  | NULL | "Du, S"       | 2020 | 2020-09-03 | 2021-07-07   |
| Weisblum20 | 10.7554/elife.61312         | NULL | "Weisblum, Y" | 2020 | 2020-11-04 | NULL         |
| ...        | ...                         | ...  | ...           | ...  | ...        | ...          |
| Haveri21b  | 10.1101/2021.12.22.21268273 | NULL | "Haveri, A"   | 2021 | 2022-01-28 | NULL         |
```

Entry for `Haveri21b` added to end of `articles.csv` on 2022-01-28, and this article is the second paper collected in 2021.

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
| **`iso_name`**      | isolate name |        | |
| `var_name`      | variant name |        | `NULL` |
| `site_directed` | if it's site directed mutation the value is `TRUE`, else it's `FALSE` |        | |
| `gisaid_id`     | GISAID ID | digits after `GIS_ISL_` | `NULL` |
| `genbank_accn`  | Genbank accession number |        | `NULL` |
| `expandable`    | _Placeholder, use default value_            |        | `TRUE` |


Sample: [`tables/isolates.csv`](/hivdb/covid-drdb-payload/blob/master/tables/isolates.csv)

```
|      | iso_name                           | var_name        | site_directed | gisaid_id | genbank_accn | expandable |
| ---- | ---------------------------------- | --------------- | ------------- | --------- | ------------ | ---------- |
| 2    | Unknown variant                    | Unknown variant | FALSE         | NULL      | NULL         | FALSE      |
| ...  | ...                                | ...             | ...           | ...       | ...          | ...        |
| 5    | S:69del+70del+453F+614G+692V+1229I | B.1.1.298       | FALSE         | NULL      | NULL         | TRUE       |
| ...  | ...                                | ...             | ...           | ...       | ...          | ...        |
| 7    | B.1.1.7 full genome                | Alpha           | FALSE         | NULL      | NULL         | TRUE       |
| ...  | ...                                | ...             | ...           | ...       | ...          | ...        |
| 807  | hCoV-19/Finland/1/2020             | B               | FALSE         | 407079    | MT020781.2   | TRUE       |
| ...  | ...                                | ...             | ...           | ...       | ...          | ...        |
| 954  | hCoV-19/Finland/THL-202102301/2021 | Alpha           | FALSE         | 2590786   | NULL         | TRUE       |
| 955  | hCoV-19/Finland/THL-202117309/2021 | Delta           | FALSE         | 2557176   | NULL         | TRUE       |
| 956  | hCoV-19/Finland/THL-202101018/2021 | Beta            | FALSE         | 3471851   | NULL         | TRUE       |
| ...  | ...                                | ...             | ...           | ...       | ...          | ...        |
| 1151 | hCoV-19/Finland/THL-202126660/2021 | Omicron/BA.1    | FALSE         | 8768822   | NULL         | TRUE       |
| ...  | ...                                | ...             | ...           | ...       | ...          | ...        |

(Number column added to emphasize relative locations of each table entry)

```

`Unknown variant` is a special `iso_name` when none of mutation list, variant name is avaialble in the publication.

Some entries have an `iso_name` that is the mutation list itself as shown here with `S:69del+70del+453F+614G+692V+1229I`.

Other entries are the reference mutations of a variant such as `B.1.1.7 full genome`.

For the `Haveri21b` examples detailed below, this paper added the following  `iso_name`s:
- `hCoV-19/Finland/1/2020` (_B_ variant),
- `hCoV-19/Finland/THL-202102301/2021` (_Alpha_ variant)
- `hCoV-19/Finland/THL-202117309/2021` (_Delta_ variant)
- `hCoV-19/Finland/THL-202101018/2021` (_Beta_ variant)
- `hCoV-19/Finland/THL-202126660/2021` (_Omicron/BA.1_ variant)

#### 3.1.3 [`tables/variants.csv`](/hivdb/covid-drdb-payload/blob/master/tables/variants.csv)

Each isolate listed in the `isolates.csv` table has a list of mutations that are recorded in the `isolate_mutations.csv` table.

If you are adding a new isolate(s) to the `isolates.csv` table, then you also need to add the mutation list into the `isolate_mutations.csv` table.

To add the mutation list of an isolate, editing [`tables/isolate_mutations.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/isolate_mutations.csv) and appending one row per each mutation with following columns:

| Column               | Description                                                           | Required |
|----------------------|-----------------------------------------------------------------------|----------|
| `var_name`           | Variant name ([naming rule](https://github.com/hivdb/covid-drdb-payload/wiki/Variants,-isolates-and-mutations#naming-rules))                                                                       | Yes      |
| `as_wildtype`        | `TRUE` if this variant should be treated as a wild type; else `FALSE` | Yes      |
| `consensus_availability` | Auto-generated column, always put `FALSE` when adding new items   | Yes      |

#### 3.1.4 [`tables/isolate_mutations.csv`](/hivdb/covid-drdb-payload/blob/master/tables/isolate_mutations.csv)

Each isolate listed in the `isolates.csv` table has a list of mutations that are recorded in the `isolate_mutations.csv` table.

If you are adding a new isolate(s) to the `isolates.csv` table, then you also need to add the mutation list into the `isolate_mutations.csv` table.

| Column name     | Description | Format | Default Value |
| --------------- | ----------- | ------ | ------------- |
| **`iso_name`**      | isolate name |        |               |
| `gene`          | gene name can be found [here](/hivdb/covid-drdb-payload/blob/master/tables/genes.csv)            |        |               |
| `position`      | relative position within the gene            |        |               |
| `amino_acid`    | amino acid mutation, one letter format            |        |               |
| `count`         |             |        | `NULL` |
| `total`         |             |        | `NULL` |


Sample: [`tables/isolate_mutations.csv`](/hivdb/covid-drdb-payload/blob/master/tables/isolate_mutations.csv)
```
|      | iso_name                           | gene  | position | amino_acid | count | total |
| ---- | ---------------------------------- | ----  | -------- | ---------- | ----- | ----- |
| 18   | S:69del+70del+453F+614G+692V+1229I | S     |69        | del        | NULL  | NULL  |
| 19   | S:69del+70del+453F+614G+692V+1229I | S     |70        | del        | NULL  | NULL  |
| 20   | S:69del+70del+453F+614G+692V+1229I | S     |453       | F          | NULL  | NULL  |
| 21   | S:69del+70del+453F+614G+692V+1229I | S     |614       | G          | NULL  | NULL  |
| 22   | S:69del+70del+453F+614G+692V+1229I | S     |692       | V          | NULL  | NULL  |
| 23   | S:69del+70del+453F+614G+692V+1229I | S     |1229      | I          | NULL  | NULL  |
| ...  | ...                                | ...   | ...      | ...        | ...   | ...   |
| 37   | B.1.1.7 full genome                | N     | 3        | L          | NULL  | NULL  |
| 38   | B.1.1.7 full genome                | N     | 235      | F          | NULL  | NULL  |
| ...  | ...                                | ...   | ...      | ...        | ...   | ...   |
| 61   | B.1.1.7 full genome                | N     | 204      | R          | NULL  | NULL  |
| ...  | ...                                | ...   | ...      | ...        | ...   | ...   |
| 4223 | hCoV-19/Finland/1/2020             | S     | 49       | Y          | NULL  | NULL  |
| ...  | ...                                | ...   | ...      | ...        | ...   | ...   |
| 5736 | hCoV-19/Finland/THL-202102301/2021 | PLpro | 183      | I          | NULL  | NULL  |
| 5737 | hCoV-19/Finland/THL-202102301/2021 | PLpro | 890      | D          | NULL  | NULL  |
| ...  | ...                                | ...   | ...      | ...        | ...   | ...   |
| 5761 | hCoV-19/Finland/THL-202102301/2021 | N     | 235      | F          | NULL  | NULL  |
| 5762 | hCoV-19/Finland/THL-202117309/2021 | nsp2  | 215      | I          | NULL  | NULL  |
| 5763 | hCoV-19/Finland/THL-202117309/2021 | PLpro | 488      | S          | NULL  | NULL  |
| ...  | ...                                | ...   | ...      | ...        | ...   | ...   |
| 5793 | hCoV-19/Finland/THL-202117309/2021 | N     | 377      | Y          | NULL  | NULL  |
| 5794 | hCoV-19/Finland/THL-202101018/2021 | nsp2  | 85       | I          | NULL  | NULL  |
| 5795 | hCoV-19/Finland/THL-202101018/2021 | PLpro | 837      | N          | NULL  | NULL  |
| ...  | ...                                | ...   | ...      | ...        | ...   | ...   |
| 5811 | hCoV-19/Finland/THL-202101018/2021 | N     | 205      | I          | NULL  | NULL  |
| ...  | ...                                | ...   | ...      | ...        | ...   | ...   |
| 9853 | hCoV-19/Finland/THL-202126660/2021 | PLpro | 38       | R          | NULL  | NULL  |
| 9854 | hCoV-19/Finland/THL-202126660/2021 | PLpro | 1265     | del        | NULL  | NULL  |
| ...  | ...                                | ...   | ...      | ...        | ...   | ...   |
| 9911 | hCoV-19/Finland/THL-202126660/2021 | N     | 204      | R          | NULL  | NULL  |

(Number column added to aid in counting mutations, see below)
```


Mutation lists for `iso_name`s:
- `S:69del+70del+453F+614G+692V+1229I` (_B.1.1.298_ variant, complete list of 7 mutations, note that the mutations listed reflect the `iso_name`)
- `B.1.1.7 full genome` (_Alpha_ variant reference mutations)

For the `Haveri21b` examples recorded below:
- `hCoV-19/Finland/1/2020` (_B_ variant, complete list of 1 mutation)
- `hCoV-19/Finland/THL-202102301/2021` (_Alpha_ variant, 26 mutations)
- `hCoV-19/Finland/THL-202117309/2021` (_Delta_ variant, 32 mutations)
- `hCoV-19/Finland/THL-202101018/2021` (_Beta_ variant, 18 mutations)
- `hCoV-19/Finland/THL-202126660/2021` (_Omicron/BA.1_ variant, 59 mutations)

### 3.2 Create new tables
The following tables are created for each paper.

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


Example: [`tables/subject_history/haveri21b-pth.csv`](/hivdb/covid-drdb-payload/blob/master/tables/subject_history/haveri21b-pth.csv)
```
| ref_name  | subject_name | event              | event_date_cmp | event_date | location            | iso_name            | vaccine_name | severity |
| --------  | ------------ | ------------------ | -------------- | ---------- | ------------------- | ------------------- | ------------ | -------- |
| Haveri21b | BNT_Elderly  | 1st dose           | ~              | 2021-01-01 | Finland             | NULL                | BNT162b2     | NULL     |
| Haveri21b | BNT_Elderly  | 2nd dose           | ~              | 2021-01-22 | Finland             | NULL                | BNT162b2     | NULL     |
| Haveri21b | BNT_Elderly  | 3rd dose           | ~              | 2021-09-24 | Finland             | NULL                | BNT162b2     | NULL     |
| Haveri21b | BNT_Elderly  | 3rd dose isolation | ~              | 2021-10-24 | Finland             | NULL                | NULL         | NULL     |
| Haveri21b | BNT_HCW      | 1st dose           | ~              | 2021-01-01 | Finland             | NULL                | BNT162b2     | NULL     |
| Haveri21b | BNT_HCW      | 2nd dose           | ~              | 2021-01-22 | Finland             | NULL                | BNT162b2     | NULL     |
| Haveri21b | BNT_HCW      | 3rd dose           | ~              | 2021-09-24 | Finland             | NULL                | BNT162b2     | NULL     |
| Haveri21b | BNT_HCW      | 3rd dose isolation | ~              | 2021-10-24 | Finland             | NULL                | NULL         | NULL     |
| Haveri21b | BNT_HCW      | 3rd dose isolation | ~              | 2021-11-23 | Finland             | NULL                | NULL         | NULL     |
| Haveri21b | WT_BNT       | infection          | ~              | 2020-08-01 | Finland             | B.1 full genome     | NULL         | NULL     |
| Haveri21b | WT_BNT       | isolation          | ~              | 2020-09-20 | Finland             | NULL                | NULL         | NULL     |
| Haveri21b | WT_BNT       | 1st dose           | ~              | 2021-03-20 | Finland             | NULL                | BNT162b2     | NULL     |
| Haveri21b | WT_BNT       | 1st dose isolation | ~              | 2021-04-19 | Finland             | NULL                | NULL         | NULL     |
| Haveri21b | Alpha_BNT    | infection          | ~              | 2021-01-01 | Finland             | B.1.1.7 full genome | NULL         | NULL     |
| Haveri21b | Alpha_BNT    | isolation          | ~              | 2021-02-20 | Finland             | NULL                | NULL         | NULL     |
| Haveri21b | Alpha_BNT    | 1st dose           | ~              | 2021-08-20 | Finland             | NULL                | BNT162b2     | NULL     |
| Haveri21b | Alpha_BNT    | 1st dose isolation | ~              | 2021-09-19 | Finland             | NULL                | NULL         | NULL     |
| Haveri21b | Beta_BNT     | infection          | ~              | 2021-01-01 | Finland             | B.1.351 full genome | NULL         | NULL     |
| Haveri21b | Beta_BNT     | isolation          | ~              | 2021-02-20 | Finland             | NULL                | NULL         | NULL     |
| Haveri21b | Beta_BNT     | 1st dose           | ~              | 2021-08-20 | Finland             | NULL                | BNT162b2     | NULL     |
| Haveri21b | Beta_BNT     | 1st dose isolation | ~              | 2021-09-19 | Finland             | NULL                | NULL         | NULL     |
```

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

Example: [`tables/rx_plasma/haveri21b-plasma.csv`](/hivdb/covid-drdb-payload/blob/master/tables/rx_plasma/haveri21b-plasma.csv)
```
| ref_name  | rx_name             | subject_name | collection_date | cumulative_group |
| --------- | ------------------- | ------------ | --------------- | ---------------- |
| Haveri21b | BNT_Elderly         | BNT_Elderly  | 2021-10-24      | BNT_Elderly      |
| Haveri21b | BNT_HCW_1m          | BNT_HCW      | 2021-10-24      | BNT_HCW          |
| Haveri21b | BNT_HCW_2m          | BNT_HCW      | 2021-11-23      | BNT_HCW          |
| Haveri21b | CP_WT_1             | WT_BNT       | 2020-09-20      | WT_BNT           |
| Haveri21b | CP_WT_2             | WT_BNT       | 2020-09-20      | WT_BNT           |
| ...       | ...                 | ...          | ...             | ...              |
| Haveri21b | CP_WT_63            | WT_BNT       | 2020-09-20      | WT_BNT           |
| Haveri21b | WT_BNT_1dose_1      | WT_BNT       | 2021-04-19      | WT_BNT           |
| Haveri21b | WT_BNT_1dose_2      | WT_BNT       | 2021-04-19      | WT_BNT           |
| ...       | ...                 | ...          | ...             | ...              |
| Haveri21b | WT_BNT_1dose_63     | WT_BNT       | 2021-04-19      | WT_BNT           |
| Haveri21b | CP_Alpha_1          | Alpha_BNT    | 2021-02-20      | Alpha_BNT        |
| Haveri21b | CP_Alpha_2          | Alpha_BNT    | 2021-02-20      | Alpha_BNT        |
| ...       | ...                 | ...          | ...             | ...              |
| Haveri21b | CP_Alpha_100        | Alpha_BNT    | 2021-02-20      | Alpha_BNT        |
| Haveri21b | Alpha_BNT_1dose_1   | Alpha_BNT    | 2021-09-19      | Alpha_BNT        |
| Haveri21b | Alpha_BNT_1dose_2   | Alpha_BNT    | 2021-09-19      | Alpha_BNT        |
| ...       | ...                 | ...          | ...             | ...              |
| Haveri21b | Alpha_BNT_1dose_100 | Alpha_BNT    | 2021-09-19      | Alpha_BNT        |
| Haveri21b | CP_Beta_1           | Beta_BNT     | 2021-02-20      | Beta_BNT         |
| Haveri21b | CP_Beta_2           | Beta_BNT     | 2021-02-20      | Beta_BNT         |
| ...       | ...                 | ...          | ...             | ...              |
| Haveri21b | CP_Beta_25          | Beta_BNT     | 2021-02-20      | Beta_BNT         |
| Haveri21b | Beta_BNT_1dose_1    | Beta_BNT     | 2021-09-19      | Beta_BNT         |
| Haveri21b | Beta_BNT_1dose_2    | Beta_BNT     | 2021-09-19      | Beta_BNT         |
| ...       | ...                 | ...          | ...             | ...              |
| Haveri21b | Beta_BNT_1dose_30   | Beta_BNT     | 2021-09-19      | Beta_BNT         |
```

In the case that _individual points_ are available, each `subject_name` corresponds to a set of _individual points_, each with a distinct `rx_name` value. In this example, the `WT_BNT` group specified `subject_name` column represents a set of 63 data points (likely representing 63 different plasma isolation/collection events) in the `rx_name` column, all beginning with `CP_WT_` and ending with their enumeration (`1`, `2`, ... `63`). In other words, these all belong to the same `subject_name`, implying that they all have the same `event`s that are listed in the `subject_history` table; take note of the `2020-09-20` value in the `collection_date` column that corresponds with the `event_date` for the `isolation` `event` for the `WT_BNT` `subject_name` group in the `subject_history` table.

Notice also that the `WT_BNT` `subject_name` also corresponds to a set of 63 points in the `rx_name` column, all beginning with `WT_BNT_1dose_` and ending with their enumeration (`1`, `2`, ... `63`). This set of `WT_BNT_1dose_` values under `rx_name` differ from their `CP_WT_` counterparts, as noted by their differing `collection_date`s (`2020-09-20` and `2021-04-19`, respectively). These `WT_BNT_1dose_` points correspond with the `1st dose isolation` `event` in the `subject_history` table. In summary, **to represent multiple `isolation` `event`s for a `subject_name` group, use distinct `rx_name` labels.**

In the case that data for _aggregates of points_ is collected (i.e a mean or median, etc.), then each _aggregate_ will be treated as a single data point. In this example, the `BNT_Elderly` entry under the `rx_name` column may be a summary of data for a group of patients.

#### 3.2.3 [`tables/rx_potency/`](/hivdb/covid-drdb-payload/blob/master/tables/rx_potency){ref_name}-pot.csv

The potency CSV file is required for level I to III data. It should be created under folder [`tables/rx_potency`](https://github.com/hivdb/covid-drdb-payload/tree/master/tables/rx_potency). The naming convention is `<refid>-pot.csv` (e.g. `bloom21-pot.csv`), all lowercase. Template CSV [`templates/rx_potency.csv`](https://github.com/hivdb/covid-drdb-payload/tree/master/templates/rx_potency.csv) can be copy & paste to the destination and further edited:


| Column name           | Description | Format | Default Value |
| --------------------  | ----------- | ------ | ------------- |
| **`ref_name`**            | unique identifier for this paper in the database | `<surname><2-digit year of publication><alphabetical letter if surname is the same>` | |
| **`rx_name`**             | point-level identifier (for paired point data) or group-level identifier (aggregate data) | Please use underscore to seperate words |               |
| **`iso_name`**            | the isolate that is tested against the plasma of this `rx_name`  | **Must be a value from the `iso_name` column in the [`isolates.csv`](/hivdb/covid-drdb-payload/blob/master/tables/isolates.csv) table** |               |
| `section`             | Figure, table, supplementary content or paragraph number from which this data is extracted | `Figure {figure number, including 'S' for supplemental data}` or `Table {table number}` |               |
| **`assay_name`**          |  | **Must be a value from the `assay_name` column in the [`assays.csv`](/hivdb/covid-drdb-payload/blob/master/tables/assays.csv) data table** |               |
| **`potency_type`**        | NT50, NT80, NT90, A full list of the enum can be found from the [schema](https://github.com/hivdb/covid-drdb/blob/master/schema.dbml).   |        |               |
| `potency`             | neutralization titer            |        |               |
| `cumulative_count`    | Number of data points share the same potency result. If this is an individual point, then `1`, otherwise it's the group size |        |               |
| `potency_upper_limit` | Upper limit of neutralization assay test | `integer` |               |
| `potency_lower_limit` | Lower limit of neutralization assay test | `integer greater than or equal to 1`; any value lower than this are brought to `1` |               |
| `potency_unit`        | The unit of the potency value |               | `NULL`
| `date_added`          | the date when this paper has been submitted to the database | `YYYY-MM-DD` |               |

Example: [`tables/rx_potency/haveri21b-pot.csv`](/hivdb/covid-drdb-payload/blob/master/tables/rx_potency/haveri21b-pot.csv)
```
| ref_name  | rx_name             | iso_name                           | section  | assay_name    | potency_type | potency | cumulative_count | potency_upper_limit | potency_lower_limit | potency_unit | date_added |
| --------  | ------------------- | ---------------------------------- | -------- | ------------- | ------------ | ------- | ---------------- | ------------------- | ------------------- | ------------ | ---------- |
| Haveri21b | BNT_Elderly         | hCoV-19/Finland/1/2020             | Table 1  | Virus isolate | NT50         | 180     | 7                | 2048                | 4                   | NULL         | 2022-01-28 |
| Haveri21b | BNT_HCW_1m          | hCoV-19/Finland/1/2020             | Table 1  | Virus isolate | NT50         | 290     | 7                | 2048                | 4                   | NULL         | 2022-01-28 |
| Haveri21b | BNT_HCW_2m          | hCoV-19/Finland/1/2020             | Table 1  | Virus isolate | NT50         | 420     | 8                | 2048                | 4                   | NULL         | 2022-01-28 |
| Haveri21b | BNT_Elderly         | hCoV-19/Finland/THL-202117309/2021 | Table 1  | Virus isolate | NT50         | 24      | 7                | 2048                | 4                   | NULL         | 2022-01-28 |
| Haveri21b | BNT_HCW_1m          | hCoV-19/Finland/THL-202117309/2021 | Table 1  | Virus isolate | NT50         | 140     | 7                | 2048                | 4                   | NULL         | 2022-01-28 |
| Haveri21b | BNT_HCW_2m          | hCoV-19/Finland/THL-202117309/2021 | Table 1  | Virus isolate | NT50         | 150     | 8                | 2048                | 4                   | NULL         | 2022-01-28 |
| Haveri21b | BNT_Elderly         | hCoV-19/Finland/THL-202101018/2021 | Table 1  | Virus isolate | NT50         | 12      | 7                | 2048                | 4                   | NULL         | 2022-01-28 |
| Haveri21b | BNT_HCW_1m          | hCoV-19/Finland/THL-202101018/2021 | Table 1  | Virus isolate | NT50         | 64      | 7                | 2048                | 4                   | NULL         | 2022-01-28 |
| Haveri21b | BNT_HCW_2m          | hCoV-19/Finland/THL-202101018/2021 | Table 1  | Virus isolate | NT50         | 78      | 8                | 2048                | 4                   | NULL         | 2022-01-28 |
| Haveri21b | BNT_Elderly         | hCoV-19/Finland/THL-202126660/2021 | Table 1  | Virus isolate | NT50         | 6.7     | 7                | 2048                | 4                   | NULL         | 2022-01-28 |
| Haveri21b | BNT_HCW_1m          | hCoV-19/Finland/THL-202126660/2021 | Table 1  | Virus isolate | NT50         | 24      | 7                | 2048                | 4                   | NULL         | 2022-01-28 |
| Haveri21b | BNT_HCW_2m          | hCoV-19/Finland/THL-202126660/2021 | Table 1  | Virus isolate | NT50         | 41      | 8                | 2048                | 4                   | NULL         | 2022-01-28 |
| Haveri21b | CP_WT_1             | hCoV-19/Finland/1/2020             | Figure 4 | Virus isolate | NT50         | 96      | 1                | 4096                | 4                   | NULL         | 2022-01-28 |
| Haveri21b | CP_WT_2             | hCoV-19/Finland/1/2020             | Figure 4 | Virus isolate | NT50         | 96      | 1                | 4096                | 4                   | NULL         | 2022-01-28 |
| ...       | ...                 | ...                                | ...      | ...           | ...          | ...     | ...              | ...                 | ...                 | ...          | ...        |
| Haveri21b | CP_WT_63            | hCoV-19/Finland/THL-202126660/2021 | Figure 4 | Virus isolate | NT50         | 2       | 1                | 4096                | 4                   | NULL         | 2022-01-28 |
| Haveri21b | WT_BNT_1dose_1      | hCoV-19/Finland/1/2020             | Figure 4 | Virus isolate | NT50         | 4096    | 1                | 4096                | 4                   | NULL         | 2022-01-28 |
| Haveri21b | WT_BNT_1dose_2      | hCoV-19/Finland/1/2020             | Figure 4 | Virus isolate | NT50         | 3072    | 1                | 4096                | 4                   | NULL         | 2022-01-28 |
| ...       | ...                 | ...                                | ...      | ...           | ...          | ...     | ...              | ...                 | ...                 | ...          | ...        |
| Haveri21b | WT_BNT_1dose_63     | hCoV-19/Finland/THL-202126660/2021 | Figure 4 | Virus isolate | NT50         | 4       | 1                | 4096                | 4                   | NULL         | 2022-01-28 |
| Haveri21b | CP_Alpha_1          | hCoV-19/Finland/1/2020             | Figure 4 | Virus isolate | NT50         | 1024    | 1                | 4096                | 4                   | NULL         | 2022-01-28 |
| Haveri21b | CP_Alpha_2          | hCoV-19/Finland/1/2020             | Figure 4 | Virus isolate | NT50         | 256     | 1                | 4096                | 4                   | NULL         | 2022-01-28 |
| ...       | ...                 | ...                                | ...      | ...           | ...          | ...     | ...              | ...                 | ...                 | ...          | ...        |
| Haveri21b | CP_Alpha_100        | hCoV-19/Finland/THL-202126660/2021 | Figure 4 | Virus isolate | NT50         | 2       | 1                | 4096                | 4                   | NULL         | 2022-01-28 |
| Haveri21b | Alpha_BNT_1dose_1   | hCoV-19/Finland/1/2020             | Figure 4 | Virus isolate | NT50         | 4096    | 1                | 4096                | 4                   | NULL         | 2022-01-28 |
| Haveri21b | Alpha_BNT_1dose_2   | hCoV-19/Finland/1/2020             | Figure 4 | Virus isolate | NT50         | 4096    | 1                | 4096                | 4                   | NULL         | 2022-01-28 |
| ...       | ...                 | ...                                | ...      | ...           | ...          | ...     | ...              | ...                 | ...                 | ...          | ...        |
| Haveri21b | Alpha_BNT_1dose_100 | hCoV-19/Finland/THL-202126660/2021 | Figure 4 | Virus isolate | NT50         | 12      | 1                | 4096                | 4                   | NULL         | 2022-01-28 |
| Haveri21b | CP_Beta_1           | hCoV-19/Finland/1/2020             | Figure 4 | Virus isolate | NT50         | 64      | 1                | 4096                | 4                   | NULL         | 2022-01-28 |
| Haveri21b | CP_Beta_2           | hCoV-19/Finland/1/2020             | Figure 4 | Virus isolate | NT50         | 8       | 1                | 4096                | 4                   | NULL         | 2022-01-28 |
| ...       | ...                 | ...                                | ...      | ...           | ...          | ...     | ...              | ...                 | ...                 | ...          | ...        |
| Haveri21b | CP_Beta_25          | hCoV-19/Finland/THL-202126660/2021 | Figure 4 | Virus isolate | NT50         | 2       | 1                | 4096                | 4                   | NULL         | 2022-01-28 |
| Haveri21b | Beta_BNT_1dose_1    | hCoV-19/Finland/1/2020             | Figure 4 | Virus isolate | NT50         | 2048    | 1                | 4096                | 4                   | NULL         | 2022-01-28 |
| Haveri21b | Beta_BNT_1dose_2    | hCoV-19/Finland/1/2020             | Figure 4 | Virus isolate | NT50         | 512     | 1                | 4096                | 4                   | NULL         | 2022-01-28 |
| ...       | ...                 | ...                                | ...      | ...           | ...          | ...     | ...              | ...                 | ...                 | ...          | ...        |
| Haveri21b | Beta_BNT_1dose_30   | hCoV-19/Finland/THL-202126660/2021 | Figure 4 | Virus isolate | NT50         | 2       | 1                | 4096                | 4                   | NULL         | 2022-01-28 |
```

Note that the first rows (represented by `Table 1` under the `section` column) represent _aggregate_ data, whereas all the rows that follow (represented by `Figure 4` under the `section` column) represent _paired point_ data. As such, the `Table 1` rows represent their aggregations of 7 or 8 samples with `7` or `8` under the `cumulative_count`, whereas **all _paired point_ data points will be represented by a `1` under the `cumulative_count` column**.

You may round each potency value to integer.

#### 3.2.4 [`tables/ref_isolate_pairs/`](/hivdb/covid-drdb-payload/blob/master/tables/ref_isolate_pairs){ref_name}-pair.csv

The isolate pairing CSV file is required for level I to III data. It should be created under folder [`tables/ref_isolate_pairs`](https://github.com/hivdb/covid-drdb-payload/tree/master/tables/ref_isolate_pairs). The naming convention is `<refid>-pair.csv` (e.g. `bloom21-pair.csv`), all lowercase. Template CSV [`templates/ref_isolate_pairs.csv`](https://github.com/hivdb/covid-drdb-payload/tree/master/templates/ref_isolate_pairs.csv) can be copy & paste to the destination and further edited:

This table records which variants/mutations is the _control_, and which variants/mutations is the _test_. Most of the time the _control_ is wildtype SARS-CoV-2 or with the `B.1` `D614G` mutation.

In general, an `rx_potency` item should either refer to a control isolate or an experimental isolate listed in this table.


| Column name        | Description | Format | Default Value |
| ------------------ | ----------- | ------ | ------------- |
| **`ref_name`**         | The RefID of the study | `<surname><2-digit year of publication><alphabetical letter if surname is the same>` | |
| **`control_iso_name`** | control isolate name | **Must be a value from the `iso_name` column in the [`isolates.csv`](/hivdb/covid-drdb-payload/blob/master/tables/isolates.csv) table** |               |
| **`iso_name`**         | test isolate name   | **Must be a value from the `iso_name` column in the [`isolates.csv`](/hivdb/covid-drdb-payload/blob/master/tables/isolates.csv) table** |               |

Example: [`tables/ref_isolate_pairs/haveri21b-pair.csv`](/hivdb/covid-drdb-payload/blob/master/tables/ref_isolate_pairs/haveri21b-pair.csv)

```
| ref_name  | control_iso_name       | iso_name                           |
| --------- | ---------------------- | ---------------------------------- |
| Haveri21b | hCoV-19/Finland/1/2020 | hCoV-19/Finland/THL-202117309/2021 |
| Haveri21b | hCoV-19/Finland/1/2020 | hCoV-19/Finland/THL-202101018/2021 |
| Haveri21b | hCoV-19/Finland/1/2020 | hCoV-19/Finland/THL-202126660/2021 |
| Haveri21b | hCoV-19/Finland/1/2020 | hCoV-19/Finland/THL-202102301/2021 |
```

In this example, the control isolate is `hCoV-19/Finland/1/2020` (_B_ variant), and is the comparison against `hCoV-19/Finland/THL-202117309/2021` (_Delta_ variant), `hCoV-19/Finland/THL-202101018/2021` (_Beta_ variant), `hCoV-19/Finland/THL-202126660/2021` (_Omicron/BA.1_ variant), and `hCoV-19/Finland/THL-202102301/2021` (_Alpha_ variant).

## Step 4: Submit data

Please see how to submit the data in [Entering neutralization data (submit data)](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(submit-data))
