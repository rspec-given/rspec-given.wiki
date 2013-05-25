# Ensuring that Reducible Expressions implement :reduce_expression

When reducing expressions and statements in Tom's Semantic Expressions, the :reduce method is used like this:

```ruby
  new_expression, new_environment = expression.reduce(environment)
```

Returning two items is awkward, and only statements really need to worry about returning anything other than the original environment (Assign statements return a modified environment).  

To simplify the implementation of pure expressions (that don't change the environment), I created a module that implemented a common reduce method:

```ruby
module ReducibleExpression
  def reducible?
    true
  end
  def reduce(environment)
    [reduce_expression(environment), environment]
  end
end

class Add < Struct.new(:left, :right)
  include ReducibleExpression
  def reduce_expression(environment)
    if left.reducible?
      Add.new(left.reduce_expression(environment), right)
    elsif right.reducible?
      Add.new(left, right.reduce_expression(environment))
    else
      Number.new(left.value + right.value)
    end
  end
end
```

A reducible expression does not need to directly implement the :reduce method (that's provided by the module), but it must also implement the :reduce_expression method.  Failure to implement :reduce_expression will cause other expressions to fail (e.g. the Add expression assumes its subexpressions provide a :reduce_expression).

Here's one way to insure that reducible expressions implement that method:

```ruby
describe "Expressions" do
  Invariant { expr.reducible?.implies expr.respond_to?(:reduce_expression) }

  describe Number do ... end
  describe Bool do ... end
  describe Variable do ... end
  describe Add do ... end
end
```

This invariant says that if an expression is reducible, then it must implement the :reduce_expression.  Unfortunately Ruby doesn't supply an :implies method, but I find it to be invaluable in these kinds of assertions.  You can find an implementation of implies on the [[Implies Implementation]] page.

Suppose I wanted to impose a "quality of implementation" constraint in my spec.  For example, if an expression is not reducible, then it should fail with an exception if reduce is called.  Here's how that might be done:

```ruby
describe "Expressions" do
  Invariant {
    (! expr.reducible?).implies {
      lambda { expr.reduce({}) }.should raise_error(/not reducible/i)
    }
  }
  ...
end
``` 

***

Return to [[Semantic Expression Examples]]