# Intro #
Every neutralization study has some combination of neutralizing agents (convalescent plasma, vaccines) that are tested against a single or combination of variants of SARS-CoV-2 (by use of various assay formats), in order to measure their respective neutralization potency. With the numerous variety of immunity profiles against the numerous variants of SARS-CoV-2, to distinguish the results of each study in the larger project, contributors are required to collect information specific to each study. This includes the immunization and infection history of the sera-donating patients (and in the case of convalescent plasma, this includes the variant that caused the infection), the identity of the isolates and mutation listings of each variant of SARS-CoV-2 tested the technical conditions/set-up for measuring the neutralization potency of each sera against each isolate, as well as metadata pertaining to the paper itself. 

Broadly speaking, the process for contributing to the project will be as follows:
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
  - [3.4 `tables/subject_history/`](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#34-tablessubject_historyref_name-pthcsv)
  - [3.5 `tables/rx_plasma/`](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#35-tablesrx_plasmaref_name-plasmacsv)
  - [3.6 `tables/rx_potency/`](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#36-tablesrx_potencyref_name-potcsv)
  - [3.7 `tables/ref_isolate_pairs/`](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#36-tablesrx_potencyref_name-potcsv)
4. [Submitting data](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#step-4-submitting-data)

The following sections will describe each step in detail. 

# Step 1: Reading and annotating for specific information #
The following sections describe the information you will look for when reading a paper and specifies the column(s) they represent (`isolate`, `rx_name`, etc.) in the [linked data tables](https://github.com/hivdb/covid-drdb-payload/tree/master/tables) (`isolates.csv`, `rx_plasma`, etc.). If specific points of information are not provided, then placeholders will be used (further details covered later). 

Particular pieces of information worth noting:
- `ref_name` - First author
- `doi` - typically found at the top of the paper; only the portion that begins with `10.XXXX/` and on-wards is needed 
- `year` of publication
- `isolate`s of SARS-CoV-2 variants that are assessed for neutralization susceptibility. (See section on isolates and mutations for more information). 
- Immune history of patients, including:
    - Vaccination status, dates of vaccination, and `vaccine` type(s)
    - Infection status, dates of infection, and `isolate`(s) of infection (if available)
    - `location`, by country
- Neutralization assay information: this will specify if the assessment used a live-virus (`assay_name` = `Virus Isolate`) or a pseudovirus  specified in; the allowed `assay_name` values are specified in the [`tables/assays.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/assays.csv) table
- Measures of neutralizing `potency`, keywords: neutralization titer. (See section [Extracting Neutralizing Data](https://github.com/hivdb/covid-drdb-payload/wiki/Entering-neutralization-data-(plasma)#extracting-neutralization-data) for more information). 

# Step 2: Extracting neutralization data #
Given the variety of data-processing and data-visualization programs available to researchers, the plots in each paper will differ in their style to represent similar information, resulting in the need for data extraction techniques particular to each paper. 

For all papers that report potency data, the data collected for this project will be submitted as an `rx_potency` data table entry. In the cases where papers provide only fold-change data (and not potency data), then the data collected will be submitted as an `rx_fold` data table entry. 

When collecting neutralization potency data, the relevant points are:
- `isolate`(s): the variant that is being assessed for susceptibility
- Serum information 
- Assay type
- `date_collected`, if working with temporal studies

Neutralization potency data is represented in different ways between each paper, though there are typical formats that can be specified here, and will all have data represented by their `isolate`,  serum, `assay_name`, and `date_collected` (if working with temporal data) _neutralization group combination_. As well, any paper may report the potency data in multiple ways and in multiple places, leading to the possibility of collecting redundant information. To avoid this, the sources to collect data from follow a prioritization specified and described below. As reflected in the prioritization below, choose potency values of finer granularity (e.g. point-wise data instead of the geometric mean and confidence interval of the point-wise data), if possible. If possible, collect the _pairing_ information that represents multiple tests for the same _neutralization group combination_. 

### A note on embedded figure images ###
The format that each figure is rendered on its page will vary (depending on the authors' preferred data visualization program), and will either be a flat image (png, jpeg, etc.) while the other will be a vectorized image. 

In the case of vectorized images, some contributors to the project may find it useful to extract the svg metadata using image manipulation applications (Adobe Illustrator, Adobe Photoshop, Inkscape, GIMP, etc.) or programming languages (JavaScript, Python, etc.) of their choice, from which they can calculate potency values based on the x-y coordinates of each data point. 

If svg metadata retrieval is not an option, then data from vectorized images may be extracted in the same fashion as data extraction from flat images. __It is recommended that an image manipulation program be used to accurately determine the relative positions of each data point as they are represented in each figure.__

## 2.1 Point-wise (non-aggregated) data: Plots ##
Unless the authors provide the point-wise data in a tabular format, the only way to get data at the point-wise granularity is by extracting them from plots. There are two main types of plots used to represent neutralization potency: ['categorical'](https://seaborn.pydata.org/tutorial/categorical.html) and [sigmoid ('S-curve')](https://en.wikipedia.org/wiki/Sigmoid_function) plots. 

### 2.1.1 Categorical plots ###
Some authors that assess neutralization potency over time choose to 'link' each point to their equivalent serum at multiple time-steps; if possible, collect this information by representing it with a consistent numeric underscore+suffix for each link group  (`CP_1` for the points in the first link group, `CP_2` for the points in the second link group, etc.). 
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
| `first_author`|  first author's name | `"<author surname>, <first letter of author forename><2-digit year of publication><letter enumeration>"` |               |
| `year`        | year of publication | `YYYY` |               |
| `date_added`  | the date when this paper has been submitted to the project | `YYYY-MM-DD` |               |
| `date_updated`| the date when the entry of this paper had been modified after first submission            | `YYYY-MM-DD` | `NULL`              |


Sample: [`tables/articles.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/articles.csv)
>| ref_name | doi | url | first_author | year | date_added | date_updated |
>| -------- | --- | --- | ------------ | ---- | ---------- | ------------ |
>|Baum20|10.1126/science.abd0831|NULL|"Baum, A"|2020|2020-06-23|2021-07-14 |
>|Liu20e|10.1038/s41586-020-2571-7|NULL|"Liu, L"|2020|2020-07-09|NULL |
>|Du20|10.1016/j.cell.2020.09.035|NULL|"Du, S"|2020|2020-09-03|2021-07-07 |
>|Weisblum20|10.7554/elife.61312|NULL|"Weisblum, Y"|2020|2020-11-04|NULL |
>|...|...|...|...|...|...|...|
>| Haveri21b| 10.1101/2021.12.22.21268273| NULL| "Haveri, A" | 2021 | 2022-01-28 | NULL | 

Entry for `Haveri21b` added to end of `articles.csv` on 2022-01-28, and this article is the second  paper they had published in 2021 that we have collected.

### 3.2 [`tables/isolates.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/isolates.csv) ###
Both the [`tables/rx_potency/`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/rx_potency) and the [`tables/ref_isolate_pairs/`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/ref_isolate_pairs) tables that you will create for your paper have the `iso_name` column, which is used to specify the isolate of SARS-Cov-2 involved in the paper. When referencing the isolates in these tables, they must reference an existing `iso_name` in the `isolates.csv` table. 

If the `iso_name` you wish to record is not available in the `isolates.csv` table, then you must add it to the table, along with its mutation list in the `isolate_mutations.csv` table (see below under `isolate_mutations`). 

**NOTE:** _the `iso_name`s used in the [`tables/subject_history/`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/subject_history) tables **do not necessarily** match the `iso_name`s used in the `rx_potency` and `ref_isolate_pairs` tables. (See below under `subject_history`)_

| Column name     | Description | Format | Default Value |
| --------------- | ----------- | ------ | ------------- |
| `iso_name`      | isolate name, as specific as possible (see isolates page for more info)  |        | `Unknown variant` |
| `var_name`      | variant name |        | `Unknown variant` |
| `site_directed` | _Placeholder, use default value_ |        | `FALSE` |
| `gisaid_id`     | GISAID ID, specific to each variant | `<all of GISAID, except for decimal values>` | `NULL` |
| `genbank_accn`  | _Placeholder, use default value_ |        | `NULL` |
| `expandable`    | _Placeholder, use default value_            |        | `FALSE` |


Sample: [`tables/isolates.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/isolates.csv)
>|   | iso_name | var_name | site_directed | gisaid_id | genbank_accn | expandable |
>|---| -------- | -------- | ------------- | --------- | ------------ | ---------- |
>|2| Unknown variant | Unknown variant | FALSE | NULL | NULL | FALSE |
>|...| ... | ... | ... | ... | ... | ... |
>|5| S:69del+70del+453F+614G+692V+1229I | B.1.1.298 | FALSE | NULL | NULL | TRUE |
>|...| ... | ... | ... | ... | ... | ... |
>|7| B.1.1.7 full genome | Alpha | FALSE | NULL | NULL | TRUE |
>|...| ... | ... | ... | ... | ... | ... |
>|807| hCoV-19/Finland/1/2020 | B | FALSE | 407079 | MT020781.2 | TRUE |
>|...| ... | ... | ... | ... | ... | ... |
>|954|hCoV-19/Finland/THL-202102301/2021 | Alpha | FALSE | 2590786 | NULL | TRUE |
>|955|hCoV-19/Finland/THL-202117309/2021 | Delta | FALSE | 2557176 | NULL | TRUE |
>|956|hCoV-19/Finland/THL-202101018/2021 | Beta | FALSE | 3471851 | NULL | TRUE |
>|...| ... | ... | ... | ... | ... | ... |
>|1151|hCoV-19/Finland/THL-202126660/2021 | Omicron/BA.1 | FALSE | 8768822 | NULL | TRUE |
>|...| ... | ... | ... | ... | ... | ... |

The entry for when the `iso_name` is unknown is listed.
Some entries have an `iso_name` that is the mutation list itself as shown here with `S:69del+70del+453F+614G+692V+1229I`.
Other entries are a common reference as shown here with `B.1.1.7 full genome`.
[] All `iso_name`s listed in `isolates.csv` are unique. 

For the `Haveri21b` examples detailed below, this paper uses `iso_name`s: 
- `hCoV-19/Finland/1/2020` (_B_ variant),
- `hCoV-19/Finland/THL-202102301/2021` (_Alpha_ variant)
- `hCoV-19/Finland/THL-202117309/2021` (_Delta_ varian
- `hCoV-19/Finland/THL-202101018/2021` (_Beta_ variant)
- `hCoV-19/Finland/THL-202126660/2021` (_Omicron/BA.1_ variant)

### 3.3 [`tables/isolate_mutations.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/isolate_mutations.csv) ###
Each isolate listed in the `isolates.csv` table has a list of mutations that are recorded in the `isolate_mutations.csv` table. 
If you are adding a new isolate(s) to the `isolates.csv` table, then you will also add the new isolates' mutation list to the `isolate_mutations.csv` table. 

| Column name     | Description | Format | Default Value |
| --------------- | ----------- | ------ | ------------- |
| `iso_name`      | isolate name, as specific as possible (see isolates page for more info) |        |               |
| `gene`          |             |        |               |
| `position`      |             |        |               |
| `amino_acid`    |             |        |               |
| `count`         |             |        | `NULL` |
| `total`         |             |        | `NULL` |


Sample: [`tables/isolate_mutations.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/isolate_mutations.csv)
>| iso_name | gene | position | amino_acid | count | total |
>| -------- | ---- | -------- | ---------- | ----- | ----- |
>| S:69del+70del+453F+614G+692V+1229I | S | 69 | del | NULL | NULL |
>| S:69del+70del+453F+614G+692V+1229I | S | 70 | del | NULL | NULL |
>| S:69del+70del+453F+614G+692V+1229I | S | 453 | F | NULL | NULL |
>| S:69del+70del+453F+614G+692V+1229I | S | 614 | G | NULL | NULL |
>| S:69del+70del+453F+614G+692V+1229I | S | 692 | V | NULL | NULL |
>| S:69del+70del+453F+614G+692V+1229I | S | 1229 | I | NULL | NULL |
>| ... | ... | ... | ... | ... | ... |
>| B.1.1.7 full genome | N | 3 | L | NULL | NULL |
>| B.1.1.7 full genome | N | 235 | F | NULL | NULL |
>| B.1.1.7 full genome | nsp6 | 106 | del | NULL | NULL |
>| B.1.1.7 full genome | nsp6 | 107 | del | NULL | NULL |
>| B.1.1.7 full genome | nsp6 | 108 | del | NULL | NULL |
>| B.1.1.7 full genome | ORF8 | 27 | stop | NULL | NULL |
>| B.1.1.7 full genome | ORF8 | 52 | I | NULL | NULL |
>| B.1.1.7 full genome | ORF8 | 73 | C | NULL | NULL |
>| B.1.1.7 full genome | PLpro | 183 | I | NULL | NULL |
>| B.1.1.7 full genome | PLpro | 890 | D | NULL | NULL |
>| B.1.1.7 full genome | PLpro | 1412 | T | NULL | NULL |
>| B.1.1.7 full genome | RdRP | 323 | L | NULL | NULL |
>| B.1.1.7 full genome | S | 69 | del | NULL | NULL |
>| B.1.1.7 full genome | S | 70 | del | NULL | NULL |
>| B.1.1.7 full genome | S | 144 | del | NULL | NULL |
>| B.1.1.7 full genome | S | 145 | del | NULL | NULL |
>| B.1.1.7 full genome | S | 501 | Y | NULL | NULL |
>| B.1.1.7 full genome | S | 570 | D | NULL | NULL |
>| B.1.1.7 full genome | S | 614 | G | NULL | NULL |
>| B.1.1.7 full genome | S | 681 | H | NULL | NULL |
>| B.1.1.7 full genome | S | 716 | I | NULL | NULL |
>| B.1.1.7 full genome | S | 982 | A | NULL | NULL |
>| B.1.1.7 full genome | S | 1118 | H | NULL | NULL |
>| B.1.1.7 full genome | N | 203 | K | NULL | NULL |
>| B.1.1.7 full genome | N | 204 | R | NULL | NULL |
>| ... | ... | ... | ... | ... | ... |
>| hCoV-19/Finland/1/2020 | S | 49 | Y | NULL | NULL |
>| ... | ... | ... | ... | ... | ... |
>| hCoV-19/Finland/THL-202102301/2021 | PLpro | 183 | I | NULL | NULL |
>| hCoV-19/Finland/THL-202102301/2021 | PLpro | 890 | D | NULL | NULL |
>| hCoV-19/Finland/THL-202102301/2021 | PLpro | 1412 | T | NULL | NULL |
>| hCoV-19/Finland/THL-202102301/2021 | nsp6 | 106 | del | NULL | NULL |
>| hCoV-19/Finland/THL-202102301/2021 | nsp6 | 107 | del | NULL | NULL |
>| hCoV-19/Finland/THL-202102301/2021 | nsp6 | 108 | del | NULL | NULL |
>| hCoV-19/Finland/THL-202102301/2021 | RdRP | 323 | L | NULL | NULL |
>| hCoV-19/Finland/THL-202102301/2021 | S | 69 | del | NULL | NULL |
>| hCoV-19/Finland/THL-202102301/2021 | S | 70 | del | NULL | NULL |
>| hCoV-19/Finland/THL-202102301/2021 | S | 144 | del | NULL | NULL |
>| hCoV-19/Finland/THL-202102301/2021 | S | 501 | Y | NULL | NULL |
>| hCoV-19/Finland/THL-202102301/2021 | S | 570 | D | NULL | NULL |
>| hCoV-19/Finland/THL-202102301/2021 | S | 614 | G | NULL | NULL |
>| hCoV-19/Finland/THL-202102301/2021 | S | 681 | H | NULL | NULL |
>| hCoV-19/Finland/THL-202102301/2021 | S | 716 | I | NULL | NULL |
>| hCoV-19/Finland/THL-202102301/2021 | S | 982 | A | NULL | NULL |
>| hCoV-19/Finland/THL-202102301/2021 | S | 1118 | H | NULL | NULL |
>| hCoV-19/Finland/THL-202102301/2021 | ORF7b | 32 | F | NULL | NULL |
>| hCoV-19/Finland/THL-202102301/2021 | ORF8 | 27 | stop | NULL | NULL |
>| hCoV-19/Finland/THL-202102301/2021 | ORF8 | 52 | I | NULL | NULL |
>| hCoV-19/Finland/THL-202102301/2021 | ORF8 | 68 | stop | NULL | NULL |
>| hCoV-19/Finland/THL-202102301/2021 | ORF8 | 73 | C | NULL | NULL |
>| hCoV-19/Finland/THL-202102301/2021 | N | 3 | L | NULL | NULL |
>| hCoV-19/Finland/THL-202102301/2021 | N | 203 | K | NULL | NULL |
>| hCoV-19/Finland/THL-202102301/2021 | N | 204 | R | NULL | NULL |
>| hCoV-19/Finland/THL-202102301/2021 | N | 235 | F | NULL | NULL |
>| ... | ... | ... | ... | ... | ... |
>| hCoV-19/Finland/THL-202117309/2021 | nsp2 | 215 | I | NULL | NULL |
>| hCoV-19/Finland/THL-202117309/2021 | PLpro | 488 | S | NULL | NULL |
>| hCoV-19/Finland/THL-202117309/2021 | PLpro | 1063 | I | NULL | NULL |
>| hCoV-19/Finland/THL-202117309/2021 | PLpro | 1228 | L | NULL | NULL |
>| hCoV-19/Finland/THL-202117309/2021 | PLpro | 1469 | S | NULL | NULL |
>| hCoV-19/Finland/THL-202117309/2021 | nsp4 | 167 | L | NULL | NULL |
>| hCoV-19/Finland/THL-202117309/2021 | nsp4 | 492 | I | NULL | NULL |
>| hCoV-19/Finland/THL-202117309/2021 | nsp6 | 77 | A | NULL | NULL |
>| hCoV-19/Finland/THL-202117309/2021 | RdRP | 323 | L | NULL | NULL |
>| hCoV-19/Finland/THL-202117309/2021 | RdRP | 671 | S | NULL | NULL |
>| hCoV-19/Finland/THL-202117309/2021 | nsp13 | 77 | L | NULL | NULL |
>| hCoV-19/Finland/THL-202117309/2021 | nsp13 | 598 | V | NULL | NULL |
>| hCoV-19/Finland/THL-202117309/2021 | nsp14 | 394 | V | NULL | NULL |
>| hCoV-19/Finland/THL-202117309/2021 | S | 19 | R | NULL | NULL |
>| hCoV-19/Finland/THL-202117309/2021 | S | 95 | I | NULL | NULL |
>| hCoV-19/Finland/THL-202117309/2021 | S | 156 | del | NULL | NULL |
>| hCoV-19/Finland/THL-202117309/2021 | S | 157 | del | NULL | NULL |
>| hCoV-19/Finland/THL-202117309/2021 | S | 158 | G | NULL | NULL |
>| hCoV-19/Finland/THL-202117309/2021 | S | 452 | R | NULL | NULL |
>| hCoV-19/Finland/THL-202117309/2021 | S | 478 | K | NULL | NULL |
>| hCoV-19/Finland/THL-202117309/2021 | S | 614 | G | NULL | NULL |
>| hCoV-19/Finland/THL-202117309/2021 | S | 681 | R | NULL | NULL |
>| hCoV-19/Finland/THL-202117309/2021 | ORF3a | 26 | L | NULL | NULL |
>| hCoV-19/Finland/THL-202117309/2021 | M | 82 | T | NULL | NULL |
>| hCoV-19/Finland/THL-202117309/2021 | ORF7a | 82 | A | NULL | NULL |
>| hCoV-19/Finland/THL-202117309/2021 | ORF7a | 120 | I | NULL | NULL |
>| hCoV-19/Finland/THL-202117309/2021 | ORF7b | 40 | I | NULL | NULL |
>| hCoV-19/Finland/THL-202117309/2021 | ORF8 | 119 | del | NULL | NULL |
>| hCoV-19/Finland/THL-202117309/2021 | ORF8 | 120 | del | NULL | NULL |
>| hCoV-19/Finland/THL-202117309/2021 | N | 203 | M | NULL | NULL |
>| hCoV-19/Finland/THL-202117309/2021 | N | 215 | C | NULL | NULL |
>| hCoV-19/Finland/THL-202117309/2021 | N | 377 | Y | NULL | NULL |
>| ... | ... | ... | ... | ... | ... |
>| hCoV-19/Finland/THL-202101018/2021 | nsp2 | 85 | I | NULL | NULL |
>| hCoV-19/Finland/THL-202101018/2021 | PLpro | 837 | N | NULL | NULL |
>| hCoV-19/Finland/THL-202101018/2021 | _3CLpro | 90 | R | NULL | NULL |
>| hCoV-19/Finland/THL-202101018/2021 | RdRP | 323 | L | NULL | NULL |
>| hCoV-19/Finland/THL-202101018/2021 | RdRP | 671 | S | NULL | NULL |
>| hCoV-19/Finland/THL-202101018/2021 | S | 80 | A | NULL | NULL |
>| hCoV-19/Finland/THL-202101018/2021 | S | 215 | G | NULL | NULL |
>| hCoV-19/Finland/THL-202101018/2021 | S | 241 | del | NULL | NULL |
>| hCoV-19/Finland/THL-202101018/2021 | S | 242 | del | NULL | NULL |
>| hCoV-19/Finland/THL-202101018/2021 | S | 243 | del | NULL | NULL |
>| hCoV-19/Finland/THL-202101018/2021 | S | 484 | K | NULL | NULL |
>| hCoV-19/Finland/THL-202101018/2021 | S | 501 | Y | NULL | NULL |
>| hCoV-19/Finland/THL-202101018/2021 | S | 614 | G | NULL | NULL |
>| hCoV-19/Finland/THL-202101018/2021 | S | 791 | V | NULL | NULL |
>| hCoV-19/Finland/THL-202101018/2021 | ORF3a | 57 | H | NULL | NULL |
>| hCoV-19/Finland/THL-202101018/2021 | ORF3a | 171 | L | NULL | NULL |
>| hCoV-19/Finland/THL-202101018/2021 | E | 71 | L | NULL | NULL |
>| hCoV-19/Finland/THL-202101018/2021 | N | 205 | I | NULL | NULL |
>| ... | ... | ... | ... | ... | ... |
>| hCoV-19/Finland/THL-202126660/2021 | PLpro | 38 | R | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | PLpro | 1265 | del | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | PLpro | 1266 | I | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | PLpro | 1892 | T | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | nsp4 | 492 | I | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | _3CLpro | 132 | H | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | nsp6 | 105 | del | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | nsp6 | 106 | del | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | nsp6 | 107 | del | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | nsp6 | 189 | V | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | RdRP | 323 | L | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | nsp14 | 42 | V | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | S | 67 | V | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | S | 69 | del | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | S | 70 | del | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | S | 95 | I | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | S | 142 | D | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | S | 143 | del | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | S | 144 | del | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | S | 145 | del | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | S | 211 | I | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | S | 212 | del | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | S | 214 | ins | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | S | 339 | D | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | S | 371 | L | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | S | 373 | P | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | S | 375 | F | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | S | 417 | N | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | S | 440 | K | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | S | 446 | S | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | S | 477 | N | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | S | 478 | K | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | S | 484 | A | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | S | 493 | R | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | S | 496 | S | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | S | 498 | R | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | S | 501 | Y | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | S | 505 | H | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | S | 547 | K | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | S | 614 | G | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | S | 655 | Y | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | S | 679 | K | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | S | 681 | H | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | S | 764 | K | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | S | 796 | Y | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | S | 856 | K | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | S | 954 | H | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | S | 969 | K | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | S | 981 | F | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | E | 9 | I | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | M | 3 | G | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | M | 19 | E | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | M | 63 | T | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | N | 13 | L | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | N | 31 | del | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | N | 32 | del | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | N | 33 | del | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | N | 203 | K | NULL | NULL |
>| hCoV-19/Finland/THL-202126660/2021 | N | 204 | R | NULL | NULL |


The complete mutation list for `iso_name`s:
- `S:69del+70del+453F+614G+692V+1229I` (_B.1.1.298_ variant, 7 mutations, note that the mutations listed reflect the `iso_name`)
- `B.1.1.7 full genome` (_Alpha_ variant, 25 mutations)

and for the `Haveri21b` examples recorded below:
- `hCoV-19/Finland/1/2020` (_B_ variant, 1 mutation)
- `hCoV-19/Finland/THL-202102301/2021` (_Alpha_ variant, 26 mutations)
- `hCoV-19/Finland/THL-202117309/2021` (_Delta_ variant, 32 mutations)
- `hCoV-19/Finland/THL-202101018/2021` (_Beta_ variant, 18 mutations)
- `hCoV-19/Finland/THL-202126660/2021` (_Omicron/BA.1_ variant, _**59**_ mutations)

## Create new tables ##
### 3.4 [`tables/subject_history/`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/subject_history){ref_name}-pth.csv ###

| Column name      | Description | Format | Default Value |
| ---------------- | ----------- | ------ | ------------- |
| `ref_name`       |             |        |               |
| `subject_name`   |             |        |               |
| `event`          |             |        |               |
| `event_date_cmp` |             |        |               |
| `event_date`     |             |        |               |
| `location`       |             |        |               |
| `iso_name`       |             |        |               |
| `vaccine_name`   |             |        |               |
| `severity`       |             |        |               |

>Example: [`tables/subject_history/haveri21b-pth.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/subject_history/haveri21b-pth.csv)
>| ref_name | subject_name | event | event_date_cmp | event_date | location | iso_name | vaccine_name | severity |
>| -------- | ------------ | ----- | -------------- | ---------- | -------- | -------- | ------------ | -------- |
>| Haveri21b | BNT_Elderly | 1st dose | ~ | 2021-01-01 | Finland | NULL | BNT162b2 | NULL |
>| Haveri21b | BNT_Elderly | 2nd dose | ~ | 2021-01-22 | Finland | NULL | BNT162b2 | NULL |
>| Haveri21b | BNT_Elderly | 3rd dose | ~ | 2021-09-24 | Finland | NULL | BNT162b2 | NULL |
>| Haveri21b | BNT_Elderly | 3rd dose isolation | ~ | 2021-10-24 | Finland | NULL | NULL | NULL |
>| Haveri21b | BNT_HCW | 1st dose | ~ | 2021-01-01 | Finland | NULL | BNT162b2 | NULL |
>| Haveri21b | BNT_HCW | 2nd dose | ~ | 2021-01-22 | Finland | NULL | BNT162b2 | NULL |
>| Haveri21b | BNT_HCW | 3rd dose | ~ | 2021-09-24 | Finland | NULL | BNT162b2 | NULL |
>| Haveri21b | BNT_HCW | 3rd dose isolation | ~ | 2021-10-24 | Finland | NULL | NULL | NULL |
>| Haveri21b | BNT_HCW | 3rd dose isolation | ~ | 2021-11-23 | Finland | NULL | NULL | NULL |
>| Haveri21b | WT_BNT | infection | ~ | 2020-08-01 | Finland | B.1 full genome | NULL | NULL |
>| Haveri21b | WT_BNT | isolation | ~ | 2020-09-20 | Finland | NULL | NULL | NULL |
>| Haveri21b | WT_BNT | 1st dose | ~ | 2021-03-20 | Finland | NULL | BNT162b2 | NULL |
>| Haveri21b | WT_BNT | 1st dose isolation | ~ | 2021-04-19 | Finland | NULL | NULL | NULL |
>| Haveri21b | Alpha_BNT | infection | ~ | 2021-01-01 | Finland | B.1.1.7 full genome | NULL | NULL |
>| Haveri21b | Alpha_BNT | isolation | ~ | 2021-02-20 | Finland | NULL | NULL | NULL |
>| Haveri21b | Alpha_BNT | 1st dose | ~ | 2021-08-20 | Finland | NULL | BNT162b2 | NULL |
>| Haveri21b | Alpha_BNT | 1st dose isolation | ~ | 2021-09-19 | Finland | NULL | NULL | NULL |
>| Haveri21b | Beta_BNT | infection | ~ | 2021-01-01 | Finland | B.1.351 full genome | NULL | NULL |
>| Haveri21b | Beta_BNT | isolation | ~ | 2021-02-20 | Finland | NULL | NULL | NULL |
>| Haveri21b | Beta_BNT | 1st dose | ~ | 2021-08-20 | Finland | NULL | BNT162b2 | NULL |
>| Haveri21b | Beta_BNT | 1st dose isolation | ~ | 2021-09-19 | Finland | NULL | NULL | NULL |


### 3.5 [`tables/rx_plasma/`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/rx_plasma){ref_name}-plasma.csv ###

| Column name        | Description | Format | Default Value |
| ------------------ | ----------- | ------ | ------------- |
| `ref_name`         |             |        |               |
| `rx_name`          |             |        |               |
| `subject_name`     |             |        |               |    
| `collection_date`  |             |        |               |    
| `cumulative_group` |             |        |               |

>Example: [`tables/rx_plasma/haveri21b-plasma.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/rx_plasma/haveri21b-plasma.csv)
>| ref_name | rx_name | subject_name | collection_date | cumulative_group |
>| -------- | ------- | ------------ | --------------- | ---------------- |
>| Haveri21b | BNT_Elderly | BNT_Elderly | 2021-10-24 | BNT_Elderly |
>| Haveri21b | BNT_HCW_1m | BNT_HCW | 2021-10-24 | BNT_HCW |
>| Haveri21b | BNT_HCW_2m | BNT_HCW | 2021-11-23 | BNT_HCW |
>| Haveri21b | CP_WT_1 | WT_BNT | 2020-09-20 | WT_BNT |
>| Haveri21b | CP_WT_2 | WT_BNT | 2020-09-20 | WT_BNT |
>| ... | ... | ... | ... | ... |
>| Haveri21b | CP_WT_63 | WT_BNT | 2020-09-20 | WT_BNT |
>| Haveri21b | WT_BNT_1dose_1 | WT_BNT | 2021-04-19 | WT_BNT |
>| Haveri21b | WT_BNT_1dose_2 | WT_BNT | 2021-04-19 | WT_BNT |
>| ... | ... | ... | ... | ... |
>| Haveri21b | WT_BNT_1dose_63 | WT_BNT | 2021-04-19 | WT_BNT |
>| Haveri21b | CP_Alpha_1 | Alpha_BNT | 2021-02-20 | Alpha_BNT |
>| Haveri21b | CP_Alpha_2 | Alpha_BNT | 2021-02-20 | Alpha_BNT |
>| ... | ... | ... | ... | ... |
>| Haveri21b | CP_Alpha_100 | Alpha_BNT | 2021-02-20 | Alpha_BNT |
>| Haveri21b | Alpha_BNT_1dose_1 | Alpha_BNT | 2021-09-19 | Alpha_BNT |
>| Haveri21b | Alpha_BNT_1dose_2 | Alpha_BNT | 2021-09-19 | Alpha_BNT |
>| ... | ... | ... | ... | ... |
>| Haveri21b | Alpha_BNT_1dose_100 | Alpha_BNT | 2021-09-19 | Alpha_BNT |
>| Haveri21b | CP_Beta_1 | Beta_BNT | 2021-02-20 | Beta_BNT |
>| Haveri21b | CP_Beta_2 | Beta_BNT | 2021-02-20 | Beta_BNT |
>| ... | ... | ... | ... | ... |
>| Haveri21b | CP_Beta_25 | Beta_BNT | 2021-02-20 | Beta_BNT |
>| Haveri21b | Beta_BNT_1dose_1 | Beta_BNT | 2021-09-19 | Beta_BNT |
>| Haveri21b | Beta_BNT_1dose_2 | Beta_BNT | 2021-09-19 | Beta_BNT |
>| ... | ... | ... | ... | ... |
>| Haveri21b | Beta_BNT_1dose_30 | Beta_BNT | 2021-09-19 | Beta_BNT |


### 3.6 [`tables/rx_potency/`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/rx_potency){ref_name}-pot.csv ###

| Column name           | Description | Format | Default Value |
| --------------------  | ----------- | ------ | ------------- |
| `ref_name`            |             |        |               |
| `rx_name`             |             |        |               |
| `iso_name`            |             |        |               |
| `section`             |             |        |               |
| `assay_name`          |             |        |               |
| `potency_type`        |             |        |               |
| `potency`             |             |        |               |
| `cumulative_count`    |             |        |               |
| `potency_upper_limit` |             |        |               |
| `potency_lower_limit` |             |        |               |
| `potency_unit`        |             |        |               |
| `date_added`          |             |        |               |

>Example: [`tables/rx_potency/haveri21b-pot.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/rx_potency/haveri21b-pot.csv)
>| ref_name | rx_name | iso_name | section | assay_name | potency_type | potency | cumulative_count | potency_upper_limit | potency_lower_limit | potency_unit | date_added |
>| -------- | ------- | -------- | ------- | ---------- | ------------ | ------- | ---------------- | ------------------- | ------------------- | ------------ | ---------- |
>| Haveri21b | BNT_Elderly | hCoV-19/Finland/1/2020 | Table 1 | Virus isolate | NT50 | 180 | 7 | 2048 | 4 | NULL | 2022-01-28 |
>| Haveri21b | BNT_HCW_1m | hCoV-19/Finland/1/2020 | Table 1 | Virus isolate | NT50 | 290 | 7 | 2048 | 4 | NULL | 2022-01-28 |
>| Haveri21b | BNT_HCW_2m | hCoV-19/Finland/1/2020 | Table 1 | Virus isolate | NT50 | 420 | 8 | 2048 | 4 | NULL | 2022-01-28 |
>| Haveri21b | BNT_Elderly | hCoV-19/Finland/THL-202117309/2021 | Table 1 | Virus isolate | NT50 | 24 | 7 | 2048 | 4 | NULL | 2022-01-28 |
>| Haveri21b | BNT_HCW_1m | hCoV-19/Finland/THL-202117309/2021 | Table 1 | Virus isolate | NT50 | 140 | 7 | 2048 | 4 | NULL | 2022-01-28 |
>| Haveri21b | BNT_HCW_2m | hCoV-19/Finland/THL-202117309/2021 | Table 1 | Virus isolate | NT50 | 150 | 8 | 2048 | 4 | NULL | 2022-01-28 |
>| Haveri21b | BNT_Elderly | hCoV-19/Finland/THL-202101018/2021 | Table 1 | Virus isolate | NT50 | 12 | 7 | 2048 | 4 | NULL | 2022-01-28 |
>| Haveri21b | BNT_HCW_1m | hCoV-19/Finland/THL-202101018/2021 | Table 1 | Virus isolate | NT50 | 64 | 7 | 2048 | 4 | NULL | 2022-01-28 |
>| Haveri21b | BNT_HCW_2m | hCoV-19/Finland/THL-202101018/2021 | Table 1 | Virus isolate | NT50 | 78 | 8 | 2048 | 4 | NULL | 2022-01-28 |
>| Haveri21b | BNT_Elderly | hCoV-19/Finland/THL-202126660/2021 | Table 1 | Virus isolate | NT50 | 6.7 | 7 | 2048 | 4 | NULL | 2022-01-28 |
>| Haveri21b | BNT_HCW_1m | hCoV-19/Finland/THL-202126660/2021 | Table 1 | Virus isolate | NT50 | 24 | 7 | 2048 | 4 | NULL | 2022-01-28 |
>| Haveri21b | BNT_HCW_2m | hCoV-19/Finland/THL-202126660/2021 | Table 1 | Virus isolate | NT50 | 41 | 8 | 2048 | 4 | NULL | 2022-01-28 |
>| Haveri21b | CP_WT_1 | hCoV-19/Finland/1/2020 | Figure 4 | Virus isolate | NT50 | 96 | 1 | 4096 | 4 | NULL | 2022-01-28 |
>| Haveri21b | CP_WT_2 | hCoV-19/Finland/1/2020 | Figure 4 | Virus isolate | NT50 | 96 | 1 | 4096 | 4 | NULL | 2022-01-28 |
>| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
>| Haveri21b | CP_WT_63 | hCoV-19/Finland/THL-202126660/2021 | Figure 4 | Virus isolate | NT50 | 2 | 1 | 4096 | 4 | NULL | 2022-01-28 |
>| Haveri21b | WT_BNT_1dose_1 | hCoV-19/Finland/1/2020 | Figure 4 | Virus isolate | NT50 | 4096 | 1 | 4096 | 4 | NULL | 2022-01-28 |
>| Haveri21b | WT_BNT_1dose_2 | hCoV-19/Finland/1/2020 | Figure 4 | Virus isolate | NT50 | 3072 | 1 | 4096 | 4 | NULL | 2022-01-28 |
>| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
>| Haveri21b | WT_BNT_1dose_63 | hCoV-19/Finland/THL-202126660/2021 | Figure 4 | Virus isolate | NT50 | 4 | 1 | 4096 | 4 | NULL | 2022-01-28 |
>| Haveri21b | CP_Alpha_1 | hCoV-19/Finland/1/2020 | Figure 4 | Virus isolate | NT50 | 1024 | 1 | 4096 | 4 | NULL | 2022-01-28 |
>| Haveri21b | CP_Alpha_2 | hCoV-19/Finland/1/2020 | Figure 4 | Virus isolate | NT50 | 256 | 1 | 4096 | 4 | NULL | 2022-01-28 |
>| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
>| Haveri21b | CP_Alpha_100 | hCoV-19/Finland/THL-202126660/2021 | Figure 4 | Virus isolate | NT50 | 2 | 1 | 4096 | 4 | NULL | 2022-01-28 |
>| Haveri21b | Alpha_BNT_1dose_1 | hCoV-19/Finland/1/2020 | Figure 4 | Virus isolate | NT50 | 4096 | 1 | 4096 | 4 | NULL | 2022-01-28 |
>| Haveri21b | Alpha_BNT_1dose_2 | hCoV-19/Finland/1/2020 | Figure 4 | Virus isolate | NT50 | 4096 | 1 | 4096 | 4 | NULL | 2022-01-28 |
>| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
>| Haveri21b | Alpha_BNT_1dose_100 | hCoV-19/Finland/THL-202126660/2021 | Figure 4 | Virus isolate | NT50 | 12 | 1 | 4096 | 4 | NULL | 2022-01-28 |
>| Haveri21b | CP_Beta_1 | hCoV-19/Finland/1/2020 | Figure 4 | Virus isolate | NT50 | 64 | 1 | 4096 | 4 | NULL | 2022-01-28 |
>| Haveri21b | CP_Beta_2 | hCoV-19/Finland/1/2020 | Figure 4 | Virus isolate | NT50 | 8 | 1 | 4096 | 4 | NULL | 2022-01-28 |
>| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
>| Haveri21b | CP_Beta_25 | hCoV-19/Finland/THL-202126660/2021 | Figure 4 | Virus isolate | NT50 | 2 | 1 | 4096 | 4 | NULL | 2022-01-28 |
>| Haveri21b | Beta_BNT_1dose_1 | hCoV-19/Finland/1/2020 | Figure 4 | Virus isolate | NT50 | 2048 | 1 | 4096 | 4 | NULL | 2022-01-28 |
>| Haveri21b | Beta_BNT_1dose_2 | hCoV-19/Finland/1/2020 | Figure 4 | Virus isolate | NT50 | 512 | 1 | 4096 | 4 | NULL | 2022-01-28 |
>| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
>| Haveri21b | Beta_BNT_1dose_30 | hCoV-19/Finland/THL-202126660/2021 | Figure 4 | Virus isolate | NT50 | 2 | 1 | 4096 | 4 | NULL | 2022-01-28 |

### 3.7 [`tables/ref_isolate_pairs/`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/ref_isolate_pairs){ref_name}-pair.csv ###

| Column name        | Description | Format | Default Value |
| ------------------ | ----------- | ------ | ------------- |
| `ref_name`         |             |        |               |
| `control_iso_name` |             |        |               |
| `iso_name`         |             |        |               |

>Example: [`tables/ref_isolate_pairs/haveri21b-pair.csv`](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/ref_isolate_pairs/haveri21b-pair.csv)
>| ref_name | control_iso_name | iso_name |
>| -------- | ---------------- | -------- |
>| Haveri21b | hCoV-19/Finland/1/2020 | hCoV-19/Finland/THL-202117309/2021 | 955
>| Haveri21b | hCoV-19/Finland/1/2020 | hCoV-19/Finland/THL-202101018/2021 | 956
>| Haveri21b | hCoV-19/Finland/1/2020 | hCoV-19/Finland/THL-202126660/2021 | 1151
>| Haveri21b | hCoV-19/Finland/1/2020 | hCoV-19/Finland/THL-202102301/2021 | 954

807
# Step 4: Submitting data #