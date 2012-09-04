This is part of the RSpec/Given [[Tutorial]].

## Immediate Given

Let's continue with a more complex story. This one involves two characters, an attacker and a defender, and specifies how damage is calculated during an attack.

### Feature: Character Can Be Damaged

As an attacker I want to be able to damage my enemies so that they
will die and I will live

- If attack is successful, other character takes 1 point of damage when hit
- If a roll is a natural 20 then a critical hit is dealt and the damage is doubled
- when hit points are 0 or less, the character is dead

### The Givens

Let's start with two characters as our givens.

```ruby
describe "Character can be damaged" do
  Given(:attacker) { Character.new("Attacker") }
  Given(:defender) { Character.new("Defender") }
  When { attacker.attack(defender, 2) }
  Then { defender.hit_points.should == 5 }
end
```

We decided to use the method <code>attack</code> to invoke an attack.  We pass the defender to the attack as an argument along with dice roll.

--
Previous: [[Tutorial: Simple Spec]]<br/>
Next: [[Tutorial: Inherited When]]