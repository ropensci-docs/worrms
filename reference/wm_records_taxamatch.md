# Get records for one or more taxonomic name(s) using the TAXAMATCH fuzzy matching algorithm

Get records for one or more taxonomic name(s) using the TAXAMATCH fuzzy
matching algorithm

## Usage

``` r
wm_records_taxamatch(name, marine_only = TRUE, ...)
```

## Arguments

- name:

  (character) taxon name. required.

- marine_only:

  (logical) marine only or not. default: `TRUE`

- ...:

  named curl options. see
  [`curl::curl_options`](https://rdrr.io/pkg/curl/man/curl_options.html)

## Value

A list of tibbles, one per input name.

## Details

Each row describes the WoRMS record identified by `AphiaID`. The
`scientificname`, `authority`, `status` and classification columns
(`kingdom` through `genus`) describe that record.

For a synonym, `valid_AphiaID`, `valid_name` and `valid_authority`
identify the accepted name. Its classification can differ. To look up
the accepted classification, pass `valid_AphiaID` to
[`wm_record()`](https://docs.ropensci.org/worrms/reference/wm_record.md).

## Note

there is no underscore method like other functions in this package as
this function already accepts many names

## Examples

``` r
if (FALSE) { # \dontrun{
wm_records_taxamatch(name = 'Leucophaeus')
wm_records_taxamatch(name = c('Leucophaeus', 'Coryphaena'))
} # }
```
