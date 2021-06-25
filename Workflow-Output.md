## Navigating the workflow output

The workflow will output all results to `results-rare-disease` by default or to the value specified with `--output_dir` when the workflow was run. We will refer to this as `$results`.

The final output is in `$results/$cohort.slivar.candidates.tsv`.
+ This file can be opened in excel or other spreadsheet application or used as text.
+ `$results/$cohort.jigv.html` contains the tsv in an html table. It is filterable and sortable and when a row is clicked,
   the alignments for each sample in the family for that variant will be loaded.

In short, copy `$results/$cohort.slivar.candidates.tsv`, `$results/$cohort.jigv.html` and `$results/jigv_plots` wherever needed to further analyze the data.

## Filtering the output

By default, all variants that meet the requested inheritance modes are reported. However, this can generate **many** candidates.
It is best to start with *impactful* and (then) *genic* variants which will give fewer candidate variants in coding regions.
To do this, limit the rows in `results/$cohort.slivar.candidates.tsv` to those with `impactful` in the `impactful` column or `genic` in the `genic` column.

## Viewing the igv.js/jigv plots
For each family, for each inheritance mode, an html file is created that contains all the alignment and variant data needed for igv.js to render. These plots are linked in the final column of `$results/$cohort.slivar.candidates.tsv` once these are on your local machine, you can edit that column so that it points, for example to `file:///home/brentp/Desktop/rare-disease-analysis/jigv_links/$html` by default it will contain the relative link `jigv_links/$html` which can be pasted into the browser. If anyone knows how to make this experience better (using only the spreadsheet/tsv), please open an issue.
