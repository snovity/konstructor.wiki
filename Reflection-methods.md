You can check if certain method name has been declared as 
a constructor by running.
```ruby
Konstructor.declared?(SomeClass, :create) # true
Konstructor.declared?(SomeClass, :recreate) # true
Konstructor.declared?(SomeClass, :something_else) # false
``` 
 
It will return true even if constructor was declared, 
but has not been defined yet. Like:
```ruby
class SomeClass
  konstructor :create
end
```
In this case constructor body may be supplied in class reopenings or subclasses.
