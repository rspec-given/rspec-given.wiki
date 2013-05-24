## <code>Given</code> VS <code>let</code>

The <code>Given</code> in RSpec/Given is inspired by RSpec's <code>let</code>.  In fact, it is nearly identical to <code>let</code> in implementation.  Both define a lazy method that can be referenced later in the test.

So, if you have <code>Given</code>, why would you ever use <code>let</code>?

There is a difference in intention.  <code>Given</code> says "Here is a named value that is needed for the setup of this specification."  Whatever value is specified in the Given clause, that is part of the preconditions of spec. 

Here's an example to highlight the difference:  In the Semantic Expressions example, the :reduce method returns two items, a new expression and a (possibly) new environment.  

```ruby
describe "Statements" do
  describe Assign do
    Given(:five) { Number.new(5) }
    Given(:stmt) { Assign.new(:x, five) }
    describe "#reduce" do
      When(:result) { stmt.reduce({}) }
      Then { result == [DoNothing.new, {x: five}] }
    end
  end
end
```

The result returned by reduce is structured value.  It's possible to assert equality on a structured result, but it is difficult to see the errors when they (inevitably) occur.

I like to break up the result from :reduce into parts, called :reduced_statement and :reduced_environment.  I could create these named values with <code>Given</code>, but they aren't really part of the setup for the spec, they are just conveniently named values used in the assertions.  Hence I will use <code>let</code> to specify them.

```ruby
  describe Assign do
    Given(:five) { Number.new(5) }
    Given(:stmt) { Assign.new(:x, five) }
    describe "#reduce" do
      When(:result) { stmt.reduce({}) }
      let(:reduced_statement)   { result[0].inspect }
      let(:reduced_environment) { result[1] }

      Then { reduced_statement == "«do-nothing»" }
      Then { reduced_environment ==  {x: five} }
    end
  end
```

## Summary

The key thing to remember is that if the named value is part of the setup for the specification, use <code>Given</code> to convey that meaning.  If the named value is merely for convenience, then <code>let</code> is fine.

***

Return to [[Semantic Expression Examples]]