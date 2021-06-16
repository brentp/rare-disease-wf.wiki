## Navigating the workflow output

The workflow will output all results to `results-rare-disease` by default or to the value specified with `--output_dir` when the workflow was run. We will refer to this as `$results`.

The final output is in `$results/$cohort.slivar.candidates.tsv`.
+ This file can be opened in excel or other spreadsheet application or used as text.
+ The final column in this sheet is `jigv_links` which contains a relative link to the trio so that it's quick to view the alignments and region for candidate variants. These links are to the files in `$results/jigv_links/*.html`

In short, copy `$results/$cohort.slivar.candidates.tsv` and `$results/jigv_links` wherever needed to further analyze the data.

## Filtering the output

By default, all variants that meet the requested inheritance modes are reported. However, this can generate **many** candidates.
It is best to start with *impactful* and (then) *genic* variants which will give fewer candidate variants in coding regions.
To do this, limit the rows in `results/$cohort.slivar.candidates.tsv` to those with `impactful` in the `impactful` column or `genic` in the `genic` column.

