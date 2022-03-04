# Intro #

Some research publications contain neutralization potency data against monoclonal antibodies (mAb). The most important data is about the mAbs in clinical trials or Emergency Use Authorization (EUA).

The process for contributing to the database:
1. [Reading and annotating for specific information](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(mAb)#step-1-reading-and-annotating-for-specific-information)
2. [Extracting neutralization data](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(mAb)#step-2-extracting-neutralization-data)
  - [2.1 A note on embedded figures](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(mAb)#21-a-note-on-embedded-figures)
  - [2.2 Dose-responsive curve](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(mAb)#22-dose-responsive-curve)
3. [Formatting data and entering into database](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(mAb)#step-3-formatting-data-and-entering-into-database)
  - [3.1 Update existing tables](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(mAb)#31-update-existing-tables)
    - [3.1.1 `tables/articles.csv`](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(mAb)#311-tablesarticlescsv)
    - [3.1.2 `tables/isolates.csv`](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(mAb)#312-tablesisolatescsv)
    - [3.1.3 `tables/isolate_mutations.csv`](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(mAb)#313-tablesisolate_mutationscsv)
    - [3.1.4 `tables/antibodies.csv`](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(mAb)#314-tablesantibodiescsv)
  - [3.2 Create new tables](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(mAb)#32-create-new-tables)
    - [3.2.1 `tables/rx_antibodies/`](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(mAb)#321-tablesrx_antibodiesref_name-mabcsv)
    - [3.2.2 `tables/rx_potency/`](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(mAb)#322-tablesrx_potencyref_name-potcsv)
    - [3.2.3 `tables/ref_isolate_pairs/` ](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(mAb)#323-tablesref_isolate_pairsref_name-paircsv)
4. [Submitting data](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(mAb)#step-4-submitting-data)


If you have any issues or questions, please leave your comments on [this issue](/hivdb/covid-drdb-payload/issues/10)


# Step 1: Reading and annotating for specific information #
The following section describes the information you should look for when reading a paper.

- basic information of the paper
    - first author's name
    - `doi`, the Digital Object Identifier, for publications without DOI, please provide URL
    - `year` of publication
- `isolate`s of SARS-CoV-2 variants or `mutation`s that are tested for neutralization susceptibility
    - please check the control and test `isolate` or `mutation`
- names of mAbs
    - mAbs which have many names we will use one as the main name, others as synonym names. You can find the list in [`tables/antibody_synonyms`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/antibody_synonyms.csv).
- neutralization assay: live virus or pseudovirus; the allowed `assay_name` values are specified in the [`tables/assays.csv`](/hivdb/covid-drdb-payload/blob/master/tables/assays.csv) table
- Neutralizing `potency`, the most important data is `50% neutralization concentration (IC50)`, we also record IC80, IC90 data if available.

In the publication, you can find the information in the `Abstract` section, `Method` section, `Result` section, or supplementary content.

# Step 2: Extracting mAb data #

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

## 2.1 A note on embedded figures ##
The format in which each figure is rendered will be a rasterized image or a vectorized image.

In the case of vectorized images, you can extract the neutralization data using image editors (Adobe Illustrator, Adobe Photoshop, Inkscape, GIMP, etc.) or programming languages (JavaScript, Python, etc.) to open the PDF or image files, from which you can calculate potency values based on the x-y coordinates of each data point.

In the case of rasterized images, you can also __use image editors to mark the points and determine the coordination of each data point__.

## 2.2 Dose-responsive curve ##
In dose-responsive curve, please pay attention to the titer at 50% neutralization. If the curve doesn't cross the 50% neutralization, that means it's hard to detect the neutralization potency, you may use the lower test threshold as the neutralization titer value.

# Step 3: Formatting data and entering into database #
In order to contribute the collected information to the database, the data must be organized in a set of `csv format` tables, each with a set of formatting requirements.

Below lists all the existing tables that you need to update or new tables you need to create. We provide you with the description and format of each fields and also an example. All examples show the entry for the study `Chen21`, so that you may see a complete example as they relate through all the tables.

The primary key or joint primary keys of a table are highlighted in a bold font face.

## 3.1 Update existing tables ##
### 3.1.1 [`tables/articles.csv`](/hivdb/covid-drdb-payload/blob/master/tables/articles.csv) ###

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
| Chen21     | 10.1038/s41591-021-01294-w  | NULL | "Chen, RE"    | 2021 | 2021-02-19 | 2021-06-27   |
```

Entry for `Chen21` added to end of `articles.csv` on 2022-02-19, and its entry has last been updated on 2021-06-27

### 3.1.2 [`tables/isolates.csv`](/hivdb/covid-drdb-payload/blob/master/tables/isolates.csv) ###

Each neutralization result should be linked to an **isolate**. Each **isolate** should include one or more **mutations**. Each **isolate** can be assigned to a **variant**. Another Wiki page has described the naming convention: [Variants, isolates and mutations](https://github.com/hivdb/covid-drdb-payload/wiki/Variants,-isolates-and-mutations). To add the isolates and mutations to our database, you should first find out what the mutations are:

- Source 1: **GISAID/GenBank**. Many neutralization papers provide GISAID/GenBank accession/name for the viruses used in their studies. You can find out the full length sequences and use our program to extract mutation lists: https://covdb.stanford.edu/sierra/sars2/by-sequences/.
- Source 2: **Author**. Some papers provide the full list of mutations for the viruses. This is our alternative source of the mutation lists if the GISAID/GenBank accessions are not available from the paper. [You may need to convert the gene and position to the DRDB acceptable gene and position](https://github.com/hivdb/covid-drdb-payload/wiki/Variants,-isolates-and-mutations#sars-cov-2-genome--gene-position-conversion-table).
- Source 3: **Consensus**. Some reports only mention the name of the variants or PANGO lineages. We had to use the consensus mutations from Outbreak.info. You may reuse the isolates named "XXX full genome" or "XXX Spike" if they have been created.

If mutations can be found from multiple sources of the above, the smaller source number is preferred (GISAID/GenBank > Author > Consensus).

To add the isolate to our database, editing [`tables/isolates.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/isolates.csv) file and appending a new row with following columns:

| Column               | Description                                 | Required                           |
|----------------------|---------------------------------------------|------------------------------------|
| `iso_name`           | Isolate name ([naming rule](https://github.com/hivdb/covid-drdb-payload/wiki/Variants,-isolates-and-mutations#naming-rules-1))                                           | Yes                                |
| `var_name`           | Variant name                                | No (use `NULL` when not assigned)  |
| `site_directed`      | `TRUE` for virus with single mutation created from lab, else `FALSE` | YES       |
| `gisaid_id`          | GISAID ID **without** the prefix `EPI_ISL_` | No (use `NULL` when not available) |
| `genbank_accn`       | GenBank accession                           | No (use `NULL` when not available) |
| `expandable`         | `TRUE` for most case; `FALSE` for non-SARS-CoV-2 viruses | Yes                   |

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
|     | iso_name                              | var_name        | site_directed | gisaid_id | genbank_accn | expandable |
| --- | ------------------------------------- | --------------- | ------------- | --------- | ------------ | ---------- |
| 2   | Unknown variant                       | Unknown variant | FALSE         | NULL      | NULL         | FALSE      |
| ... | ...                                   | ...             | ...           | ...       | ...          | ...        |
| 7   | B.1.1.7 full genome                   | Alpha           | FALSE         | NULL      | NULL         | TRUE       |
| ... | ...                                   | ...             | ...           | ...       | ...          | ...        |
| 140 | P.1 Spike                             | Gamma           | FALSE         | NULL      | NULL         | TRUE       |
| ... | ...                                   | ...             | ...           | ...       | ...          | ...        |
| 340 | S:417N+484K+501Y+614G                 | NULL            | TRUE          | NULL      | NULL         | TRUE       |
| 341 | S:417N+484K+501Y+683G                 | NULL            | TRUE          | NULL      | NULL         | TRUE       |
| 342 | S:417N+501Y                           | NULL            | TRUE          | NULL      | NULL         | TRUE       |
| 343 | S:417N+614G                           | NULL            | TRUE          | NULL      | NULL         | TRUE       |
| ... | ...                                   | ...             | ...           | ...       | ...          | ...        |
| 489 | S:484K+614G                           | NULL            | TRUE          | NULL      | NULL         | TRUE       |
| 490 | S:484K+614G+1176F                     | Zeta            | TRUE          | NULL      | NULL         | TRUE       |
| 491 | WA1+S:484K+614G                       | NULL            | TRUE          | NULL      | NULL         | TRUE       |
| 492 | S:484K+683G                           | NULL            | TRUE          | NULL      | NULL         | TRUE       |
| 493 | S:484K+501Y+614G                      | NULL            | TRUE          | NULL      | NULL         | TRUE       |
| ... | ...                                   | ...             | ...           | ...       | ...          | ...        |
| 551 | S:501Y+614G                           | NULL            | TRUE          | NULL      | NULL         | TRUE       |
| ... | ...                                   | ...             | ...           | ...       | ...          | ...        |
| 574 | S:614G                                | B.1             | TRUE          | NULL      | NULL         | TRUE       |
| 575 | WA1+S:614G                            | B.1             | TRUE          | NULL      | NULL         | TRUE       |
| 576 | S:614G+681R                           | NULL            | TRUE          | NULL      | NULL         | TRUE       |
| 577 | S:614G+681H                           | NULL            | TRUE          | NULL      | NULL         | TRUE       |
| ... | ...                                   | ...             | ...           | ...       | ...          | ...        |
| 615 | S:69del+70del+501Y+614G               | NULL            | TRUE          | NULL      | NULL         | TRUE       |
| ... | ...                                   | ...             | ...           | ...       | ...          | ...        |
| 848 | B.1.351 Spike:-18F+241del-244del-246I | Beta            | FALSE         | NULL      | NULL         | TRUE       |

(Number column added to emphasize relative locations of each table entry)

```

`Unknown variant` is a special `iso_name` when none of mutation list, variant name is avaialble in the publication.

Some entries have an `iso_name` that is the mutation list itself as shown here with `S:417N+484K+501Y+614G`.

Other entries are the reference mutations of a variant such as `B.1.1.7 full genome`.

For the `Chen21` examples detailed below, this paper added the following  `iso_name`s:
- `B.1.1.7 full genome` (_Alpha_ variant)
- `P.1 Spike` (_Gamma_ variant)
- `S:417N+484K+501Y+614G` (_Unspecified_ variant)
- `S:417N+484K+501Y+683G` (_Unspecified_ variant)
- `S:417N+501Y` (_Unspecified_ variant)
- `S:417N+614G` (_Unspecified_ variant)
- `S:484K+614G` (_Unspecified_ variant)
- `S:484K+614G+1176F` (_Zeta_ variant)
- `WA1+S:484K+614G` (_Unspecified_ variant)
- `S:484K+683G` (_Unspecified_ variant)
- `S:484K+501Y+614G` (_Unspecified_ variant)
- `S:501Y+614G` (_Unspecified_ variant)
- `S:614G` (_B.1_ variant)
- `WA1+S:614G` (_B.1_ variant)
- `S:614G+681R` (_Unspecified_ variant)
- `S:614G+681H` (_Unspecified_ variant)
- `S:69del+70del+501Y+614G` (_Unspecified_ variant)
- `B.1.351 Spike:-18F+241del-244del-246I` (_Beta_ variant)

### 3.1.3 [`tables/variants.csv`](/hivdb/covid-drdb-payload/blob/master/tables/variants.csv) ###

If you added a new variant that doesn't exist in [`tables/variants.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/variants.csv), editing `tables/variants.csv` and appending a new row with following columns:

| Column               | Description                                                           | Required |
|----------------------|-----------------------------------------------------------------------|----------|
| `var_name`           | Variant name ([naming rule](https://github.com/hivdb/covid-drdb-payload/wiki/Variants,-isolates-and-mutations#naming-rules))                                                                       | Yes      |
| `as_wildtype`        | `TRUE` if this variant should be treated as a wild type; else `FALSE` | Yes      |
| `consensus_availability` | Auto-generated column, always put `FALSE` when adding new items   | Yes      |


### 3.1.4 [`tables/isolate_mutations.csv`](/hivdb/covid-drdb-payload/blob/master/tables/isolate_mutations.csv) ###

Each isolate listed in the `isolates.csv` table has a list of mutations that are recorded in the `isolate_mutations.csv` table.

If you are adding a new isolate(s) to the `isolates.csv` table, then you also need to add the mutation list into the `isolate_mutations.csv` table.

To add the mutation list of an isolate, editing [`tables/isolate_mutations.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/isolate_mutations.csv) and appending one row per each mutation with following columns:

| Column               | Description                                           | Required                           |
|----------------------|-------------------------------------------------------|------------------------------------|
| `iso_name`           | Isolate name                                          | Yes                                |
| `gene`               | Gene name (see [SARS-CoV-2 genome / gene position conversion table # column 4](https://github.com/hivdb/covid-drdb-payload/wiki/Variants,-isolates-and-mutations#sars-cov-2-genome--gene-position-conversion-table)) | Yes        |
| `position`           | Amino acid position within a gene                     | Yes                                |
| `amino_acid`         | One character amino acid. Mixtures with two AAs may be input as two rows. Mixtures with three or more should not be entered. `ins` for insertion, `del` for deletion, and `stop` for stop codon | Yes                                |
| `count`              | Number of AA reads (rarely used)                      | No (use `NULL` when not available) |
| `total`              | Number of position reads (rarely used)                | No (use `NULL` when not available) |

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
|      | iso_name                              | gene  | position | amino_acid | count | total |
| ---- | ------------------------------------- | ----  | -------- | ---------- | ----- | ----- |
| 18   | S:69del+70del+453F+614G+692V+1229I    | S     | 69       | del        | NULL  | NULL  |
| 19   | S:69del+70del+453F+614G+692V+1229I    | S     | 70       | del        | NULL  | NULL  |
| 20   | S:69del+70del+453F+614G+692V+1229I    | S     | 453      | F          | NULL  | NULL  |
| 21   | S:69del+70del+453F+614G+692V+1229I    | S     | 614      | G          | NULL  | NULL  |
| 22   | S:69del+70del+453F+614G+692V+1229I    | S     | 692      | V          | NULL  | NULL  |
| 23   | S:69del+70del+453F+614G+692V+1229I    | S     | 1229     | I          | NULL  | NULL  |
| ...  | ...                                   | ...   | ...      | ...        | ...   | ...   |
| 37   | B.1.1.7 full genome                   | N     | 3        | L          | NULL  | NULL  |
| 38   | B.1.1.7 full genome                   | N     | 235      | F          | NULL  | NULL  |
| ...  | ...                                   | ...   | ...      | ...        | ...   | ...   |
| 61   | B.1.1.7 full genome                   | N     | 204      | R          | NULL  | NULL  |
| ...  | ...                                   | ...   | ...      | ...        | ...   | ...   |
| 1510 | P.1 Spike                             | S     | 18       | F          | NULL  | NULL  |
| 1511 | P.1 Spike                             | S     | 20       | N          | NULL  | NULL  |
| ...  | ...                                   | ...   | ...      | ...        | ...   | ...   |
| 1521 | P.1 Spike                             | S     | 1176     | F          | NULL  | NULL  |
| ...  | ...                                   | ...   | ...      | ...        | ...   | ...   |
| 2096 | S:417N+484K+501Y+614G                 | S     | 417      | N          | NULL  | NULL  |
| 2097 | S:417N+484K+501Y+614G                 | S     | 484      | K          | NULL  | NULL  |
| 2098 | S:417N+484K+501Y+614G                 | S     | 501      | Y          | NULL  | NULL  |
| 2099 | S:417N+484K+501Y+614G                 | S     | 614      | G          | NULL  | NULL  |
| 2101 | S:417N+484K+501Y+683G                 | S     | 417      | N          | NULL  | NULL  |
| 2102 | S:417N+484K+501Y+683G                 | S     | 484      | K          | NULL  | NULL  |
| 2103 | S:417N+484K+501Y+683G                 | S     | 501      | Y          | NULL  | NULL  |
| 2104 | S:417N+484K+501Y+683G                 | S     | 683      | G          | NULL  | NULL  |
| 2105 | S:417N+484K+614G                      | S     | 484      | K          | NULL  | NULL  |
| 2106 | S:417N+484K+614G                      | S     | 614      | G          | NULL  | NULL  |
| 2107 | S:417N+501Y                           | S     | 417      | N          | NULL  | NULL  |
| 2108 | S:417N+501Y                           | S     | 501      | Y          | NULL  | NULL  |
| 2109 | S:417N+501Y+614G                      | S     | 417      | N          | NULL  | NULL  |
| 2110 | S:417N+501Y+614G                      | S     | 501      | Y          | NULL  | NULL  |
| 2111 | S:417N+501Y+614G                      | S     | 614      | G          | NULL  | NULL  |
| 2112 | S:417N+614G                           | S     | 417      | N          | NULL  | NULL  |
| 2113 | S:417N+614G                           | S     | 614      | G          | NULL  | NULL  |
| ...  | ...                                   | ...   | ...      | ...        | ...   | ...   |                          
| 2324 | S:484K+614G                           | S     | 484      | K          | NULL  | NULL  |
| 2325 | S:484K+614G                           | S     | 614      | G          | NULL  | NULL  |
| 2326 | S:484K+614G+1176F                     | S     | 484      | K          | NULL  | NULL  |
| 2327 | S:484K+614G+1176F                     | S     | 614      | G          | NULL  | NULL  |
| 2328 | S:484K+614G+1176F                     | S     | 1176     | F          | NULL  | NULL  |
| 2329 | WA1+S:484K+614G                       | S     | 484      | K          | NULL  | NULL  |
| 2330 | WA1+S:484K+614G                       | S     | 614      | G          | NULL  | NULL  |
| 2331 | WA1+S:484K+614G                       | ORF8  | 84       | S          | NULL  | NULL  |
| 2332 | S:484K+683G                           | S     | 484      | K          | NULL  | NULL  |
| 2333 | S:484K+683G                           | S     | 683      | G          | NULL  | NULL  |
| 2334 | S:484K+501Y+614G                      | S     | 484      | K          | NULL  | NULL  |
| 2335 | S:484K+501Y+614G                      | S     | 501      | Y          | NULL  | NULL  |
| 2336 | S:484K+501Y+614G                      | S     | 614      | G          | NULL  | NULL  |
| ...  | ...                                   | ...   | ...      | ...        | ...   | ...   |
| 2417 | S:501Y+614G                           | S     | 501      | Y          | NULL  | NULL  |
| 2418 | S:501Y+614G                           | S     | 614      | G          | NULL  | NULL  |
| ...  | ...                                   | ...   | ...      | ...        | ...   | ...   |
| 2446 | S:614G                                | S     | 614      | G          | NULL  | NULL  |
| 2447 | WA1+S:614G                            | S     | 614      | G          | NULL  | NULL  |
| 2448 | WA1+S:614G                            | ORF8  | 84       | S          | NULL  | NULL  |
| 2449 | S:614G+681R                           | S     | 614      | G          | NULL  | NULL  |
| 2450 | S:614G+681R                           | S     | 681      | R          | NULL  | NULL  |
| 2451 | S:614G+681H                           | S     | 614      | G          | NULL  | NULL  |
| 2452 | S:614G+681H                           | S     | 681      | H          | NULL  | NULL  |
| ...  | ...                                   | ...   | ...      | ...        | ...   | ...   |
| 2542 | S:69del+70del+501Y+614G               | S     | 69       | del        | NULL  | NULL  |
| 2543 | S:69del+70del+501Y+614G               | S     | 70       | del        | NULL  | NULL  |
| 2544 | S:69del+70del+501Y+614G               | S     | 501      | Y          | NULL  | NULL  |
| 2545 | S:69del+70del+501Y+614G               | S     | 614      | G          | NULL  | NULL  |
| ...  | ...                                   | ...   | ...      | ...        | ...   | ...   |
| 4410 | B.1.351 Spike:-18F+241del-244del-246I | S     | 80       | A          | NULL  | NULL  |
| 4411 | B.1.351 Spike:-18F+241del-244del-246I | S     | 241      | del        | NULL  | NULL  |
| 4412 | B.1.351 Spike:-18F+241del-244del-246I | S     | 242      | del        | NULL  | NULL  |
| 4413 | B.1.351 Spike:-18F+241del-244del-246I | S     | 243      | del        | NULL  | NULL  |
| 4414 | B.1.351 Spike:-18F+241del-244del-246I | S     | 417      | N          | NULL  | NULL  |
| 4415 | B.1.351 Spike:-18F+241del-244del-246I | S     | 484      | K          | NULL  | NULL  |
| 4416 | B.1.351 Spike:-18F+241del-244del-246I | S     | 501      | Y          | NULL  | NULL  |
| 4417 | B.1.351 Spike:-18F+241del-244del-246I | S     | 614      | G          | NULL  | NULL  |
| 4418 | B.1.351 Spike:-18F+241del-244del-246I | S     | 701      | V          | NULL  | NULL  |
| 37 | B.1.1.7 full genome                     | N     | 3        | L          | NULL  | NULL  |
| 38 | B.1.1.7 full genome                     | N     | 235      | F          | NULL  | NULL  |
| ...  | ...                                   | ...   | ...      | ...        | ...   | ...   |                    
| 61 | B.1.1.7 full genome                     | N     | 204      | R          | NULL  | NULL  |



(Number column added to aid in counting mutations, see below)
```


Mutation lists for `iso_name`s:
- `S:69del+70del+453F+614G+692V+1229I` (_B.1.1.298_ variant, complete list of 7 mutations, note that the mutations listed reflect the `iso_name`)

For the `Chen21` examples recorded below:
- `B.1.1.7 full genome` (_Alpha_ variant, 25 mutations)
- `P.1 Spike` (_Gamma_ variant, 12 mutations)
- `S:417N+484K+501Y+614G` (_Unspecified_ variant, complete list of 4 mutations)
- `S:417N+484K+501Y+683G` (_Unspecified_ variant, complete list of 4 mutations)
- `S:417N+501Y` (_Unspecified_ variant, complete list of 2 mutations)
- `S:417N+614G` (_Unspecified_ variant, complete list of 2 mutations)
- `S:484K+614G` (_Unspecified_ variant, complete list of 2 mutations)
- `S:484K+614G+1176F` (_Zeta_ variant, complete list of 3 mutations)
- `WA1+S:484K+614G` (_Unspecified_ variant, complete list of  mutations)
- `S:484K+683G` (_Unspecified_ variant, complete list of 2 mutations)
- `S:484K+501Y+614G` (_Unspecified_ variant, complete list of 3 mutations)
- `S:501Y+614G` (_Unspecified_ variant, complete list of 2 mutations)
- `S:614G` (_B.1_ variant, complete list of 1 mutations)
- `WA1+S:614G` (_B.1_ variant, complete list of 2 mutations)
- `S:614G+681R` (_Unspecified_ variant, complete list of 2 mutations)
- `S:614G+681H` (_Unspecified_ variant, complete list of 2 mutations)
- `S:69del+70del+501Y+614G` (_Unspecified_ variant, complete list of 4 mutations)
- `B.1.351 Spike:-18F+241del-244del-246I` (_Beta_ variant 9 mutations)

### 3.1.4 [`tables/antibodies.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/antibodies.csv) ###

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

Sample: [`tables/antibodies.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/antibodies.csv)

```
|     | ab_name           | abbreviation_name | availability | mature_month | institute                                | origin         | priority | visibility | date_added |
| --- | ----------------- | ----------------- | -----------  | ------------ | ---------------------------------------- | -------------- | -------- | ---------- | ---------- |
| 2   | 0304-3H3          | NULL              | NULL         | NULL         | Beijing Institute of Biotechnology       | CP             | 5000     | FALSE      | 2021-04-27 |
| 3   | 1-20              | NULL              | NULL         | NULL         | Columbia University                      | CP             | 1000     | FALSE      | 2021-01-27 |
| 4   | 1-57              | NULL              | NULL         | NULL         | Columbia University                      | CP             | 1000     | FALSE      | 2021-01-27 |
| ... | ...               | ...               | ...          | ...          | ...                                      | ...            | ...      | ...        | ...        |
| 22  | 1B07              | NULL              | NULL         | NULL         | Washington University School of Medicine | Immunized mice | 5000     | FALSE      | 2021-01-27 |
| ... | ...               | ...               | ...          | ...          | ...                                      | ...            | ...      | ...        | ...        |
| 321 | COV2-2050         | NULL              | NULL         | NULL         | Vanderbilt University Medical Center     | CP             | 5000     | FALSE      | 2021-01-27 |
| 322 | COV2-2050-LALA-PG | NULL              | NULL         | NULL         | Vanderbilt University Medical Center     | CP             | 5000     | FALSE      | 2021-04-27 |
| 323 | COV2-2064         | NULL              | NULL         | NULL         | NULL                                     | CP             | 1000     | FALSE      | 2022-02-24 |
| 324 | COV2-2072         | NULL              | NULL         | NULL         | Vanderbilt University Medical Center     | CP             | 5000     | FALSE      | 2021-02-19 |
| 325 | COV2-2082         | NULL              | NULL         | NULL         | Vanderbilt University Medical Center     | CP             | 5000     | FALSE      | 2021-01-27 |
| 326 | COV2-2094         | NULL              | NULL         | NULL         | Vanderbilt University Medical Center     | CP             | 5000     | FALSE      | 2021-01-27 |
| 327 | COV2-2096         | NULL              | NULL         | NULL         | Vanderbilt University Medical Center     | CP             | 5000     | FALSE      | 2021-03-25 |
| 328 | COV2-2098         | NULL              | NULL         | NULL         | NULL                                     | CP             | 1000     | FALSE      | 2022-02-24 |
| 329 | COV2-2103         | NULL              | NULL         | NULL         | NULL                                     | CP             | 1000     | FALSE      | 2022-02-24 |
| 330 | COV2-2113         | NULL              | NULL         | NULL         | NULL                                     | CP             | 1000     | FALSE      | 2022-02-24 |
| 331 | COV2-2165         | NULL              | NULL         | NULL         | Vanderbilt University Medical Center     | CP             | 5000     | FALSE      | 2021-01-27 |
| 332 | COV2-2268         | NULL              | NULL         | NULL         | NULL                                     | CP             | 1000     | FALSE      | 2022-02-24 |
| 333 | COV2-2308         | NULL              | NULL         | NULL         | NULL                                     | CP             | 1000     | FALSE      | 2022-02-24 |
| 334 | COV2-2381         | NULL              | NULL         | NULL         | Vanderbilt University Medical Center     | CP             | 5000     | FALSE      | 2021-02-19 |
| 335 | COV2-2389         | NULL              | NULL         | NULL         | NULL                                     | CP             | 1000     | FALSE      | 2022-02-24 |
| 336 | COV2-2391         | NULL              | NULL         | NULL         | NULL                                     | CP             | 1000     | FALSE      | 2022-02-24 |
| 337 | COV2-2479         | NULL              | NULL         | NULL         | Vanderbilt University Medical Center     | CP             | 5000     | FALSE      | 2021-01-27 |
| 338 | COV2-2489         | NULL              | NULL         | NULL         | Vanderbilt University Medical Center     | CP             | 5000     | FALSE      | 2021-02-19 |
| 339 | COV2-2490         | NULL              | NULL         | NULL         | Vanderbilt University Medical Center     | CP             | 5000     | FALSE      | 2021-08-19 |
| 340 | COV2-2499         | NULL              | NULL         | NULL         | Vanderbilt University Medical Center     | CP             | 5000     | FALSE      | 2021-01-27 |
| 341 | COV2-2504         | NULL              | NULL         | NULL         | NULL                                     | CP             | 1000     | FALSE      | 2022-02-24 |
| 342 | COV2-2514         | NULL              | NULL         | NULL         | NULL                                     | CP             | 1000     | FALSE      | 2022-02-24 |
| 343 | COV2-2531         | NULL              | NULL         | NULL         | Vanderbilt University Medical Center     | CP             | 5000     | FALSE      | 2021-10-20 |
| 344 | COV2-2539         | NULL              | NULL         | NULL         | NULL                                     | CP             | 1000     | FALSE      | 2022-02-24 |
| 345 | COV2-2589         | NULL              | NULL         | NULL         | NULL                                     | CP             | 1000     | FALSE      | 2022-02-24 |
| 346 | COV2-2676         | NULL              | NULL         | NULL         | Vanderbilt University Medical Center     | CP             | 5000     | FALSE      | 2021-02-19 |
| ... | ...               | ...               | ...          | ...          | ...                                      | ...            | ...      | ...        | ...        |
| 358 | COV2-3025         | NULL              | NULL         | NULL         | Vanderbilt University Medical Center     | CP             | 5000     | FALSE      | 2021-02-19 |
| ... | ...               | ...               | ...          | ...          | ...                                      | ...            | ...      | ...        | ...        |
| 382 | COVOX-384         | NULL              | NULL         | NULL         | University of Oxford                     | CP             | 1000     | FALSE      | 2021-02-19 |
| 383 | COVOX-40          | NULL              | NULL         | NULL         | University of Oxford                     | CP             | 1000     | FALSE      | 2021-02-19 |
| ... | ...               | ...               | ...          | ...          | ...                                      | ...            | ...      | ...        | ...        |
| 423 | Cilgavimab        | CIL               | EUA          | NULL         | AstraZeneca                              | CP             | 5        | TRUE       | 2021-02-02 |
| ... | ...               | ...               | ...          | ...          | ...                                      | ...            | ...      | ...        | ...        |
| 749 | S2E12             | NULL              | NULL         | NULL         | University of Washington                 | CP             | 1000     | FALSE      | 2021-01-27 |
| 750 | S2E13             | NULL              | NULL         | NULL         | University of Washington                 | CP             | 5000     | FALSE      | 2021-02-08 |
| 751 | S2E16             | NULL              | NULL         | NULL         | University of Washington                 | CP             | 5000     | FALSE      | 2021-02-08 |
| 752 | S2E23             | NULL              | NULL         | NULL         | University of Washington                 | CP             | 5000     | FALSE      | 2021-02-08 |
| 753 | S2H13             | NULL              | NULL         | NULL         | University of Washington                 | CP             | 1000     | FALSE      | 2021-04-15 |
| 754 | S2H14             | NULL              | NULL         | NULL         | University of Washington                 | CP             | 1000     | FALSE      | 2021-02-08 |
| 755 | S2H19             | NULL              | NULL         | NULL         | University of Washington                 | CP             | 1000     | FALSE      | 2021-02-08 |
| 756 | S2H58             | NULL              | NULL         | NULL         | University of Washington                 | CP             | 1000     | FALSE      | 2021-02-08 |
| ... | ...               | ...               | ...          | ...          | ...                                      | ...            | ...      | ...        | ...        |
| 789 | S2X259            | NULL              | NULL         | NULL         | University of Washington                 | CP             | 1000     | FALSE      | 2021-02-08 |
| ... | ...               | ...               | ...          | ...          | ...                                      | ...            | ...      | ...        | ...        |
| 821 | SARS2-10          | NULL              | NULL         | NULL         | Washington University                    | Immunized mice | 5000     | FALSE      | 2021-02-19 |
| 822 | SARS2-16          | NULL              | NULL         | NULL         | Washington University                    | Immunized mice | 5000     | FALSE      | 2021-01-27 |
| 823 | SARS2-19          | NULL              | NULL         | NULL         | Washington University                    | Immunized mice | 5000     | FALSE      | 2021-01-27 |
| 824 | SARS2-21          | NULL              | NULL         | NULL         | Washington University                    | Immunized mice | 5000     | FALSE      | 2021-01-27 |
| 825 | SARS2-22          | NULL              | NULL         | NULL         | Washington University                    | Immunized mice | 5000     | FALSE      | 2021-01-27 |
| 826 | SARS2-23          | NULL              | NULL         | NULL         | Washington University                    | Immunized mice | 5000     | FALSE      | 2021-01-27 |
| 827 | SARS2-3           | NULL              | NULL         | NULL         | Washington University                    | Immunized mice | 5000     | FALSE      | 2021-02-19 |
| 828 | SARS2-31          | NULL              | NULL         | NULL         | Washington University                    | Immunized mice | 5000     | FALSE      | 2021-01-27 |
| 829 | SARS2-32          | NULL              | NULL         | NULL         | Washington University                    | Immunized mice | 5000     | FALSE      | 2021-01-27 |
| 830 | SARS2-34          | NULL              | NULL         | NULL         | Washington University                    | Immunized mice | 5000     | FALSE      | 2021-01-27 |
| 831 | SARS2-38          | NULL              | NULL         | NULL         | Washington University                    | Immunized mice | 1000     | FALSE      | 2021-01-27 |
| 832 | SARS2-44          | NULL              | NULL         | NULL         | Washington University                    | Immunized mice | 5000     | FALSE      | 2021-02-19 |
| ... | ...               | ...               | ...          | ...          | ...                                      | ...            | ...      | ...        | ...        |
| 851 | Sotrovimab        | SOT               | EUA          | NULL         | Vir Biotechnol                           | SARS-CoV CP    | 7        | TRUE       | 2021-01-27 |
| 852 | TAU-2230          | NULL              | NULL         | NULL         | NULL                                     | CP             | 1000     | FALSE      | 2022-02-24 |
| 853 | TY027             | NULL              | Phase 3      | NULL         | Tychan Pte. Ltd                          | NULL           | 73       | FALSE      | 2022-02-16 |
| 854 | Tixagevimab       | TIX               | EUA          | NULL         | AstraZeneca                              | CP             | 6        | TRUE       | 2021-02-02 |
| ... | ...               | ...               | ...          | ...          | ...                                      | ...            | ...      | ...        | ...        |
                 
(Number column added to emphasize relative locations of each table entry)                 

```

## 3.2 Create new tables ##

### 3.2.1 [`tables/rx_antibodies/`](https://github.com/hivdb/covid-drdb-payload/tree/master/tables/rx_antibodies){ref_name}-mab.csv ###

For mAbs, a CSV file should be created under folder [`tables/rx_antibodies`](https://github.com/hivdb/covid-drdb-payload/tree/master/tables/rx_antibodies). The naming convention is `<refid>-mab.csv` (e.g. `bloom21-mab.csv`), all lowercase. Template CSV [`templates/rx_antibodies.csv`](https://github.com/hivdb/covid-drdb-payload/tree/master/templates/rx_antibodies.csv) can be copy & paste to the destination and further edited:

| Column               | Description                      | Required      |
|----------------------|----------------------------------|---------------|
| `ref_name`           | The RefID of the study           | Yes           |
| `rx_name`            | A unique name within the study scope. Should be the mAb name used by the author (synonyms is encouraged to be left as is in `rx_name`). A combination of mAbs should be concatenated using the symbol "+".                        | Yes           |
| `ab_name`            | Name of the mAb. All valid mAbs can be found out from [`tables/antibodies.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/antibodies.csv). **Synonyms should be convert to prime name** following the [`tables/antibody_synonyms.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/antibody_synonyms.csv) table. Can be multiple rows for a combination of mAbs. | Yes |

If the antibody doesn't exist in [`tables/antibodies.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/antibodies.csv), you can add it. Avoid using Excel to open the `antibodies.csv` file, it may distort some antibody names such as `2-17`.

Example: [`tables/rx_antibodies/chen21-mab.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/rx_antibodies/chen21-mab.csv)

```
| ref_name | rx_name             | ab_name     |
| -------- | ------------------- | ----------- |
| Chen21   | COV2-2196           | Tixagevimab |
| Chen21   | COV2-2130           | Cilgavimab  |
| Chen21   | COV2-2196+COV2-2130 | Tixagevimab |
| Chen21   | COV2-2196+COV2-2130 | Cilgavimab  |
| Chen21   | COV2-2072           | COV2-2072   |
| Chen21   | COV2-2050           | COV2-2050   |
| Chen21   | COV2-3025           | COV2-3025   |
| Chen21   | COV2-2381           | COV2-2381   |
| Chen21   | 1B07                | 1B07        |
| Chen21   | COVOX-384           | COVOX-384   |
| Chen21   | COVOX-40            | COVOX-40    |
| Chen21   | S2E12               | S2E12       |
| Chen21   | S2H58               | S2H58       |
| Chen21   | S2X259              | S2X259      |
| Chen21   | S309 + S2E12        | Sotrovimab  |
| Chen21   | S309 + S2E12        | S2E12       |
| Chen21   | S309                | Sotrovimab  |
| Chen21   | Vir-7831            | Sotrovimab  |
| Chen21   | SARS2-3             | SARS2-3     |
| Chen21   | SARS2-10            | SARS2-10    |
| Chen21   | SARS2-31            | SARS2-31    |
| Chen21   | SARS2-44            | SARS2-44    |
| Chen21   | COV2-2676           | COV2-2676   |
| Chen21   | COV2-2489           | COV2-2489   |
```

### 3.2.2 [`tables/rx_potency/`](/hivdb/covid-drdb-payload/blob/master/tables/rx_potency){ref_name}-pot.csv ###

| Column name           | Description | Format | Default Value |
| --------------------  | ----------- | ------ | ------------- |
| **`ref_name`**            | unique identifier for this paper in the database | `<surname><2-digit year of publication><alphabetical letter if surname is the same>` | |
| **`rx_name`**             | point-level identifier (for paired point data) or group-level identifier (aggregate data) | Please use underscore to seperate words |               |
| **`iso_name`**            | the isolate that is tested against the plasma of this `rx_name`  | **Must be a value from the `iso_name` column in the [`isolates.csv`](/hivdb/covid-drdb-payload/blob/master/tables/isolates.csv) table** |               |
| `section`             | Figure, table, supplementary content or paragraph number from which this data is extracted | `Figure {figure number, including 'S' for supplemental data}` or `Table {table number}` |               |
| **`assay_name`**          |  | **Must be a value from the `assay_name` column in the [`assays.csv`](/hivdb/covid-drdb-payload/blob/master/tables/assays.csv) data table** |               |
| **`potency_type`**        | NT50, NT80, NT90, etc   |        |               |
| `potency`             | neutralization titer            |        |               |
| `cumulative_count`    | Number of data points share the same potency result. If this is an individual point, then `1`, otherwise it's the group size |        |               |
| `potency_upper_limit` | Upper limit of neutralization assay test | `integer` |               |
| `potency_lower_limit` | Lower limit of neutralization test threshold            | `integer greater than or equal to 1`; any value lower than this are brought to `1` |               |
| `potency_unit`        |  |               | `NULL`
| `date_added`          | the date when this paper has been submitted to the database | `YYYY-MM-DD` |       

The following tables are created for each paper. 

### 3.2.3 [`tables/ref_isolate_pairs/`](/hivdb/covid-drdb-payload/blob/master/tables/ref_isolate_pairs){ref_name}-pair.csv ###

This table records which variants/mutations is the _control_, and which variants/mutations is the _test_. Most of the time the _control_ is wildtype SARS-CoV-2 or with the `B.1` `D614G` mutation.


| Column name        | Description | Format | Default Value |
| ------------------ | ----------- | ------ | ------------- |
| **`ref_name`**         | unique identifier for this paper in the database | `<surname><2-digit year of publication><alphabetical letter if surname is the same>` | |
| **`control_iso_name`** | control isolate name | **Must be a value from the `iso_name` column in the [`isolates.csv`](/hivdb/covid-drdb-payload/blob/master/tables/isolates.csv) table** |               |
| **`iso_name`**         | test isolate name   | **Must be a value from the `iso_name` column in the [`isolates.csv`](/hivdb/covid-drdb-payload/blob/master/tables/isolates.csv) table** |               |

Example: [`tables/ref_isolate_pairs/chen21-pair.csv`](/hivdb/covid-drdb-payload/blob/master/tables/ref_isolate_pairs/chen21-pair.csv)

```

| ref_name | control_iso_name | iso_name                |
| -------- | ---------------- | ----------------------- |
| Chen21   | S:614G           | S:417N+614G             |
| Chen21   | S:614G           | S:484K+614G             |
| Chen21   | S:614G           | S:501Y+614G             |
| Chen21   | S:614G           | S:614G+681H             |
| Chen21   | S:614G           | S:69del+70del+501Y+614G |
| Chen21   | S:614G           | S:484K+501Y+614G        |
| Chen21   | S:614G           | B.1.1.7 full genome     |
| Chen21   | S:614G           | S:417N+484K+501Y+614G   |
| Chen21   | S:614G           | B.1.351 Spike           |
| Chen21   | S:614G           | P.1 Spike               |

```

In this example, the control isolate is `S:614G` (_B.1_ variant), and is the comparison against:
- `B.1.1.7 full genome` (_Alpha_ variant),
- `P.1 Spike` (_Gamma_ variant),
- `S:417N+484K+501Y+614G` (_Unspecified_ variant),
- `S:417N+484K+501Y+683G` (_Unspecified_ variant),
- `S:417N+501Y` (_Unspecified_ variant),
- `S:417N+614G` (_Unspecified_ variant),
- `S:484K+614G` (_Unspecified_ variant),
- `S:484K+614G+1176F` (_Zeta_ variant),
- `WA1+S:484K+614G` (_Unspecified_ variant),
- `S:484K+683G` (_Unspecified_ variant),
- `S:484K+501Y+614G` (_Unspecified_ variant),
- `S:501Y+614G` (_Unspecified_ variant),
- `WA1+S:614G` (_B.1_ variant),
- `S:614G+681R` (_Unspecified_ variant),
- `S:614G+681H` (_Unspecified_ variant),
- `S:69del+70del+501Y+614G` (_Unspecified_ variant),
- `B.1.351 Spike:-18F+241del-244del-246I` (_Beta_ variant),
# Step 4: Submitting data #
