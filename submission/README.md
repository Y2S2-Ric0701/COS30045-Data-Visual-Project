# Submission files

Files for the COS30045 "Data Visualisation Project Design Book and Website" submission.

| File | What it is |
|---|---|
| `Data Vis Project (2026 S2)_Group 9_Road Crash Data Processing.knwf` | The KNIME data-processing workflow, **exported with data**. |
| `Data Vis Project (2026 S2)_Group 9_Website Code.zip` | The whole project as submitted: website (`src/`), KNIME workflow and datasets (`analysis/`), docs and report assets (`doc/`). A snapshot of this repo without this `submission/` folder. |

The zip is a snapshot: if the repo changes after it was made, rebuild it with
`git archive --format=zip --prefix=COS30045-Data-Visual-Project/ -o "submission/Data Vis Project (2026 S2)_Group 9_Website Code.zip" HEAD -- . ':(exclude)submission'`.

## The KNIME workflow

It is the same workflow as `analysis/road_crash_site_data.knwf`, packaged so it works on any computer:

- **Results included:** every node has been run and its output is saved in the file, so all 108 nodes open green
  and every table and chart can be viewed without running anything.
- **Source data included:** the two AIHW workbooks it reads are inside the workflow's own `data/` folder:
  `hospitalisation_injury_publication_sep2023.xlsx` (national) and
  `state-and-territory-hospitalisation-injury-publication-2023.xlsx` (states).
- **Outputs stay inside:** the 8 CSV files the website uses are in `data/website-csv/`, and re-running the
  workflow writes them there, not anywhere else on the computer.

To open it: KNIME → **File → Import KNIME Workflow…** → choose the `.knwf` file. To re-run it from scratch:
right-click the canvas → **Reset all**, then **Execute all**.

How the workflow is laid out, and which chart node matches which website figure, is described in
[`doc/knime-workflow.md`](../doc/knime-workflow.md). Screenshots for the report are in
[`doc/report-assets/knime-workflow/`](../doc/report-assets/knime-workflow/).

The development copy, `analysis/road_crash_site_data.knwf`, is exported without data and reads the shared
`analysis/dataset/` folder; it is the one to edit.
