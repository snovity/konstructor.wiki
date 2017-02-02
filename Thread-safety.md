### With names

The following code will declare 3 constructors `create`, `recreate` and `build` no matter how the threads are executed.
```ruby
class SomeClass
  def create; end
  def recreate; end
  def build; end

  konstructor :create
  Thread.new { konstructor :recreate }
  Thread.new { konstructor :build }
end
```
`konstructor` keyword uses `MonitorMixin` from Ruby core library to synchronize declaration calls.

### Without names

When `konstructor` keyword is used without method names, its effect is local to the current fiber or thread. The following code will declare one constructor `create` even though method `not_a_constructor` is defined in another thread before method `create`.
```ruby
class SomeClass
  konstructor
  Thread.new { def not_a_constructor; end }.join

  def create
  end
end
```
`konstructor` uses fiber-local variables to implement this.