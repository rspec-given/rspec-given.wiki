# Robot Damage Example

This annotated example was taken from a programatic robots Kata.  This spec deals with the damage dealt to a robot when it gets hit with a bullet.

```ruby
01) require 'spec_helper'
02) require 'botlab/robot_runner'
03)
04) describe RobotRunner do
05)   Given(:runner) { RobotRunner.new }
06) 
07)   Invariant { runner.dead == (runner.energy == 0) }
08) 
09)   context "when hit" do
10)     Given!(:original_energy) { runner.energy }
11)     Given(:bullet) { flexmock(:on, Bullet) }
12)     Given { bullet.should_receive(energy: bullet_energy) }
13) 
14)     When(:result) { runner.hit(bullet) }
15) 
16)     Invariant { result.should == bullet_energy }
17)     Invariant { runner.energy.should == original_energy - bullet_energy }
18) 
19)     context "lightly" do
20)       Given(:bullet_energy) { 5 }
21)       Then { runner.should_not be_dead }
22)     end
23) 
24)     context "hard" do
25)       Given(:bullet_energy) { original_energy + 1}
26)       Then { runner.should be_dead }
27)     end
28)   end
29) end
```
