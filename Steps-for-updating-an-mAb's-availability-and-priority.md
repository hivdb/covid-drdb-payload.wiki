The availability of a monoclonal antibody (mAb) changes when the mAb is 1) entering next phase of clinical trials; 2) being granted permission or EUA by US FDA; 3) being granted permission by a major country government (CN, EU, or UK). Here listed steps need to be taken for updating an mAb's availability status in DRDB:

1. Update following columns of [antibodies.csv](https://github.com/hivdb/covid-drdb-payload/blob/master/tables/antibodies.csv):
   | Column | Value |
   |--|--|
   | `availability` | "EUA" if granted EUA by FDA<br /> "Approved" if approved by FDA<br /> "XX-Approved" if approved by a major country government (e.g. CN-Approved, EU-Approved, etc.)<br /> Phase 1/2/3 for in clinical trials |
   | `priority` | ranking order: FDA approved (priority<50)<br /> EUA approved (priority<50)<br /> non-US approved (priority<50)<br /> phase 3 (priority between 50 to 500)<br /> phase 2 (priority between 50 to 500)<br /> phase 1 (priority between 50 to 500)
   | `visibility` | TRUE for "Approved", "EUA" and "XX-Approved".<br />Case by case decision required for "Phase 1/2/3".
2. Update the [mAb description](https://github.com/hivdb/chiro-cms/blob/master/resources/mab-description.yml). For example: [hivdb/chiro-cms@`28f3b41`](https://github.com/hivdb/chiro-cms/commit/28f3b41ffcbf22368100a5ed17744358dc6eca9d).