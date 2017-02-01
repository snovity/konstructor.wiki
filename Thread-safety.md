`konstructor` keyword uses Ruby STD library `MonitorMixin` to synchronize declaration calls. The following will create three constructors `create`, `recreate` and `build` no matter how thread execution is scheduled. 
```ruby
  class SomeClass
    konstructor :create
    Thread.new { konstructor :recreate }
    Thread.new { konstructor :build }
  end
```