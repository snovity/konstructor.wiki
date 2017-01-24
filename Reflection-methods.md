You can check if certain instance method name has been declared as 
constructor or is a default constructor by running.
```ruby
Konstructor.is?(SomeClass, :initialize) # true
Konstructor.is?(SomeClass, :create) # true
Konstructor.is?(SomeClass, :recreate) # true
Konstructor.is?(SomeClass, :something_else) # false
``` 
 
It will return true even if constructor has been declared, 
but not been defined yet. Like:
```ruby
class SomeClass
  konstructor :create
end
```
Konstructor body may be supplied in subclasses.
