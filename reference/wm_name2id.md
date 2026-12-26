# Get AphiaID from a taxonomic name

Get AphiaID from a taxonomic name

## Usage

``` r
wm_name2id(name, marine_only = FALSE, ...)

wm_name2id_(name, marine_only = FALSE, ...)
```

## Arguments

- name:

  (character) a taxonomic name, required. For `wm_name2id` must be
  `length(name) == 1`, but for `wm_name2id_` can be `length(name) >= 1`

- marine_only:

  (logical) restrict results to marine taxa. The default `FALSE`
  includes non-marine taxa registered in WoRMS.

- ...:

  named curl options. see
  [`curl::curl_options`](https://rdrr.io/pkg/curl/man/curl_options.html)

## Value

An integer that is the AphiaID. When using underscore method, a list,
named by the input names

## Details

If several records match a name, `wm_name2id()` raises an error.
`wm_name2id_()` warns and skips that name. Use
[`wm_records_name()`](https://docs.ropensci.org/worrms/reference/wm_records_name.md)
to inspect the matches.

## Singular vs. plural

Of the two sister functions, the one without the underscore is the
original function that wraps the relavant WoRMS API method - and only
accepts one thing (i.e., name or AphiaID) per request.

The sister function with the underscore at the end is the plural
version, accepting more than one input. Internally this function loops
over the non-underscore method, and labels output (whether it's a list
or data.frame rows) with the input names or IDs so that you can easily
parse output by your inputs.

## Examples

``` r
if (FALSE) { # \dontrun{
wm_name2id(name = "Rhincodon", marine_only = TRUE)
wm_name2id(name = "Crex crex")
wm_name2id_(name = c("Rhincodon", "Gadus morhua"))
} # }
```
