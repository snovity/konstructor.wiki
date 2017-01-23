If you wish to manually `include Konstructor` in class only when you
use `konstructor` keyword, do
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
inside gems:
```ruby
require 'konstructor/no_core_ext' 
```
This way Konstructor isn't pushed on those who don't want
to use it.