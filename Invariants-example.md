# Small Step Semantics

I'm working through Tom Stuart's book[_Understanding Computation_](http://www.amazon.com/Understanding-Computation-ebook/dp/B00CT3C4IM/ref=sr_1_1).  In the chapter on semantics, he uses expression trees to illustrate the different ways of specifying semantics.

Here are a few some examples of Number and Variable expressions:

```ruby
number = Number.new(5)  
number.to_s             # => "5"
number.inspect          # => "«5»"

var = Variable.new(:x)
var.to_s                # => "x"
var.inspect             # => "«x»"
```

Each expression returns a text representation of itself using the :to_s method.  Also, the inspect method returns the same string, but with the «guillemets» surrounding the text.  This makes it easy to visually identify the results as Expressions and not regular Ruby objects.

Here is a short specification for :to_s and :inspect on various Expression types.

```ruby
describe "Expressions" do
  describe Number do
    Given(:expr) { Number.new(5) }
    Then { expr.to_s == "5" }
    Then { expr.inspect == "«5»" }
  end

  describe Bool do
    Given(:expr) { Bool.new(true) }
    Then { expr.to_s == "true" }
    Then { expr.inspect == "«true»" }
  end

  describe Variable do
    Given(:expr) { Variable.new(:x) }
    Then { expr.to_s == "x" }
    Then { expr.to_s == "«x»" }
  end
end
```