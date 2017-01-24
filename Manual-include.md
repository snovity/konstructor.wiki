Although having `konstructor` keyword in all classes doesn't create conflicts or introduce performance issues, sometimes it makes sense to include it manually. First, add following require option in Gemfile

```ruby
gem 'konstructor', require: 'konstructor/no_core_ext'
```
and then
```ruby
class SomeClass
  include Konstructor
  # ...
end
```
Gem authors should always manually include Konstructor, i.e. do
inside gem:
```ruby
require 'konstructor/no_core_ext' 
```
This way Konstructor isn't pushed on those who don't want
to use it.