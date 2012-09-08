# 


```ruby

require 'spec_helper'
require 'botlab/robot_runner'

describe RobotRunner do
  class SampleRobot
    include Robot
  end

  Given(:side) { 800 }
  Given(:battlefield) { Battlefield.new(side, side, 1000, 123) }
  Given(:robot) { SampleRobot.new }
  Given(:runner) { RobotRunner.new(robot, battlefield) }

  Invariant { runner.dead == (runner.energy == 0) }

  describe "Initial Conditions" do
    Then { runner.gun_heat.should == 3 }
    Then { runner.energy.should == 100 }
  end

  context "when hit" do
    Given!(:original_energy) { runner.energy }
    Given(:bullet) { flexmock(:on, Bullet) }
    Given { bullet.should_receive(energy: bullet_energy) }

    When(:result) { runner.hit(bullet) }

    Invariant { result.should == bullet_energy }
    Invariant { runner.energy.should == original_energy - bullet_energy }

    context "lightly" do
      Given(:bullet_energy) { 5 }
      Then { runner.should_not be_dead }
    end

    context "hard" do
      Given(:bullet_energy) { original_energy + 1}
      Then { runner.should be_dead }
    end
  end

end
```
