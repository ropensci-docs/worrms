# Get records for one or more taxonomic names

Get records for one or more taxonomic names

## Usage

``` r
wm_records_names(name, marine_only = TRUE, ...)
```

## Arguments

- name:

  (character) one or more taxonomic names.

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
this is the plural version for
[`wm_records_name()`](https://docs.ropensci.org/worrms/reference/wm_records_name.md)

## Examples

``` r
if (FALSE) { # \dontrun{
wm_records_names(name = 'Leucophaeus scoresbii')
wm_records_names(name = c('Leucophaeus scoresbii', 'Coryphaena'))

# Compare the genus recorded for a synonym with its accepted genus.
synonym <- wm_records_names("Gadus aeglefinus")[[1]]
synonym$genus  # Gadus
accepted <- wm_record(synonym$valid_AphiaID)
accepted$genus  # Melanogrammus
} # }
```
