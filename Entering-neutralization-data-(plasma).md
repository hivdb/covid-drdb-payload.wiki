# Intro #

Some research studies contain neutralization titer data on **plasma or serum**. The plasma samples can be extracted after COVID-19 infection or after several doses of immunization. Key information and metadata related to plasma neutralization titer are required by the database, and would be used for future analysis. The subject history for example contains the infection variant, the vaccine being used, the dosage, disease severity, the date, etc. The test variant or site-directed mutation information contains the mutation list, the variant Pango name or WHO name, etc. The potency information contains virus assay type (pseudovirus or virus isolate), lower test threshold, etc.

The process for contributing to the project:
1. [Reading and annotating for specific information](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#step-1-reading-and-annotating-for-specific-information)
2. [Extracting neutralization data](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#step-2-extracting-neutralization-data)
  - [2.1 Point-wise (non-aggregated) data: Plots](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#21-point-wise-non-aggregated-data-plots)
     - [2.1.1 Categorical plots](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#211-categorical-plots)
     - [2.1.2 Sigmoid 'S-Curve' plots](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#212-sigmoid-s-curve-plots)
  - [2.2 Aggregate Data](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#212-sigmoid-s-curve-plots)
3. [Collecting information into data tables](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#step-3-collecting-information-into-data-tables) with formatting requirements
  - [3.1 `tables/articles.csv`](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#31-tablesarticlescsv)
  - [3.2 `tables/isolates.csv`](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#32-tablesisolatescsv)
  - [3.3 `tables/isolate_mutations.csv`](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#33-tablesisolate_mutationscsv)
  - [3.4 `tables/ref_isolate_pairs/`](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#34-tablesref_isolate_pairsref_name-paircsv)
  - [3.5 `tables/subject_history/`](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#35-tablessubject_historyref_name-pthcsv)
  - [3.6 `tables/rx_plasma/`](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#36-tablesrx_plasmaref_name-plasmacsv)
  - [3.7 `tables/rx_potency/`](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#37-tablesrx_potencyref_name-potcsv)
4. [Submitting data](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#step-4-submitting-data)


# Step 1: Reading and annotating for specific information #
The following section describes the information you should look for when reading a paper and specifies the column(s) they represent (`isolate`, `rx_name`, etc.) in the [linked data tables](https://github.com/hivdb/covid-drdb-payload/tree/master/tables) (`isolates.csv`, `rx_plasma`, etc.). If specific points of information are not provided, then placeholders will be used (further details covered later). 

Particular pieces of information worth noting:
- basic information of the paper
    - first author name
    - `doi`, the Digital Object Identifier, for publications without DOI, please provide URL 
    - `year` of publication
- `isolate`s of SARS-CoV-2 variants that are assessed for neutralization susceptibility. (See section on isolates and mutations for more information). 
- immunization or infection history of the subject, including:
    - Vaccination status, dates of vaccination, and `vaccine` type(s)
    - Infection status, dates of infection, and `isolate`(s) of infection (if available)
    - `location`, by country
- Neutralization assay information: this will specify if the assessment used a live-virus (`assay_name` = `Virus Isolate`) or a pseudovirus  specified in; the allowed `assay_name` values are specified in the [`tables/assays.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/assays.csv) table
- Measures of neutralizing `potency`, keywords: neutralization titer. (See section [Extracting Neutralizing Data](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#extracting-neutralization-data) for more information).

These information can be found in the abstract, method, or supplementary content.

# Step 2: Extracting neutralization data #
Given the variety of data-processing and data-visualization programs available to researchers, the plots in each paper will differ in their style to represent similar information, resulting in the need for data extraction techniques particular to each paper. 

For all papers that report plasma neutralization potency/titer, the data collected for this project will be submitted as a `rx_potency` data table entry. In the cases where papers provide only fold-change data (and not neutralization titer data), then the data collected will be submitted as a `rx_fold` data table entry. 

When collecting neutralization potency data, the relevant points are:
- `isolate`(s): the variant that is being assessed for susceptibility
- Plasma information 
- Assay type
- `date_collected`, if working with temporal studies

Neutralization potency data is represented in different ways between each paper, though there are typical formats that can be specified here, and will all have data represented by their `isolate`,  plasma, `assay_name`, and `date_collected` (if working with temporal data) _neutralization group combination_. As well, any paper may report the potency data in multiple ways and in multiple places, leading to the possibility of collecting redundant information. To avoid this, the sources to collect data from follow a prioritization specified and described below. As reflected in the prioritization below, choose potency values of finer granularity (e.g. point-wise data instead of the geometric mean and confidence interval of the point-wise data), if possible. If possible, collect the _pairing_ information that represents multiple tests for the same _neutralization group combination_. 

### A note on embedded figure images ###
The format that each figure is rendered on its page will vary (depending on the authors' preferred data visualization program), and will either be a flat image (png, jpeg, etc.) while the other will be a vectorized image. 

In the case of vectorized images, some contributors to the project may find it useful to extract the svg metadata using image manipulation applications (Adobe Illustrator, Adobe Photoshop, Inkscape, GIMP, etc.) or programming languages (JavaScript, Python, etc.) of their choice, from which they can calculate potency values based on the x-y coordinates of each data point. 

If svg metadata retrieval is not an option, then data from vectorized images may be extracted in the same fashion as data extraction from flat images. __It is recommended that an image manipulation program be used to accurately determine the relative positions of each data point as they are represented in each figure.__

## 2.1 Point-wise (non-aggregated) data: Plots ##
Unless the authors provide the point-wise data in a tabular format, the only way to get data at the point-wise granularity is by extracting them from plots. There are two main types of plots used to represent neutralization potency: ['categorical'](https://seaborn.pydata.org/tutorial/categorical.html) and [sigmoid ('S-curve')](https://en.wikipedia.org/wiki/Sigmoid_function) plots. 

### 2.1.1 Categorical plots ###
Some authors that assess neutralization potency over time choose to 'link' each point to their equivalent plasma at multiple time-steps; if possible, collect this information by representing it with a consistent numeric underscore+suffix for each link group  (`CP_1` for the points in the first link group, `CP_2` for the points in the second link group, etc.). 
Many authors overlay the point-wise data with a [box-plot](https://en.wikipedia.org/wiki/Box_plot), reporting the geometric mean and confidence interval (CI) for the neutralization group. If unable to collect the point-wise information and a box-plot is provided, the geometric mean value can be collected, and will represent an _aggregation_ of data, described in the next section. 

### 2.1.2 Sigmoid 'S-Curve' plots ###
In these plots, the values of interest are the concentration values at the 50% threshold. Note that there are some plots that do not cross the 50% threshold, and in this case no data is recorded for this _neutralization group combination_ value. If collecting from a sigmoid plot, take note of the concentration `potency_units`: to be included in the database, all values will need to be in terms of `ng/ml`. 

## 2.2 Aggregate Data ##
If point-wise data is inaccessible, then aggregated data (geometric mean of neutralization titers of plasmas from a group of vaccinated persons) is acceptable as well. 

# Step 3: Collecting information into data tables #
In order to contribute the collected information to the project database, the data must be organized in a set of tables, each with a set of formatting requirements. 

To contribute the information listed above in each study, the data must be represented in a set of tables with specific formatting requirements in order to be added to the project database.

Below lists the tables that you will either add to or create, as well as a description, formatting, and default value for all the columns in each table. As well, there is an example below each description table; all examples include the entry for the entry `Haveri21b`, so that you may see a complete example as they relate through all the tables. 

## Add to existing tables ##
### 3.1 [`tables/articles.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/articles.csv) ###

| Column name   | Description | Format | Default Value |
| ------------- | ----------- | ------ | ------------- |
| `ref_name`    | unique identifier for this paper in the larger project | `<surname><2-digit year of publication><letter enumeration, if needed>` |               |
| `doi`         | _Digital Object Identifier_: a unique string to identify each paper, typically found in the top of the page | `10.XXXX/<all text that follows>`       |               |
| `url`         |             |        | `NULL` |
| `first_author`|  first author's name | `"<author surname>, <first letter of author forename>"` |               |
| `year`        | year of publication | `YYYY` |               |
| `date_added`  | the date when this paper has been submitted to the project | `YYYY-MM-DD` |               |
| `date_updated`| the date when the entry of this paper had been modified after first submission            | `YYYY-MM-DD` | `NULL`              |


Sample: [`tables/articles.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/articles.csv)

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

Entry for `Haveri21b` added to end of `articles.csv` on 2022-01-28, and this article is the second  paper they had published in 2021 that we have collected.

### 3.2 [`tables/isolates.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/isolates.csv) ###

The method of entering `isolates` and `isolate_mutations` can be found in [Method: Variants, isolates and mutations](https://github.com/hivdb/covid-drdb-payload/wiki/Method:-Variants,-isolates-and-mutations)

Both the [`tables/rx_potency/`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/rx_potency) and the [`tables/ref_isolate_pairs/`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/ref_isolate_pairs) tables that you will create for your paper have the `iso_name` column, which is used to specify the isolate of SARS-Cov-2 involved in the paper. When referencing the isolates in these tables, they must reference an existing `iso_name` in the `isolates.csv` table. 

If the `iso_name` you wish to record is not available in the `isolates.csv` table, then you must add it to the table, along with its mutation list in the `isolate_mutations.csv` table (see below under `isolate_mutations`). 

**NOTE:** _the `iso_name`s used in the [`tables/subject_history/`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/subject_history) tables **do not necessarily** match the `iso_name`s used in the `rx_potency` and `ref_isolate_pairs` tables. (See below under `subject_history`)_

| Column name     | Description | Format | Default Value |
| --------------- | ----------- | ------ | ------------- |
| `iso_name`      | isolate name, as specific as possible (see isolates page for more info)  |        | `Unknown variant` |
| `var_name`      | variant name |        | `Unknown variant` |
| `site_directed` | _Placeholder, use default value_ |        | `FALSE` |
| `gisaid_id`     | GISAID ID | digits after `GIS_ISL_` | `NULL` |
| `genbank_accn`  | Genbank accession number |        | `NULL` |
| `expandable`    | _Placeholder, use default value_            |        | `TRUE` |


Sample: [`tables/isolates.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/isolates.csv)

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

The entry for when the `iso_name` is unknown is listed.

Some entries have an `iso_name` that is the mutation list itself as shown here with `S:69del+70del+453F+614G+692V+1229I`.

Other entries are a common reference as shown here with `B.1.1.7 full genome`.

[] All `iso_name`s listed in `isolates.csv` are unique. 

For the `Haveri21b` examples detailed below, this paper added the following  `iso_name`s: 
- `hCoV-19/Finland/1/2020` (_B_ variant),
- `hCoV-19/Finland/THL-202102301/2021` (_Alpha_ variant)
- `hCoV-19/Finland/THL-202117309/2021` (_Delta_ variant)
- `hCoV-19/Finland/THL-202101018/2021` (_Beta_ variant)
- `hCoV-19/Finland/THL-202126660/2021` (_Omicron/BA.1_ variant)

### 3.3 [`tables/isolate_mutations.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/isolate_mutations.csv) ###
Each isolate listed in the `isolates.csv` table has a list of mutations that are recorded in the `isolate_mutations.csv` table. 
If you are adding a new isolate(s) to the `isolates.csv` table, then you will also add the new isolates' mutation list to the `isolate_mutations.csv` table. 

| Column name     | Description | Format | Default Value |
| --------------- | ----------- | ------ | ------------- |
| `iso_name`      | isolate name, as specific as possible (see isolates page for more info) |        |               |
| `gene`          | gene name can be found [here](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/genes.csv)            |        |               |
| `position`      | relative position within the gene            |        |               |
| `amino_acid`    | amino acid mutation, one letter format            |        |               |
| `count`         |             |        | `NULL` |
| `total`         |             |        | `NULL` |


Sample: [`tables/isolate_mutations.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/isolate_mutations.csv)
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
- `B.1.1.7 full genome` (_Alpha_ variant, partial list of 25 mutations)

and for the `Haveri21b` examples recorded below:
- `hCoV-19/Finland/1/2020` (_B_ variant, complete list of 1 mutation)
- `hCoV-19/Finland/THL-202102301/2021` (_Alpha_ variant, partial list of 26 mutations)
- `hCoV-19/Finland/THL-202117309/2021` (_Delta_ variant, partial list of 32 mutations)
- `hCoV-19/Finland/THL-202101018/2021` (_Beta_ variant, partial list of 18 mutations)
- `hCoV-19/Finland/THL-202126660/2021` (_Omicron/BA.1_ variant, partial list of _**59**_ mutations)

## Create new tables ##
The following tables are created for each paper. 

**Note:** the `cumulative_group` distinguishes groups of _plasma sera_. Within this, the `subject_name` distinguishes _the conditions_ or _groups of patients with similar history_ (e.g `CP_WT`, `CP_alpha`, etc.). Within each `subject_name`, individual data points are distinguished by the `rx_name`, which is usually the `subject_name` with a number suffix added to enumerate each point (e.g `CP_WT_1`, `CP_WT_2`, ..., `CP_alpha_1`, `CP_alpha_2`, ..., etc.). These values are distributed between the `subject_history`, `rx_plasma`, and `rx_potency` tables. 

### 3.4 [`tables/ref_isolate_pairs/`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/ref_isolate_pairs){ref_name}-pair.csv ###
Neutralization efficacy of various plasma against a control isolate acts as the reference by which the neutralization efficacies against the other isolates are measured.

| Column name        | Description | Format | Default Value |
| ------------------ | ----------- | ------ | ------------- |
| `ref_name`         | unique identifier for this paper in the larger project | `<surname><2-digit year of publication><letter enumeration, if needed>` | |
| `control_iso_name` | control isolate(s) used to compare against the other isolates | **Must be a value from the `iso_name` column in the [`isolates.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/isolates.csv) table** |               |
| `iso_name`         | isolates compared against the control isolate(s)            | **Must be a value from the `iso_name` column in the [`isolates.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/isolates.csv) table** |               |

Example: [`tables/ref_isolate_pairs/haveri21b-pair.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/ref_isolate_pairs/haveri21b-pair.csv)

```
| ref_name  | control_iso_name       | iso_name                           |
| --------- | ---------------------- | ---------------------------------- |
| Haveri21b | hCoV-19/Finland/1/2020 | hCoV-19/Finland/THL-202117309/2021 |
| Haveri21b | hCoV-19/Finland/1/2020 | hCoV-19/Finland/THL-202101018/2021 |
| Haveri21b | hCoV-19/Finland/1/2020 | hCoV-19/Finland/THL-202126660/2021 |
| Haveri21b | hCoV-19/Finland/1/2020 | hCoV-19/Finland/THL-202102301/2021 |
```

In this example, the control isolate is `hCoV-19/Finland/1/2020` (_B_ variant), and is the comparison against `hCoV-19/Finland/THL-202117309/2021` (_Delta_ variant), `hCoV-19/Finland/THL-202101018/2021` (_Beta_ variant), `hCoV-19/Finland/THL-202126660/2021` (_Omicron/BA.1_ variant), and `hCoV-19/Finland/THL-202102301/2021` (_Alpha_ variant).

### 3.5 [`tables/subject_history/`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/subject_history){ref_name}-pth.csv ###

| Column name      | Description | Format | Default Value |
| ---------------- | ----------- | ------ | ------------- |
| `ref_name`       | unique identifier for this paper in the larger project | `<surname><2-digit year of publication><letter enumeration, if needed>` | |
| `subject_name`   | subject group identifier. This can include multiple individuals, but they must all share the same history if they are grouped together. | A string with **NO SPACES** (use underscores) | _Required_ |
| `event`          | Includes dosage events (`1st dose`, `2nd dose`, etc.) and (if available/relevant) their isolations (`1st dose isolation`, `2nd dose isolation`, etc.), infections (`infection`) and their isolations (`isolation`).   |        |               |
| `event_date_cmp` | Event date comparison. _Placeholder: use default value_ |        | `=` |
| `event_date`     | Estimated date of the event. **For `isolation` events, this must match the values used in the `collection_date` column of the `rx_plasma` table that you create.**   |        |               |
| `location`       | Country of event |        |               |
| `iso_name`       | Isolate that the patient has been infected with. **THIS IS NOT THE SAME AS THE `iso_name` VALUES SPECIFIED IN THE OTHER TABLES** |        | If the event is not an infection, then `NULL` |
| `vaccine_name`   | Vaccine used to treat patient. **Only values from the `vaccine_name` column in the [`vaccines.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/vaccines.csv) table are allowed.** |        | If the event is not a vaccine dosage, then `NULL` |
| `severity`       |             |        |               |

Example: [`tables/subject_history/haveri21b-pth.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/subject_history/haveri21b-pth.csv)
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

For `event`s that represent a dose (here with values `1st dose`, `2nd dose`, `3rd dose`), a vaccine must be specified in the `vaccine_name` column and must be a value from the `vaccine_name` column in the [`tables/vaccines.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/vaccines.csv) table (in this case, all vaccines were `BNT162b2`). **Note:** for `event` values containing `isolation`, leave `NULL` in the `vaccine_name` column. 

For `event`s that represent an infection (always represented as `infection`), an isolate must be specified in the `iso_name` column and must be a value from the `iso_name` column in the [`tables/isolates.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/isolates.csv) table (in this case the isolates are `B.1. full genome`, `B.1.1.7 full genome` and `B.1.351 full genome`). In most cases, the isolate that is the cause for isolation cannot be fully specified beyond their WHO specification; this means that in most cases the values will be specified at the `full genome` level. **Note:** `iso_name` will be `NULL` for all events that are **not** `infection`. 

For `event`s that represent the collection of plasma (always represented with values containing `isolation`, in this case `3rd dose isolation`, `isolation`, and `1st dose isolation`), the `event_date` for each `subject_name` will be used for the `collection_date` column in the `rx_plasma` table (see [3.5 `tables/rx_plasma/`](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#35-tablesrx_plasmaref_name-plasmacsv) section). **Note:** for `infection` events, the isolation event will be simply `isolation`, but for isolations following a dose the isolation event will specify the dose along with `isolation`. 


### 3.6 [`tables/rx_plasma/`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/rx_plasma){ref_name}-plasma.csv ###

| Column name        | Description | Format | Default Value |
| ------------------ | ----------- | ------ | ------------- |
| `ref_name`         | unique identifier for this paper in the larger project | `<surname><2-digit year of publication><letter enumeration, if needed>` | |
| `rx_name`          | point-level identifier within each `subject_name` | A string with **NO SPACES** (use underscores) |               |
| `subject_name`     |  | A string with **NO SPACES** (use underscores) |               |    
| `collection_date`  |             | `YYYY-MM-DD` |               |    
| `cumulative_group` | _Placeholder value with former use in database program, copy `subject_name` value here_ | A string with **NO SPACES** (use underscores) |               |

Example: [`tables/rx_plasma/haveri21b-plasma.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/rx_plasma/haveri21b-plasma.csv)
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

Whereas the [`subject_history`](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#34-tablessubject_historyref_name-pthcsv) table lists the events that take place for groups of patients (represented by `subject_name`), the `plasma` table relates the `isolation` events of these groups to the way these groups are represented as data, as either _aggregates of points_ or _individual points_ specified in the `rx_name` column.  

In the event that _individual points_ are available, each `subject_name` group relates to a set of _individual points_, each with a distinct `rx_name` value. In this example, the `WT_BNT` group specified `subject_name` column represents a set of 63 data points (likely representing 63 different plasma isolation/collection events) in the `rx_name` column, all beginning with `CP_WT_` and ending with their enumeration (`1`, `2`, ... `63`). In other words, these all belong to the same `subject_name`, implying that they all have the same `event`s that are listed in the `patient_history` table; take note of the `2020-09-20` value in the `collection_date` column that corresponds with the `event_date` for the `isolation` `event` for the `WT_BNT` `subject_name` group in the `patient_history` table. 

Notice also that the `WT_BNT` `subject_name` group also correspond to a set of 63 points in the `rx_name` column, all beginning with `WT_BNT_1dose_` and ending with their enumeration (`1`, `2`, ... `63`). This set of `WT_BNT_1dose_` values under `rx_name` differ from their `CP_WT_` counterparts, as noted by their differing `collection_date`s (`2020-09-20` and `2021-04-19`, respectively). These `WT_BNT_1dose_` points correspond with the `1st dose isolation` `event` in the `patient_history` table. In summary, **to represent multiple `isolation` `event`s for a `subject_name` group, use distinct `rx_name` labels.** 

In the event that data for _aggregates of points_ is collected (i.e a mean or median, etc.), then each _aggregate_ will be treated as a single data point. In this example, the `BNT_Elderly` entry under the `rx_name` column may be a summary of data for a group of patients. 

In any case (_aggregate_ or _point-wise_), the `rx_name` value may be any string that describes their group of data points, commonly including:
- `CP` for convalescent plasma, which may include the variant name if known (in this case, `WT`, `Alpha`, and `Beta`)
- A shorthand for the vaccine name if known (in this case `BNT` for `BNT162b2`)
- A time duration (in [`dejnirattisai22-plasma.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/rx_plasma/dejnirattisai22-plasma.csv), day 28 is represented by `d28` and month 6 by `mo6`, etc.)
- A figure letter/number (in [`lechmere21-plasma.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/rx_plasma/lechmere21-plasma.csv), figure 2A is represented by `2A` and figure 3B by `3B`, etc.)

**NOTE:** a valid entry in the `plasma` table must:
- represent each (`rx_name` - `subject_name`) pair **only once**. If you find duplicates, try distinguishing the groups of data by adjusting the `rx_name` to reflect their differences. 
- match each row with their `collection_date` to a corresponding `event_date` in the `patient_history` table
- not use white-space characters in the `rx_name` and `subject_name` columns (use underscores)

### 3.7 [`tables/rx_potency/`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/rx_potency){ref_name}-pot.csv ###

| Column name           | Description | Format | Default Value |
| --------------------  | ----------- | ------ | ------------- |
| `ref_name`            | unique identifier for this paper in the larger project | `<surname><2-digit year of publication><letter enumeration, if needed>` | |
| `rx_name`             | point-level identifier (for point-wise data) or group-level identifier (aggregate data) | A string with **NO SPACES** (use underscores) |               |
| `iso_name`            | the isolate that is tested against the sera of this `rx_name`  | **Must be a value from the `iso_name` column in the [`isolates.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/isolates.csv) table** |               |
| `section`             | Figure or table from which this data is extracted | `Figure {figure number, including 'S' for supplemental data}` or `Table {table number}` |               |
| `assay_name`          |  | **Must be a value from the `assay_name` column in the [`assays.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/assays.csv) data table** |               |
| `potency_type`        |             |        |               |
| `potency`             |             |        |               |
| `cumulative_count`    | Number of points represented in this group. If this is an individual point, then `1` |        |               |
| `potency_upper_limit` | Upper limit of figure | `integer` |               |
| `potency_lower_limit` | Lower limit of figure            | `integer greater than 1`; all values lower than this are brought to `1` |               |
| `potency_unit`        | Units used in figure | If an `NTXX` type, then `NULL`. If an `ICXX` type, then `ng/ml` (**IF UNITS ARE OTHERWISE IN THE PAPER, CONVERT THEM TO `ng/ml`) |               |
| `date_added`          | the date when this paper has been submitted to the project | `YYYY-MM-DD` |               |

Example: [`tables/rx_potency/haveri21b-pot.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/rx_potency/haveri21b-pot.csv)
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

Note that the first rows (represented by `Table 1` under the `section` column) represent _aggregate_ data, whereas all the rows that follow (represented by `Figure 4` under the `section` column) represent _point-wise_ data. As such, the `Table 1` rows represent their aggregations of 7 or 8 samples with `7`s or `8`s under the `cumulative_count`, whereas **all _point-wise_ data points will be represented by a `1` under the `cumulative_count` column**.

Though not the case in this example, **round each potency value to integers**. 

In this example, the `potency` data is represented by the `NT50` `potency_type`, and thereby has `NULL` values under the `potency_unit` column. Alternatively, in [`zhang21f-pot.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/rx_potency/zhang21f-pot.csv) the first 207 `potency` data points are represented by the `IC50` value under the `potency_type` column; as such, these points are represented by `ng/ml` value under the `potency_unit` column. 

**Note:** though the each row has a unique `rx_name` in this example, it is not a necessary condition ([`zhang21f-pot.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/rx_potency/zhang21f-pot.csv)). However, **each row must have a unique (`rx_name` - `iso_name` - `assay_name`) combination** 

# Step 4: Submitting data #