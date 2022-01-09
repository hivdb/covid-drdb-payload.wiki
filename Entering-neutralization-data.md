This instruction describes the steps and methods for entering neutralization data into the COVID-DRDB database. A [pull request](https://github.com/hivdb/covid-drdb-payload/pulls) will be reviewed and accepted if it is created following this instruction.

A paper with neutralization tests against SARS-CoV-2 variants of following three types of "treatments" can be added to DRDB:

- monoclonal antibodies (mAbs)
- convalescent plasma / sera (CP)
- vaccinee plasma / sera (VP)


## Step 0: get familiar with GitHub flow

We use GitHub flow to collaborate with inside and outside contributors. If you have not heard about the GitHub flow or unfamiliar with it, we strongly recommended you to read this article first: https://docs.github.com/en/get-started/quickstart/github-flow.

## Step 1: create repository fork

To be able to edit our repository directly, you need to create a fork from it. By clicking the "Fork" button on the top right of this page, you can create a "forked" repository under your username space. Once a fork is created, you can [clone the repository to your local directory](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository).

```bash
git clone git@github.com:[your_username]/covid-drdb-payload.git
```

If this is not your first time of submitting pull requests, don't forget to [merge the upstream to your local repository](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/merging-an-upstream-repository-into-your-fork):

```bash
cd covid-drdb-payload
git pull https://github.com/hivdb/covid-drdb-payload.git master
```

## Step 2: create article/reference item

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

| Column         | Description                       | Required?                                              |
|----------------|-----------------------------------|--------------------------------------------------------|
| `ref_name`     | RefID                             | Yes                                                    |
| `doi`          | DOI identifier, start with "10."  | Yes for most peer-reviewed and MedRxiv/BioRxiv studies |
| `url`          | URL/Link                          | Yes if DOI is not available                            |
| `first_author` | First author's name. Format: `Last, Initials (no dots)` | Yes                              |
| `year`         | Year of publication. Format: `YYYY` | Yes                                                  |
| `date_added`   | Date when this study is added. Should be today's date. Format: `YYYY-MM-DD`  | Yes         |
| `date_updated` | Date when this study is updated. Should be `NULL`.  | No                                   |

> If you are using Microsoft Excel, noted to covert all date columns to format "YYYY-MM-DD" and save the CSV files in "CSV UTF-8 (Comma Delimited)" format.

## Step 3: Identify variants, isolates and mutations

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

If you added a new variant that doesn't exist in [`tables/variants.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/variants.csv), editing `tables/variants.csv` and appending a new row with following columns:

| Column               | Description                                                           | Required |
|----------------------|-----------------------------------------------------------------------|----------|
| `var_name`           | Variant name ([naming rule](https://github.com/hivdb/covid-drdb-payload/wiki/Variants,-isolates-and-mutations#naming-rules))                                                                       | Yes      |
| `as_wildtype`        | `TRUE` if this variant should be treated as a wild type; else `FALSE` | Yes      |
| `consensus_availability` | Auto-generated column, always put `FALSE` when adding new items   | Yes      |

To add the mutation list of an isolate, editing [`tables/isolate_mutations.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/isolate_mutations.csv) and appending one row per each mutation with following columns:

| Column               | Description                                           | Required                           |
|----------------------|-------------------------------------------------------|------------------------------------|
| `iso_name`           | Isolate name                                          | Yes                                |
| `gene`               | Gene name (see [SARS-CoV-2 genome / gene position conversion table # column 4](https://github.com/hivdb/covid-drdb-payload/wiki/Variants,-isolates-and-mutations#sars-cov-2-genome--gene-position-conversion-table)) | Yes        |
| `position`           | Amino acid position within a gene                     | Yes                                |
| `amino_acid`         | One character amino acid. Mixtures with two AAs may be input as two rows. Mixtures with three or more should not be entered. `ins` for insertion, `del` for deletion, and `stop` for stop codon | Yes                                |
| `count`              | Number of AA reads (rarely used)                      | No (use `NULL` when not available) |
| `total`              | Number of position reads (rarely used)                | No (use `NULL` when not available) |

[References.docx]: https://office365stanford-my.sharepoint.com/:x:/g/personal/philiptz_stanford_edu/EWUA2O46j6dPqByWwTpfqIABcUMKVcqrkYNKwSiOPd6c_g?e=mW064T

## Step 4: Treatment information

### Monoclonal antibodies

For mAbs, a CSV file should be created under folder [`tables/rx_antibodies`](https://github.com/hivdb/covid-drdb-payload/tree/master/tables/rx_antibodies). The naming convention is `<refid>-mab.csv` (e.g. `bloom21-mab.csv`), all lowercase. Template CSV [`templates/rx_antibodies.csv`](https://github.com/hivdb/covid-drdb-payload/tree/master/templates/rx_antibodies.csv) can be copy & paste to the destination and further edited:

| Column               | Description                      | Required      |
|----------------------|----------------------------------|---------------|
| `ref_name`           | The RefID of the study           | Yes           |
| `rx_name`            | A unique name within the study scope. Should be the mAb name used by the author (synonyms is encouraged to be left as is in `rx_name`). A combination of mAbs should be concatenated using the symbol "+".                        | Yes           |
| `ab_name`            | Name of the mAb. All valid mAbs can be found out from [`tables/antibodies.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/antibodies.csv). **Synonyms should be convert to prime name** following the [`tables/antibody_synonyms.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/antibody_synonyms.csv) table. Can be multiple rows for a combination of mAbs. | Yes |

If the antibody doesn't exist in [`tables/antibodies.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/antibodies.csv), you can add it. Avoid using Excel to open the `antibodies.csv` file, it may distort some antibody names such as `2-17`.

### Convalescent plasma

_Pending..._

### Vaccinee plasma
_Pending..._

## Step 5: extract potency (IC50, titer, etc) data

### Granularity
In general, there are four levels of granularity for potency data. To summarize them:

| Aggregation  \  Pairing  | Yes | No |
|--------------------------|-----|----|
| No                       | I   | II |
| Yes                      | III | IV |

The "aggregation" means if the potency data (in this case, most likely to be titer of CP or VP) is aggregated from multiple tests. A common case of aggregated potency data, is the study only provides geometric mean of neutralization titers of plasmas from a group of vaccinated persons. In this case, we are not able to enter non-aggregated data.

The "pairing" means if there are "lines" connected the results of control virus (usually D614G, Wuhan or WA1) and experimental virus (e.g. Delta, Omicron, E484K, etc) when multiple tests against the same virus pairs are available. If the data is non-aggregated but unpaired, we can still have the distribution of the titer but not the fold.

The level I (no aggregation paired data) granularity provides the most detailed data and it is the most preferred data form. If level I is not achievable, level II (no aggregation unpaired data) or level III (aggregated data paired data) is acceptable although level II is still preferred than level III.

Level IV is designated for data set where only fold changes are available. Unlike level I, II, and III data, which can be deposited into the `rx_potency` table, the level IV data can be only deposited into the `rx_fold` table.

### Common data sources
#### Source files

Certain journal such as _Nature_ also publish the source data of each figure. Authors sometime also release their source data on GitHub and mentioned that in the paper. Always try to find the source data first. It has the best accuracy and the most detailed data. Even better, it will save you time.

#### Figures
Most paper provides figures plotted with titer/IC50 data points. Those individual data points can be extracted using image processing software and convert back to titer/IC50 data. Adobe Photoshop is recommended for extracting coordinates from bitmap figures. Adobe Illustrator is recommended for extracting coordinates from vectorized figures. Extracting from figures is difficult but usually inevitable. Before you dived into the figures, try to locate other form of data sources with the same amount of information, such as the source data files (usually in Excel file form) or tables from the same paper.

#### Summary tables
Summary tables intends to have less information (especially for CP and VP) but are the easiest form for extracting data.

### Create isolate pairing CSV file
The isolate pairing CSV file is required for level I to III data. It should be created under folder [`tables/ref_isolate_pairs`](https://github.com/hivdb/covid-drdb-payload/tree/master/tables/ref_isolate_pairs). The naming convention is `<refid>-pair.csv` (e.g. `bloom21-pair.csv`), all lowercase. Template CSV [`templates/ref_isolate_pairs.csv`](https://github.com/hivdb/covid-drdb-payload/tree/master/templates/ref_isolate_pairs.csv) can be copy & paste to the destination and further edited:

| Column                | Description                                   | Required      |
|-----------------------|-----------------------------------------------|---------------|
| `ref_name`            | The RefID of the study                        | Yes           |
| `iso_name`            | The experimental isolate name                 | Yes           |
| `control_iso_name`    | The control isolate name                      | Yes           |

In general, an `rx_potency` item should either refer to a control isolate or an experimental isolate listed in this table.


### Create potency CSV file

The potency CSV file is required for level I to III data. It should be created under folder [`tables/rx_potency`](https://github.com/hivdb/covid-drdb-payload/tree/master/tables/rx_potency). The naming convention is `<refid>-pot.csv` (e.g. `bloom21-pot.csv`), all lowercase. Template CSV [`templates/rx_potency.csv`](https://github.com/hivdb/covid-drdb-payload/tree/master/templates/rx_potency.csv) can be copy & paste to the destination and further edited:

| Column                | Description                                   | Required      |
|-----------------------|-----------------------------------------------|---------------|
| `ref_name`            | The RefID of the study                        | Yes           |
| `rx_name`             | `rx_name` from `rx_antibodies` or `rx_plasma` | Yes           |
| `iso_name`            | Isolate name (see [`isolates`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/isolates.csv) table)                                                                  | Yes           |
| `section`             | Free text documents the location of the data point in the paper. For examples, figure 1a, table S1, etc. | Yes  |
| `assay_name`          | The neutralization assay of this test, constrained by [`assays`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/assays.csv) lookup table                     | Yes           |
| `potency_type`        | If the potency data is `IC50` (for most mAb results using ng/ml or mol as the unit) or `NT50` (for most CP/VP titer reduction results). Full list of the enum can be found from the [schema](https://github.com/hivdb/covid-drdb/blob/master/schema.dbml).                                          | Yes           |
| `potency`             | Number of the potency data                    | Yes           |
| `cumulative_count`    | For level III data, put in number of how many test results are aggregated. Otherwise just use 1. | Yes |
| `potency_upper_limit` | The maximal dosage (detection threshold for IC50 or mAb, e.g. 5g/ml) or maximal dilution (for NT50 or CP/VP, usually not provided, e.g. 2^10)                                        | Yes for IC50/80/90 |
| `potency_lower_limit` | The minimal dilution (detection threshold for NT50 or CP/VP, e.g. 20) or minimal dosage (for IC50 or mAb, usually not provided, e.g. 1ng/ml)                                      | Yes for NT50/80/90 |
| `potency_unit`        | The unit of the potency number. Can be ng/ml or µM for IC50. Check [schema](https://github.com/hivdb/covid-drdb/blob/master/schema.dbml) for full list.                            | Yes for IC50/80/90, always NULL for NT50/80/90 |
| `date_added`          | Format YYYY-MM-DD                             | Yes           |

## Step 6: finalizing and create pull request

Once you finished entering the potency data, [you are good to commit your changes to your forked repository](https://github.com/git-guides/git-commit). You can do the following multiple times while you are still editing, this is like the "saving" button:

```bash
cd covid-drdb-payload
git add .
git commit -m "update file xxx21-pot.csv"  # don't forget to replace the message!
git push -u origin master
```

Once you have finished all editing, visit to the home page of your forked repository (github.com/your_username/covid-drdb-payload). You will be able to find the "contribute" dropdown and then click "open pull request". In the newly opened page, click the "create pull request" button.

In the "open a pull request" page, fill in the title and write some text to describe your changes. You can also attach the temporary files you created for entering the data for permanent record. Once you clicked "create pull request" button, we will start reviewing the changes you made and executing our data validation and auto-generation processes. If everything looks good to us, your changes will be merged.