# Get complete AphiaRecord for an AphiaID

Get complete AphiaRecord for an AphiaID

## Usage

``` r
wm_record(id, ...)

wm_record_(id = NULL, name = NULL, ...)
```

## Arguments

- id:

  (numeric/integer) one or more AphiaIDs.

- ...:

  named curl options. see
  [`curl::curl_options`](https://rdrr.io/pkg/curl/man/curl_options.html)

- name:

  (character) taxonomic names for the deprecated `wm_record_`.

## Value

A tibble of WoRMS records. The deprecated `wm_record_` returns a named
list of results.

## Details

Each row describes the WoRMS record identified by `AphiaID`. The
`scientificname`, `authority`, `status` and classification columns
(`kingdom` through `genus`) describe that record.

For a synonym, `valid_AphiaID`, `valid_name` and `valid_authority`
identify the accepted name. Its classification can differ. To look up
the accepted classification, pass `valid_AphiaID` to `wm_record()`.

## Note

`wm_record()` accepts multiple IDs directly.

## Examples

``` r
if (FALSE) { # \dontrun{
wm_record(id = 105706)
wm_record(id = c(105706, 126436))
} # }
```
