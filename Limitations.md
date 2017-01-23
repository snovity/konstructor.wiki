## Reserved names

Using reserved method names `new` and `initialize` for additional 
constructor declaration will raise an error:
```ruby
  konstructor
  def initialize # raises Konstructor::ReservedNameError
  end
```
or
```ruby
  konstructor
  def new # raises Konstructor::ReservedNameError
  end
```

## Marking inherited method as konctructor

Methods inherited from superclasses can't become konstructors in 
subclasses. To achieve the effect, define a new method, 
mark it as konstructor and call the inherited one. 

