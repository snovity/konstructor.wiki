This compares defining 5 empty methods on a class with simple `def`, `attr_accessor` and declaring and defining 5 constructors.

```
                                     user     system      total        real
def:                             0.030000   0.000000   0.030000 (  0.037251)
attr_accessor:                   0.150000   0.000000   0.150000 (  0.146706)
konstructor after:               0.310000   0.000000   0.310000 (  0.310596)
konstructor before:              0.400000   0.000000   0.400000 (  0.405067)
konstructor nameless:            0.410000   0.000000   0.410000 (  0.412623)
```

Ruby version: `ruby 2.3.0p0 (2015-12-25 revision 53290) [x86_64-linux]`