This compares:
* defining 5 empty methods via `def`
* adding 5 properties via `attr_accessor` 
* declaring 5 empty constructors in various ways

```
                                     user     system      total        real
def:                             0.030000   0.000000   0.030000 (  0.033579)
attr_accessor:                   0.140000   0.000000   0.140000 (  0.136923)
konstructor after:               0.250000   0.000000   0.250000 (  0.259031)
konstructor before:              0.340000   0.000000   0.340000 (  0.337604)
konstructor nameless:            0.340000   0.000000   0.340000 (  0.342662)
```

The output was generated with `ruby 2.3.0p0`. See task `:benchmark` in [Rakefile](https://github.com/snovity/konstructor/blob/master/Rakefile) for full benchmark source.