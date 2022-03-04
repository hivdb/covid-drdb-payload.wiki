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