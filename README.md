# Business Operations Intelligence 360 — Power BI

An operations command center in Power BI for a Tunisian company (synthetic data, amounts in TND, year 2026). It covers sales, people, projects, tasks, finance and customers.

The whole report is **one page holding one TypeScript custom visual**:
- a sidebar switches between 8 views;
- each view keeps its own filters;
- an *Action Center* lets users create, edit and delete actions, saved inside the report.

![Overview](docs/img/overview.png)

## Highlights

- **Data preparation.**
  - Ten CSV tables, profiled and cleaned in Power Query; the M code is in `powerquery/`.
  - The data-quality findings are documented in `docs/01_data_quality_report.md`.
- **Semantic model.**
  - A star schema with a marked date table and single-direction relationships (`docs/02_data_model.md`).
  - 80+ DAX measures (`dax/measures.dax`, documented in `docs/03_measures.md`).
- **One-visual design.** A dark and gold "command center" visual (`visuals/boi360Page`). Each view is drawn inside it: KPI panels, charts, tables, drill-through and what-if, with no native slicers or charts.
- **Action Center (CRUD).** Create, edit and delete operational actions. Changes are stored in the report's visual settings, so they persist after saving the `.pbix` without any backend (`docs/05_action_center_crud.md`).
- **Verified numbers.** `tools/test-metrics.ps1` compares the visual's TypeScript calculations with the DAX measures on the live model: 108/108 match. The acceptance checklist is in `docs/06_test_checklist.md`.

## Views

| | | | |
|---|---|---|---|
| ![](docs/img/overview.png) Overview | ![](docs/img/sales.png) Sales | ![](docs/img/people.png) People | ![](docs/img/projects.png) Projects |
| ![](docs/img/tasks.png) Tasks | ![](docs/img/finance.png) Finance | ![](docs/img/customers.png) Customers | ![](docs/img/actions.png) Action Center |

**Reference values (2026):**

| Measure | Value |
|---|---|
| Revenue | 2,626,958.24 TND |
| Profit | 971,081.16 TND |
| Approved expenses | 215,363.87 TND, against a budget of 1,755,000 TND |
| Target achievement | 96.15 % |

## Repository layout

| Path | Contents |
|---|---|
| `data/` | The 10 source CSV tables (also in `Business_Operations_Intelligence_360.xlsx`) |
| `DATA_DICTIONARY.md` | Table schemas, relationships and caveats |
| `profiling/` | Data profiling outputs |
| `powerquery/` | Power Query (M) code for each table |
| `dax/measures.dax` | All DAX measures |
| `BOI360.pbip`, `BOI360.SemanticModel/`, `BOI360.Report/` | Power BI project (PBIP): the model as TMDL, the report as PBIR JSON |
| `BOI360.pbix` | Single-file report with data |
| `visuals/` | The TypeScript custom visual |
| `tools/` | PowerShell build scripts (model, visual, report) and the metric tests |
| `docs/` | Phase-by-phase documentation, with screenshots |

## Run it

- **Quickest:** open `BOI360.pbix` in Power BI Desktop.
- **From source:** open `BOI360.pbip`, point the data-folder parameter to `data/`, and refresh. Rebuild with the scripts in `tools/` (`build-pbip.ps1`, `build-visual.ps1`, `build-report.ps1`).

## Tech stack

Power BI (PBIP, TMDL, PBIR), DAX, Power Query (M), TypeScript (Power BI Visuals API), PowerShell.
