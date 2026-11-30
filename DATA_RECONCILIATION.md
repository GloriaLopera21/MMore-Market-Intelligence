# M&More Investments — Naples 34120 Data Reconciliation

**Status:** Complete for the requested reconciliation pass. This is a working data layer, not a website implementation. `REFERENCE FILES` was read only; no source evidence was edited.

## Outputs

All outputs are in the new [`data`](data) folder:

- [homes_30_reconciled.csv](data/homes_30_reconciled.csv) — all 30 audited transactions and transaction-level trace metadata.
- [development_6_reconciled.csv](data/development_6_reconciled.csv) — all six sites, source comparisons, proposal inputs, and unresolved fields.
- [annual_market_2022_2026.csv](data/annual_market_2022_2026.csv) — annual metrics recalculated from the reconciled transaction rows, including year-over-year and 2022–2026 changes.
- [cluster_analysis_reconciled.csv](data/cluster_analysis_reconciled.csv) — assignment rule, exact transaction membership, transaction/unique parcel counts, recalculated statistics, and source comparison.
- [proximity_analysis_reconciled.csv](data/proximity_analysis_reconciled.csv) — reported counts alongside independently recalculated screening counts and method.
- [source_register.csv](data/source_register.csv) — major source files, roles, locations, categories, and limits.
- [data_conflicts.csv](data/data_conflicts.csv) — material source conflicts, alternatives, working treatment, and status.

## Status vocabulary

- **Confirmed source value:** transcribed from the identified source; does not mean independently certified outside the project evidence.
- **Derived:** recalculated from stated source values using a documented calculation.
- **Approximate:** source explicitly limits precision, especially map coordinates and distance screening.
- **Proposed / assumption:** a design or economic input, not a closed transaction or confirmed future outcome.
- **Unresolved:** multiple source versions or definitions remain and no single value is selected.

## A. Audited transaction records

The 30 rows in `homes_30_reconciled.csv` follow `REFERENCE FILES/30 auditted house!!!.xlsx`, sheet **4000+ SQFT — 30**. The 30-row sale-wave CSV was used as a cross-check. The coordinate CSV supplies latitude, longitude, and Zillow URLs. The Google Earth KML corroborates the point set.

Each row includes the requested fields: address, parcel ID, sale date/year, sold price, living area, achieved $/SF, assessed land value, days on market, list price, sale-to-list ratio, latitude, longitude, Zillow URL, and repeat-sale group. Original list date, under-contract date, and closing date are also retained. Sale year is derived from the selected `SALE DATE`. The workbook’s `CLOSING DATE` is a separate source field; it has not been substituted for `SALE DATE`. Missing source values remain blank.

The `field_reconciliation_json` column stores, for each principal field, its original value, source file, source location, working value, reason, and status. Conflicting proposed-development fields are in `data_conflicts.csv`; no transaction value was silently overwritten. Source transaction values are retained at their supplied precision. The `achieved_usd_per_living_sf` source values agree with sale price divided by living area within rounding.

There are **30 transactions but 28 unique parcels/addresses** because two properties each have two sale observations. Both observations remain separate records and both contribute to annual transaction statistics, as they do in the source analyses.

### Repeat sales

| Repeat-sale group | Earlier transaction | Later transaction | Price change | Percent change | Elapsed | Annualized change* |
|---|---|---|---:|---:|---:|---:|
| 3581 1st Ave NW | 2024-03-14, $1,600,000 | 2025-05-23, $2,755,000 | +$1,155,000 | +72.19% | 1.191 years | +57.82% |
| 9214 Marble Stone Dr | 2022-05-27, $3,990,000 | 2026-05-28, $3,100,000 | -$890,000 | -22.31% | 4.003 years | -6.11% |

\*Annualized compound change calculated from the two observed sale prices and elapsed calendar days. These are repeat-sale observations, not a general appreciation rate. They may reflect property condition or other changes not quantified here. The later-row fields in the homes CSV hold the calculation inputs and results.

## B. Annual market metrics

All annual statistics below are recalculated from `homes_30_reconciled.csv`; the audited workbook’s sale date assigns year. The CSV contains sale count, average/median/minimum/maximum sale price, average/median living SF, average/median achieved $/SF, average/median assessed land value, year-over-year absolute/percent changes, and the 2022-to-2026 absolute/percent changes for each available metric.

| Year | Sales | Avg sale | Median sale | Min–max sale | Avg living SF | Median living SF | Avg $/SF | Median $/SF | Avg assessed land | Median assessed land |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 2022 | 6 | $2,717,861 | $2,888,600 | $1,100,000–$3,990,000 | 4,352.17 | 4,256.50 | $636.11 | $696.93 | $457,999 | $541,949 |
| 2023 | 4 | $2,787,500 | $2,925,000 | $1,300,000–$4,000,000 | 4,212.25 | 4,231.50 | $669.54 | $688.63 | $597,138 | $502,817 |
| 2024 | 4 | $2,431,250 | $2,437,500 | $1,600,000–$3,250,000 | 4,524.00 | 4,322.00 | $552.69 | $598.27 | $422,856 | $382,694 |
| 2025 | 6 | $2,341,667 | $2,225,000 | $1,695,000–$3,250,000 | 4,834.00 | 4,271.00 | $494.04 | $477.32 | $409,229 | $411,989 |
| 2026 | 10 | $2,841,000 | $2,950,000 | $1,500,000–$4,800,000 | 4,663.80 | 4,570.50 | $614.90 | $603.76 | $396,504 | $412,650 |

From 2022 to 2026, the derived average sale price rose **4.53%**, average achieved $/SF fell **3.33%**, average living area rose **7.16%**, and average assessed land value fell **13.43%**. From 2025 to 2026, average sale price rose **21.32%** and average achieved $/SF rose **24.46%**. These are mix-sensitive annual sample summaries, not repeat-sale appreciation measures. The 2026 period contains 10 of the 30 transactions.

### Whole-sample reference values

Recalculation across all 30 transaction rows gives average sale price **$2,654,739**, median sale price **$2,777,500**, average living area **4,556.67 SF**, median living area **4,320 SF**, average achieved price **$594.39/SF** (approximately $594), median achieved price **$583.13/SF** (approximately $583), average assessed land value **$441,613**, and median assessed land value **$440,098**. These statistics count transactions, so repeat-sale observations are included.
## C. Cluster assignment and membership

The primary transaction workbook has no property-level cluster field. Membership below is therefore a **derived address/community assignment**, made to reproduce the group definitions and totals in `34120_30_home_complete_math_graph_pack/30_home_complete_mathematical_analysis.xlsx`, sheet **Clusters**. Each sale transaction is assigned once; the two repeat-sale records remain separate. Exact dates, addresses, and parcel IDs are in the cluster CSV.

| Workbook cluster | Assignment rule and transaction membership | Transactions / unique parcels | Recalculated avg $/SF |
|---|---|---:|---:|
| Ravenna | Ravenna Ave: 3022 Ravenna Ave; 3054 Ravenna Ave | 2 / 2 | $976.28 |
| Marble Stone / Quarry | Marble Stone Dr plus Breakwater: 9214 Marble Stone Dr (2022 and 2026 transactions); 9238 Marble Stone Dr; 9067 Breakwater Dr | 4 / 3 | $868.84 |
| TwinEagles | TwinEagles Blvd: 12421, 12403, 12487, 12499, and 12409 TwinEagles Blvd | 5 / 5 | $646.85 |
| Eagle-area luxury | Golden Eagle, Bald Eagle, Talon, Peregrine, and Aerie addresses: 11406 Golden Eagle Ct; 11681 Bald Eagle Way; 11633 Talon Dr; 11507 Peregrine Ct; 11558 Aerie Ln | 5 / 5 | $607.45 |
| Hedgestone | Hedgestone Ct: 11888, 11907, and 11947 Hedgestone Ct | 3 / 3 | $557.85 |
| Other 34120 | All remaining records: 3710 27th Ave NE; 3410 3rd Ave NW; 526 Weber Blvd N; 3581 1st Ave NW (2024 and 2025 transactions); 835 11th St NW; 2283 Somerset Pl; 371 17th St NW; 866 12th St NE; 1388 Everglades Blvd N; 1633 Songbird Ct | 11 / 10 | $404.17 |

The recalculated memberships and means match the math workbook cluster totals. The narrative `FINAL MARKET FINDINGS.docx`, §5, instead reports Marble Stone as 3 sales at approximately $825/SF and Other 34120 as 12 sales at approximately $420/SF. Its narrower Marble Stone wording does not identify the exact narrower membership. The working cluster layer uses the workbook’s explicitly named **Marble Stone / Quarry** group and residual **Other 34120** group; the narrative discrepancy remains recorded in `data_conflicts.csv`.

## D. Six development parcels and development assumptions

Site names, parcel IDs, addresses, and points come from `6_development_parcels_coordinates.csv`; each point is labeled approximate, not a legal boundary. Proposed models/areas come from `DATA COLLECTION.xlsx`, sheet **M&MORE PROPOSED PROPERTIES!**. Economic inputs are from `PROPUESTA ECONÓMICA 11-10-2026-ENG.xlsx`, the matching site tabs. Architectural area values are from each plan PDF cover/area summary. The current architectural plans are design source material; the homes are not thereby confirmed as built or approved.

| Site / parcel | Workbook + economic proposal | Findings document | Architectural plan | Reconciliation |
|---|---|---|---|---|
| Blueberry / 37283520008 | Workbook/proposal: 4,226 SF living; 5,663 SF total construction. Proposal assumes $550/SF, $320,000 land, and $2,324,300 projected sales. | 4,227 SF living; approx. 5,665 SF under roof; $2,324,850 at $550/SF. | 4,227 SF total A/C living; 5,665 SF under roof. | Plan area is the working design value; proposal inputs stay distinct. Exit figures differ because proposal applies $550 to 4,226 SF while findings applies it to 4,227 SF. |
| Mangrove / 37597480009 | Workbook/proposal: 4,253 SF living; 5,812 SF construction. Proposal assumes $550/SF, $333,367.50 land, and $2,339,150 projected sales. | 4,331 SF living; approx. 5,813 SF under roof; $2,382,050 at $550/SF. | 4,331 SF total A/C living; 5,813 SF under roof. | Plan area is the working design value; proposal inputs stay distinct. Exit figures differ because proposal uses 4,253 SF while findings uses 4,331 SF. |
| Cypress / 37749080008 | Workbook/proposal: 5,984 SF living; 8,425 SF total construction. Proposal assumes $500/SF, $320,000 land, and $2,992,000 projected sales. | 6,008 SF living; approx. 7,951 SF under roof; $3,004,000 at $500/SF. | 6,008 SF total A/C living; area summary lists 8,173 SF total floor area excluding balcony/terrace, plus a 207 SF balcony and a 2,938 SF walkable roof terrace. | Plan living area is the working design value. **No reconciled under-roof value is selected**; the different area measures are preserved. The findings exit applies $500 to 6,008 SF; proposal uses 5,984 SF. |
| 16th St NE / 37448640008 | No model or area in the proposed-property workbook or economic proposal. | No proposed model/area established. | No inspected plan identified for this parcel. | Model, areas, assumptions, and plan status unresolved. |
| 20th Ave NE / 37747400004 | No model or area in the proposed-property workbook or economic proposal. | No proposed model/area established. | No inspected plan identified for this parcel. | Model, areas, assumptions, and plan status unresolved. This parcel is distinct from Cypress despite sharing a street name. |
| 145 Shady Hollow / 73310000044 | No model or area in the proposed-property workbook or economic proposal. | No proposed model/area established. | No inspected plan identified for this parcel. | Model, areas, assumptions, and plan status unresolved. |

The exit values above are **proposed/modelled values**, not observed sales or appraisals. Multiplying architectural plan living area by the findings document’s proposed rate yields $2,324,850 for Blueberry, $2,382,050 for Mangrove, and $3,004,000 for Cypress. The proposal workbook’s own values use different model areas and therefore yield different projected sales. Budget, land, sale-rate, gross-profit, and ROI fields in the economic workbook are assumptions/model outputs. They should not be represented as confirmed costs, market values, or returns.

Cypress area terms are not interchangeable: the plan’s 8,173 SF is labeled **total floor area excluding balcony / terrace**, while the economic proposal’s 8,425 SF is **total construction area** and the findings’ 7,951 SF is approximate under-roof area. The source material does not reconcile these definitions.

## E. Proximity screening

The findings document (§6) reports the counts below. I independently recalculated distances using Haversine great-circle miles between the supplied home and parcel points. With thresholds of distance `<= 1`, `<= 2`, and `<= 3` miles, all six count sets reproduce exactly.

| Site | Source-reported 1 / 2 / 3 mi | Coordinate-derived 1 / 2 / 3 mi | Status |
|---|---:|---:|---|
| Blueberry | 0 / 3 / 5 | 0 / 3 / 5 | Reproduced from approximate points |
| Mangrove | 0 / 6 / 18 | 0 / 6 / 18 | Reproduced from approximate points |
| Cypress | 1 / 2 / 3 | 1 / 2 / 3 | Reproduced from approximate points |
| 16th St NE | 0 / 3 / 3 | 0 / 3 / 3 | Reproduced from approximate points |
| 20th Ave NE | 1 / 2 / 10 | 1 / 2 / 10 | Reproduced from approximate points |
| 145 Shady Hollow | 0 / 8 / 13 | 0 / 8 / 13 | Reproduced from approximate points |

These counts are independently reproduced **screening estimates**, not survey-verified parcel distances. The inputs are approximate points, not parcel polygons. The CSV preserves source-reported and recalculated counts separately.

## F. Conflicts and working-value policy

Material conflicts are in `data_conflicts.csv`. In summary:

- For transaction facts, the audited workbook is the working source; sale date is not replaced by closing date. The two repeat-sale pairs are retained.
- For proposed living area, the architectural plan value is shown as the working design value for Blueberry, Mangrove, and Cypress, while workbook/proposal alternatives remain visible and marked unresolved as a version conflict.
- No single Cypress under-roof/construction measure is selected.
- For clusters, exact membership and averages follow the math workbook’s cluster groups. The narrative’s Marble Stone / Other 34120 counts remain a documented conflict.
- For proximity, both reported and coordinate-derived counts remain in the dataset even though they match; their approximate status remains explicit.
- For projected exit values, both findings-document and economic-proposal values remain separate. None is a confirmed market value.

## G. Confirmed, derived, proposed, and unresolved information

### Confirmed source data

The 30 audited transaction rows and their source fields; six parcel identifiers and addresses; source coordinates with their screening caveat; source-provided Zillow URLs; and the plan-sheet values as printed in the identified area summaries.

### Derived values

Sale year from the audited sale date; annual metrics and comparisons from all 30 transaction records; achieved $/SF validation; cluster membership/statistics under the declared grouping rule; the two repeat-sale changes; and coordinate-based proximity counts under the stated distance method.

### Proposed assumptions and modelled outputs

Named home models and areas for the three proposed houses; estimated construction/land budgets; exit assumptions of $550/SF for Blueberry and Mangrove and $500/SF for Cypress; projected sales, gross profits, and ROI in the economic proposal. These are proposal/model inputs, not confirmed facts.

### Unresolved

The conflicting proposed areas and resulting exit values; Cypress under-roof area definition; exact source membership behind the narrower narrative Marble Stone cluster; the absence of proposed models/areas for three sites; survey-grade coordinates and parcel boundaries; and any planning/permit/approval status not established in the inspected materials.

## H. Source register and evidence coverage

`source_register.csv` catalogs the principal audited workbook, coordinate sources, KML, market findings, mathematical and comparison workbooks/reports/exports, sale-wave files, parameter pack, three architectural plans, economic proposal, proximity map, and supporting images. It records whether a file provides source values, derived analysis, proposed assumptions, or material that remains unreviewed.

The source library contains additional individual graph images and supporting records. They remain untouched. The structured values above prioritize the audited transaction workbook and the relevant calculation/plan sources; the economic proposal and three WhatsApp images are registered, and the images are not treated as verified structured data.

## Reconciliation conclusion

1. **Fully confirmed from project sources:** all 30 transaction rows and their audited fields; the six site IDs/labels/addresses; the 36 approximate map points; the repeat-sale identities; and the three plan area summaries as transcribed.
2. **Derived mathematically:** annual summaries and changes, price-per-SF checks, cluster aggregates/membership under the explicit rule, repeat-sale changes, and independently recomputed proximity counts.
3. **Source-reported and reproduced with limitations:** proximity counts match the report when calculated from approximate points; they remain approximate screening estimates.
4. **Proposed/assumed:** three home models, design areas, cost/land assumptions, exit rates, projected sales, profit and ROI outputs.
5. **Unresolved:** conflicting proposal versus plan area versions, Cypress area definitions, exit-value differences, narrative cluster counts, and details for three sites without proposed models or plans.

No final website work has been started.

