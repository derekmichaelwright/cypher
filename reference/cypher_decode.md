# cypher_decode.

decode a secret message.

## Usage

``` r
cypher_decode(x)
```

## Arguments

- x:

  coded text

## Value

decoded message

## Examples

``` r
xx <- cypher_code("This is a secret coded message")
#> Error in loadNamespace(x): there is no package called ‘stringr’
xx
#> Error: object 'xx' not found
cypher_decode(xx)
#> Error: object 'xx' not found
```
