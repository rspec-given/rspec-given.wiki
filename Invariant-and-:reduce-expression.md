# Ensuring that Reducible Expressions implement :reduce_expression

When reducing expressions and statements in Tom's Semantic Expressions, the :reduce method is used like this:

```ruby
  new_expression, new_environment = expression.reduce(environment)
```

Now, in this scheme only statements (e.g. the Assign statement) can change or modify the environment.  True expressions (e.g. Numbers, Variables, Add, Multiply) only return new expressions and _never_ change the environment.  I call these expressions that leave the environment unchanged ReducibleExpressions and I created a module that implemented a common reduce method:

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

A reducible expression must not only implement the :reduce method, it must also implement the :reduce_expression method (so that reducing an Add expression won't fail mysteriously).

Here's one way to capture that requirement in an invariant:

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