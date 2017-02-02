This compares:
* defining 5 empty methods via `def`
* adding 5 properties via `attr_accessor` 
* declaring 5 empty constructors in various ways

CRuby 2.3.1

```
                                     user     system      total        real
def:                             0.030000   0.000000   0.030000 (  0.035145)
attr_accessor:                   0.130000   0.010000   0.140000 (  0.126035)
konstructor after:               0.260000   0.000000   0.260000 (  0.261737)
konstructor before:              0.330000   0.000000   0.330000 (  0.332395)
konstructor nameless:            0.340000   0.000000   0.340000 (  0.343861)
```

CRuby 1.9.3
```
                                     user     system      total        real
def:                             0.050000   0.000000   0.050000 (  0.054134)
attr_accessor:                   0.130000   0.000000   0.130000 (  0.126545)
konstructor after:               0.490000   0.000000   0.490000 (  0.482509)
konstructor before:              0.780000   0.000000   0.780000 (  0.786371)
konstructor nameless:            0.840000   0.000000   0.840000 (  0.844815)
```

JRuby 2.2.3
```
                                     user     system      total        real
def:                             0.620000   0.000000   0.620000 (  0.152604)
attr_accessor:                   0.870000   0.000000   0.870000 (  0.206049)
konstructor after:               3.200000   0.040000   3.240000 (  0.807456)
konstructor before:              1.140000   0.060000   1.200000 (  0.652955)
konstructor nameless:            0.970000   0.010000   0.980000 (  0.713978)
```

See task `:benchmark` in [Rakefile](https://github.com/snovity/konstructor/blob/master/Rakefile) for full benchmark source.