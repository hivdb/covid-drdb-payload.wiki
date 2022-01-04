This instruction describes the steps and methods to entering neutralization data into the COVID-DRDB database. A [pull request](https://github.com/hivdb/covid-drdb-payload/pulls) will be reviewed and accepted if it is created following this instruction.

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

> For examples, Diamond21 stands for a study published in 2021 and they last name of its first author is "Diamond". Li21c stands for a study published in 2021, the last name of the first author is "Li", and it is the third paper of the year 2021 we added has "Li" as its first author's last name. However, we don't append "a" to a RefID, means we don't use "Li21a" - the name should be "Li21".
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
| `year`         | Year of publication. Foramt: `YYYY` | Yes                                                  |
| `date_added`   | Date when this study is added. Should be today's date. Format: `YYYY-MM-DD`  | Yes         |
| `date_updated` | Date when this study is updated. Should be `NULL`.  | No                                   |

## Step 3: Identify variants, isolates and mutations

Each neutralization result should be linked to an **isolate**. Each **isolate** should include one or more **mutations**. Each **isolate** can be assigned to a **variant**. Another Wiki page has described the naming convention: [Variants, isolates and mutations](https://github.com/hivdb/covid-drdb-payload/wiki/Variants,-isolates-and-mutations). To add the isolates and mutations to our database, you should first find out what the mutations are:

- Case 1: **GISAID/GenBank**. Many neutralization papers provide GISAID/GenBank accession/name for the viruses used in their studies. You can find out the full length sequences and use our program to extract mutation lists: https://covdb.stanford.edu/sierra/sars2/by-sequences/.
- Case 2: **Author**. Some papers provide the full list of mutations for the viruses. This is our alternative source of the mutation lists if the GISAID/GenBank accessions are not available from the paper. [You may need to convert the gene and position to the DRDB acceptable gene and position](https://github.com/hivdb/covid-drdb-payload/wiki/Variants,-isolates-and-mutations#sars-cov-2-genome--gene-position-conversion-table).
- Case 3: **Consensus**. Some reports only mention the name of the variants or PANGO lineages. We had to use the consensus mutations from Outbreak.info. You may reuse the isolates named "XXX full genome" or "XXX Spike" if they have been created.

If mutations can be found from multiple sources of the above, the smaller case number is preferred (GISAID/GenBank > Author > Consensus).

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