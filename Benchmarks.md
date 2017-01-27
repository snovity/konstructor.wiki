This compares:
* defining 5 empty methods via `def`
* adding 5 properties via `attr_accessor` 
* declaring 5 empty constructors in various ways

For MRI Ruby 2.3.1

```
                                     user     system      total        real
def:                             0.030000   0.000000   0.030000 (  0.035145)
attr_accessor:                   0.130000   0.010000   0.140000 (  0.126035)
konstructor after:               0.260000   0.000000   0.260000 (  0.261737)
konstructor before:              0.330000   0.000000   0.330000 (  0.332395)
konstructor nameless:            0.340000   0.000000   0.340000 (  0.343861)
```

For MRI Ruby 1.9.3
```
                                     user     system      total        real
def:                             0.060000   0.000000   0.060000 (  0.060832)
attr_accessor:                   0.110000   0.000000   0.110000 (  0.114363)
konstructor after:               0.390000   0.010000   0.400000 (  0.390365)
konstructor before:              0.500000   0.000000   0.500000 (  0.503892)
konstructor nameless:            0.490000   0.000000   0.490000 (  0.481627)
```

For JRuby 2.2.3
```
                                     user     system      total        real
def:                             0.520000   0.000000   0.520000 (  0.125628)
attr_accessor:                   0.840000   0.040000   0.880000 (  0.214842)
konstructor after:               2.240000   0.060000   2.300000 (  0.679289)
konstructor before:              0.730000   0.000000   0.730000 (  0.443381)
konstructor nameless:            0.780000   0.010000   0.790000 (  0.432723)
```

See task `:benchmark` in [Rakefile](https://github.com/snovity/konstructor/blob/master/Rakefile) for full benchmark source.