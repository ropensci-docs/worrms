# Get AphiaRecords for a given taxonRankID

Get AphiaRecords for a given taxonRankID

## Usage

``` r
wm_records_rank(rank_id, id = NULL, offset = 1, ...)
```

## Arguments

- rank_id:

  (numeric/integer) a rank id

- id:

  (numeric/integer) an optional AphiaID to restrict the results to a
  parent taxon.

- offset:

  (integer) one-based position of the first record to return. After a
  full page of 50 records, use `offset = 51` to start the next page.

- ...:

  named curl options. see
  [`curl::curl_options`](https://rdrr.io/pkg/curl/man/curl_options.html)

## Value

A tibble of WoRMS records.

## Details

Each row describes the WoRMS record identified by `AphiaID`. The
`scientificname`, `authority`, `status` and classification columns
(`kingdom` through `genus`) describe that record.

For a synonym, `valid_AphiaID`, `valid_name` and `valid_authority`
identify the accepted name. Its classification can differ. To look up
the accepted classification, pass `valid_AphiaID` to
[`wm_record()`](https://docs.ropensci.org/worrms/reference/wm_record.md).

## Examples

``` r
if (FALSE) { # \dontrun{
wm_records_rank(rank_id = 220, id = 14260)
wm_records_rank(rank_id = 220, id = 14260, offset = 51)
} # }
```
