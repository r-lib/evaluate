# Try, capturing stack on error

This is a variant of
[`tryCatch()`](https://rdrr.io/r/base/conditions.html) that also
captures the call stack if an error occurs.

## Usage

``` r
try_capture_stack(quoted_code, env)
```

## Arguments

- quoted_code:

  code to evaluate, in quoted form

- env:

  environment in which to execute code
