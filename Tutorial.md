# RSpec/Given Tutorial

Let's work through an example of using RSpec/Given in a more or less real example.  We will use examples from the [EverCreft-Kata project](https://github.com/walterg2/EverCraft-Kata) by Guy Royse (@guyroyse) and George Walters II (@walterg2).

## Character Names

The first requirement is simply that the character has a name that can be get and set.

<pre lang='ruby'>
require 'rspec_helper'

describe "Character has name" do
  Given(:guy) { Character.new("George") }
  Then { guy.name.should == "George" }
end
</pre>

This is the simplest possible spec with a single Given clause and a single Then clause. The Given clause specifies that "guy" will refer to an object created by the <code>Character.new</code> call.  The Then clause specifies that the "guy" object has a name method that returns "George".

