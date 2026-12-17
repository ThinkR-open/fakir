# Changelog

## fakir 1.1.0

- Replace defunct
  [`purrr::rerun()`](https://purrr.tidyverse.org/reference/rerun.html)
  with [`purrr::map()`](https://purrr.tidyverse.org/reference/map.html),
  fixing CRAN check errors with recent versions of purrr.
- Fix “Lost braces” Rd NOTE in `fra_sf` documentation.
- fix: fixing issue with locals in fake_ticket_client
  ([\#9](https://github.com/Thinkr-open/fakir/issues/9))

## fakir 0.2.0

- New fake dataset with `fake_sondage_answers`: answers to
  location-transport habits.
