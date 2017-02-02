You can check if certain instance method name has been declared as 
a constructor by running.
```ruby
Konstructor.declared?(SomeClass, :create) # true
Konstructor.declared?(SomeClass, :recreate) # true
Konstructor.declared?(SomeClass, :something_else) # false
``` 
 
It will return true even if constructor has been declared, 
but not been defined yet. Like:
```ruby
class SomeClass
  konstructor :create
end
```
Konstructor body may be supplied in subclasses.
