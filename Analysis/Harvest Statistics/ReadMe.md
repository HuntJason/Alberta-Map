## Harvest Statistics Data Extraction

Alberta hunter harvest statistics were extracted from annual PDF reports and normalized into a combined dataset.

### Dataset Columns

| Column | Description |
|---|---|
| `Species` | Species represented by the source harvest report. |
| `Year` | Harvest reporting year. |
| `WMU` | Wildlife Management Unit. Combined WMUs are preserved as reported in the source. |
| `Male` | Estimated male harvest. |
| `Female` | Estimated female harvest. |
| `Young` | Estimated young harvest. |
| `Harvest` | Published `Total` harvest value from the source report. |
| `SuccessRate` | Published estimated hunter success rate. |

## Extraction Rules

### Harvest

`Harvest` is taken directly from the published `Total` column.

The value is **not recalculated** as:

`Male + Female + Young`

In some reports, the component estimates do not sum exactly to the published total, potentially because of estimation or rounding. For example, a source row may report:

- Male: `15`
- Female: `11`
- Young: `1`
- Total: `28`

Although the components sum to `27`, the dataset records `Harvest = 28` because the published total is treated as authoritative.

Rows where:

`Male + Female + Young != Harvest`

may be flagged during QA, but the source value is not modified.

### Success Rate

`SuccessRate` preserves the estimated hunter success rate published in the source report.

Rules:

- A reported `0%` is retained as `0%`.
- A missing or unavailable success rate is left blank.
- Missing values are **not** converted to zero.
- Missing success rates are **not** calculated from harvest counts.
- Success rates are stored as numeric percentages in the final dataset.

Some 2025 reports display percentage values as whole numbers without a percent sign. For example:

`20`

under a column labelled:

`Est. hunter success (%)`

is normalized to:

`20%`

rather than being interpreted as a decimal proportion.

### Combined WMUs

When Alberta reports a harvest estimate for multiple WMUs together, the WMUs remain combined in a single record.

Examples include:

- `116/118/119`
- `116/118/119/624`
- `132/136/138`
- `151/152`
- `124/128/142/144/148/150`

These records are **not split into separate WMU rows**.

The harvest statistics represent the combined WMU grouping. Splitting the record and repeating the reported harvest for each WMU would incorrectly imply that the same harvest occurred independently in each WMU and could result in double- or triple-counting during aggregation.

Whitespace appearing within combined WMU identifiers in the source PDFs is removed. For example:

`116/118/119/ 624`

is normalized to:

`116/118/119/624`

This formatting normalization does not change the underlying grouping.

### Missing Values

The original extraction specification included a `Hunters` column. The source reports do not provide a corresponding hunter-count field suitable for extraction.

Instead, the dataset retains the available harvest components:

- `Male`
- `Female`
- `Young`

Missing values in the source are preserved as missing rather than inferred.

In particular, a blank `SuccessRate` is different from an explicitly reported `0%`.

### Zero Values

Explicitly reported zero values are retained.

For example, a source row reporting:

- Male: `0`
- Female: `0`
- Young: `0`
- Total: `0`
- Success Rate: `0%`

is a valid zero-harvest observation and is not treated as missing data.

### Provincial Totals

Provincial or report-wide total rows are excluded from the combined dataset.

The dataset contains WMU-level records only.

### Duplicate Source Files

Duplicate copies of source PDFs are excluded before extraction.

When duplicate reports are present, only one copy contributes records to the combined dataset. This prevents identical WMU records from being counted more than once.

## Data Quality Considerations

The primary extraction issues identified during processing were:

1. **Rounding or estimation differences** between `Male + Female + Young` and the published `Total`.
2. **Combined WMU identifiers** that must remain grouped to avoid overstating harvest.
3. **Inconsistent whitespace** within combined WMU identifiers.
4. **Changes in percentage formatting** between report years, particularly reports that omit the `%` symbol while still reporting percentages.
5. **Missing success rates**, which must remain distinct from explicitly reported zero success.
6. **Duplicate source PDFs**, which must be removed before combining records.

The guiding principle is to preserve the values published by Alberta while normalizing formatting sufficiently to create a consistent analytical dataset.

## QA Checks

The final dataset should be checked for:

- Duplicate `Species + Year + WMU` records.
- Unexpected blank values.
- `Male + Female + Young != Harvest`.
- `SuccessRate` values outside the expected `0%` to `100%` range.
- Combined WMUs containing whitespace.
- Provincial total rows accidentally included in WMU-level data.
- Duplicate source reports contributing identical records.

Differences identified by these checks should be reviewed against the source PDF rather than automatically corrected.


## Source Files

All harvest-report PDFs used in this dataset were originally obtained from the Government of Alberta Open Government publications catalogue:

**Original source:** [Government of Alberta Open Government - Hunter Harvest Publications](https://open.alberta.ca/publications?q=hunter+harvest&sort=score+desc)

The dataset was extracted from Alberta hunter harvest report PDFs covering the reporting years 2020 through 2025. The PDF files were downloaded from the source above and retained locally as the source material for the extraction.

The following source reports were included:

### 2020

- `aep-hunter-harvest-report-elk-2020.pdf`
- `aep-hunter-harvest-report-moose-2020.pdf`
- `aep-hunter-harvest-report-mule-deer-2020.pdf`
- `aep-hunter-harvest-report-white-tailed-deer-2020.pdf`

### 2021

- `aep-hunter-harvest-report-black-bear-2021.pdf`
- `aep-hunter-harvest-report-elk-2021.pdf`
- `aep-hunter-harvest-report-moose-2021.pdf`
- `aep-hunter-harvest-report-mule-deer-2021.pdf`

### 2022

- `fpt-hunter-harvest-report-black-bear-2022.pdf`
- `fpt-hunter-harvest-report-elk-2022.pdf`
- `fpt-hunter-harvest-report-moose-2022.pdf`
- `fpt-hunter-harvest-report-mule-deer-2022.pdf`
- `fpt-hunter-harvest-report-white-tailed-deer-2022.pdf`

### 2023

- `fp-hunter-harvest-report-black-bear-2023.pdf`
- `fp-hunter-harvest-report-elk-2023.pdf`
- `fp-hunter-harvest-report-moose-2023.pdf`
- `fp-hunter-harvest-report-mule-deer-2023.pdf`
- `fp-hunter-harvest-report-white-tailed-deer-2023.pdf`

### 2024

- `fp-hunter-harvest-report-black-bear-2024.pdf`
- `fp-hunter-harvest-report-elk-2024.pdf`
- `fp-hunter-harvest-report-moose-2024.pdf`
- `fp-hunter-harvest-report-mule-deer-2024.pdf`
- `fp-hunter-harvest-report-white-tailed-deer-2024.pdf`

### 2025

- `fp-hunter-harvest-report-black-bear-2025.pdf`
- `fp-hunter-harvest-report-moose-2025.pdf`
- `fp-hunter-harvest-report-mule-deer-2025.pdf`
- `fp-hunter-harvest-report-white-tailed-deer-2025.pdf`

### Duplicate Files

The uploaded source files contained two copies of the 2025 white-tailed deer report:

- `fp-hunter-harvest-report-white-tailed-deer-2025.pdf`
- `fp-hunter-harvest-report-white-tailed-deer-2025 (1).pdf`

The `(1)` copy was treated as a duplicate and excluded from the extraction.

### Source Coverage

Source coverage is not complete for every species in every reporting year.

In particular, the supplied files do not include:

- Black Bear for 2020
- White-tailed Deer for 2021
- Elk for 2025

The absence of records for these species/year combinations should therefore not be interpreted as zero harvest. They represent gaps in the supplied source reports.

