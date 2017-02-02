Although having `konstructor` keyword in all classes doesn't create conflicts and has zero performance penalty, sometimes it makes sense to include it manually. 

First, add the following require option in Gemfile
```ruby
gem 'konstructor', require: 'konstructor/no_core_ext'
```
and then
```ruby
class SomeClass
  include Konstructor # without this there would be no konstructor keyword
  
  konstructor
  def create
  end
end
```
Gem authors should always manually include Konstructor by doing the following require
```ruby
require 'konstructor/no_core_ext' 
```
This way `konstructor` keyword isn't pushed on those who don't want
to use it.