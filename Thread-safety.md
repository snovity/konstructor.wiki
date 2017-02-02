`konstructor` keyword uses `MonitorMixin` from Ruby core library to synchronize declaration calls. The following declarations will declare 3 constructors `create`, `recreate` and `build` no matter how thread concurrency is handled (in both CRuby or JRuby).
```ruby
  class SomeClass
    konstructor :create
    Thread.new { konstructor :recreate }
    Thread.new { konstructor :build }
  end
```