# Report assets: KNIME workflow

Images and data from `analysis/road_crash_site_data.knwf`, ready to use in the project report.
See [`doc/knime-workflow.md`](../../knime-workflow.md) for how the workflow works.

| Folder / file | What it is |
|---|---|
| `screenshots/` | The workflow as KNIME draws it. `00_whole_workflow` (PNG, and SVG for sharp printing) shows everything; `01`–`07` show one box each, large enough to read every node name and label. |
| `charts/` | The 15 KNIME chart views, one per website figure, named by the figure's title. |
| `csv/` | The 8 data files the website reads. Copies of `src/data/` at the time of export, for the report's appendix. |
| `node-checklist.md` | All 108 workflow nodes, grouped by box, with the screenshot each one appears in. |

| Screenshot | Box |
|---|---|
| `01_0_prepare_data` | 0 · Prepare the national data |
| `02_q1_who` | Q1 · Who ends up in hospital? (Figures 1.1–1.3) |
| `03_q2_trends` | Q2 · Is it getting better or worse? (Figures 2.1–2.3) |
| `04_q3_2_city_or_country` | Q3 · City or country (Figure 3.2) |
| `05_q4_what_they_hit` | Q4 · What did they crash into? (Figures 4.1–4.3) |
| `06_q5_severity` | Q5 · Who is hurt the worst? (Figures 5.1–5.3) |
| `07_q3_1_states` | Q3 · States and territories (Figures 3.1, 3.3) |

If the workflow changes, re-take these. For the screenshots, save the workflow in KNIME (it redraws its picture,
`workflow.svg`, in the workflow folder). For the charts, open each chart node's view and use its download button.
