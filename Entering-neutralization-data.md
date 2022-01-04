This instruction describes the steps and methods to entering neutralization data into the COVID-DRDB database. A [pull request](https://github.com/hivdb/covid-drdb-payload/pulls) will be reviewed and accepted if it is created following this instruction.

## Step 1: create fork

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

## Step 3: Identify isolates and variants




[References.docx]: https://office365stanford-my.sharepoint.com/:x:/g/personal/philiptz_stanford_edu/EWUA2O46j6dPqByWwTpfqIABcUMKVcqrkYNKwSiOPd6c_g?e=mW064T