The following code will declare 3 constructors `create`, `recreate` and `build` no matter how the threads are executed.
```ruby
  class SomeClass
    konstructor :create
    Thread.new { konstructor :recreate }
    Thread.new { konstructor :build }
  end
```
`konstructor` keyword uses `MonitorMixin` from Ruby core library to synchronize declaration calls, it works for both CRuby and JRuby.