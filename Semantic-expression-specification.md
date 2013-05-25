# Full Semantic Expression Specification

This is the full specification that I've been playing with, captured in a moment of time.  The examples from the [[Semantic Expression Examples]] page are extracted (and simplified) from the following code.

```ruby
# -*- coding: utf-8 -*-

require 'rspec/given'
require 'semantics'

RSpec::Given.use_natural_assertions


# Helper classes and methods -------------------------------------------

class FalseClass
  def implies(consequent=false)
    true
  end
end

class NilClass
  def implies(consequent=false)
    true
  end
end

class Object
  def implies(consequent=false)
    if block_given?
      yield
    else
      consequent
    end
  end
end

def num(number)
  Number.new(number)
end


# Expressions ----------------------------------------------------------

describe "Expressions" do
  Given(:initial_env) { { y: num(100) } }

  Invariant { expr.inspect == "«#{expr}»" }
  Invariant {
    expr.reducible? == ! [Number, Bool].include?(expr.class)
  }
  Invariant { expr.reducible?.implies expr.respond_to?(:reduce_expression) }
  Invariant {
    (! expr.reducible?).implies {
      lambda { expr.reduce({}) }.should raise_error(/not reducible/i)
    }
  }

  describe Number do
    Given(:expr) { num(5) }
    Then { expr.to_s == "5" }
  end

  describe Bool do
    Given(:expr) { Bool.new(true) }
    Then { expr.to_s == "true" }
  end

  describe Variable do
    Given(:expr) { Variable.new(:x) }

    Then { expr.to_s == "x" }

    describe "#reduce" do
      Given(:initial_env) { { x: num(4) } }
      When(:result) { expr.reduce(initial_env) }
      let(:reduced_expression)  { result[0].inspect }
      let(:reduced_environment) { result[1] }

      Then { reduced_expression == "«4»" }
      Then { reduced_environment == initial_env }
    end
  end

  describe Add do
    Given(:expr) { Add.new(num(2), num(3)) }
    Then { expr.to_s == "2 + 3" }

    describe "#reduce" do
      Given(:reducible) { Add.new(num(1), num(2)) }
      When(:result) { expr.reduce(initial_env) }
      let(:reduced_expression)  { result[0].inspect }
      let(:reduced_environment) { result[1] }

      Invariant { reduced_environment == initial_env }

      context "where the nothing is reducible" do
        Given(:expr) { Add.new(num(2), num(3)) }
        Then { reduced_expression == "«5»" }
      end

      context "where the left is reducible" do
        Given(:expr) { Add.new(reducible, num(10)) }
        Then { reduced_expression == "«3 + 10»" }
      end

      context "where the right is reducible" do
        Given(:expr) { Add.new(num(10), reducible) }
        Then { reduced_expression == "«10 + 3»" }
      end
    end
  end

  describe Multiply do
    Given(:expr) { Multiply.new(num(2), num(3)) }
    Then { expr.to_s == "2 * 3" }

    describe "#reduce" do
      Given(:reducible) { Add.new(num(1), num(2)) }
      When(:result) { expr.reduce(initial_env) }
      let(:reduced_expression)  { result[0].inspect }
      let(:reduced_environment) { result[1] }

      Invariant { reduced_environment == initial_env }

      context "where the nothing is reducible" do
        Given(:expr) { Multiply.new(num(2), num(3)) }
        Then { reduced_expression == "«6»" }
      end

      context "where the left is reducible" do
        Given(:expr) { Multiply.new(reducible, num(10)) }
        Then { reduced_expression == "«3 * 10»" }
      end

      context "where the right is reducible" do
        Given(:expr) { Multiply.new(num(10), reducible) }
        Then { reduced_expression == "«10 * 3»" }
      end
    end
  end

  describe LessThan do
    Given(:expr) { LessThan.new(num(2), num(3)) }
    Then { expr.to_s == "2 < 3" }

    describe "#reduce" do
      Given(:reducible) { Add.new(num(1), num(2)) }
      When(:result) { expr.reduce(initial_env) }
      let(:reduced_expression)  { result[0].inspect }
      let(:reduced_environment) { result[1] }

      Invariant { reduced_environment == initial_env }

      context "where the result is true" do
        Given(:expr) { LessThan.new(num(2), num(3)) }
        Then { reduced_expression == "«true»" }
      end

      context "where the result is false" do
        Given(:expr) { LessThan.new(num(4), num(3)) }
        Then { reduced_expression == "«false»" }
      end

      context "where the left is reducible" do
        Given(:expr) { LessThan.new(reducible, num(10)) }
        Then { reduced_expression == "«3 < 10»" }
      end

      context "where the right is reducible" do
        Given(:expr) { LessThan.new(num(10), reducible) }
        Then { reduced_expression == "«10 < 3»" }
      end
    end
  end
end


# Statements -----------------------------------------------------------

describe "Statements" do
  Given(:initial_env) { { y: num(100) } }

  Invariant { stmt.inspect == "«#{stmt}»" }
  Invariant {
    stmt.reducible? == ! stmt.is_a?(DoNothing)
  }

  describe DoNothing do
    Given(:stmt) { DoNothing.new }

    Then { stmt.to_s == "do-nothing" }
    Then { stmt == DoNothing.new }
    Then { stmt != Variable.new(:x) }
  end

  describe Assign do
    Given(:stmt) { Assign.new(:x, num(5)) }

    Then { stmt.to_s == "x = 5" }

    describe "#reduce" do
      When(:result) { stmt.reduce(initial_env) }
      let(:reduced_statement)   { result[0].inspect }
      let(:reduced_environment) { result[1] }

      Then { reduced_statement == "«do-nothing»" }
      Then { reduced_environment ==  initial_env.merge(x: num(5)) }
    end
  end

  describe If do
    Given(:left)        { num(0) }
    Given(:right)       { num(1) }
    Given(:condition)   { LessThan.new(left, right) }
    Given(:consequence) { Assign.new(:x, num(0)) }
    Given(:alternative) { Assign.new(:x, num(1)) }
    Given(:stmt)        { If.new(condition, consequence, alternative) }

    Then { stmt.to_s == "if (0 < 1) { x = 0 } else { x = 1 }" }

    describe "#reduce" do
      When(:result) { stmt.reduce(initial_env) }
      let(:reduced_statement)   { result[0].inspect }
      let(:reduced_environment) { result[1] }

      Invariant { reduced_environment == initial_env }

      context "where condition is reducible" do
        Then { reduced_statement == "«if (true) { x = 0 } else { x = 1 }»" }
      end

      context "where condition is not reducible, but true" do
        Given(:condition) { Bool.new(true) }
        Then { reduced_statement == "«x = 0»" }
      end

      context "where condition is not reducible, but false" do
        Given(:condition) { Bool.new(false) }
        Then { reduced_statement == "«x = 1»" }
      end

      context "where condition is not reducible, but true" do
        Given(:condition) { Bool.new(true) }
        Then { reduced_statement == "«x = 0»" }
      end
    end
  end

  describe Sequence do
    Given(:first)  { Assign.new(:x, num(1)) }
    Given(:second) { Assign.new(:y, num(1)) }
    Given(:stmt)   { Sequence.new(first, second) }

    Then { stmt.to_s == "x = 1; y = 1" }

    describe "#reduce" do
      When(:result) { stmt.reduce(initial_env) }
      let(:reduced_statement)   { result[0].inspect }
      let(:reduced_environment) { result[1] }

      context "where first statement is reducible" do
        Then { reduced_statement == "«do-nothing; y = 1»" }
        Then { reduced_environment == initial_env.merge(x: num(1)) }
      end

      context "where first statement is not reducible" do
        Given(:first) { DoNothing.new }
        Then { reduced_statement == "«y = 1»" }
        Then { reduced_environment == initial_env }
      end
    end
  end

  describe While do
    Given(:xvar)      { Variable.new(:x) }
    Given(:condition) { LessThan.new(xvar, num(3)) }
    Given(:body)      { Assign.new(:x, Add.new(xvar, num(2))) }
    Given(:stmt)      { While.new(condition, body) }

    Then { stmt.to_s == "while (x < 3) { x = x + 2 }" }

    describe "#reduce" do
      When(:result) { stmt.reduce(initial_env) }
      let(:reduced_statement)   { result[0].inspect }
      let(:reduced_environment) { result[1] }

      Then {
        reduced_statement ==
          "«if (x < 3) { x = x + 2; while (x < 3) { x = x + 2 } } else { do-nothing }»"
      }
      Then { reduced_environment == initial_env }
    end
  end
end


# Virtual Machine ------------------------------------------------------

describe Machine do
  Given(:mul12) { Multiply.new(num(1), num(2)) }
  Given(:mul34) { Multiply.new(num(3), num(4)) }

  Given(:initial_env) { {} }

  describe "#reduce" do
    let(:steps) { [] }
    let(:envs)  { [] }
    Given(:mach) {
      Machine.new(expression, initial_env) do |exp, env|
        steps << exp.inspect
        envs  << env
      end
    }
    When(:result) { mach.run }

    context "where we add and multiply" do
      Given(:expression) { Add.new(mul12, mul34) }
      Then { result.inspect == "«14»" }
      Then {
        steps == [
          "«1 * 2 + 3 * 4»",
          "«2 + 3 * 4»",
          "«2 + 12»",
          "«14»"
        ]
      }
      Then { envs.all? { |env| env == {} } }
    end

    context "where we compare" do
      Given(:expression) { LessThan.new(num(2), mul34) }
      Then { result.inspect == "«true»" }
      Then {
        steps == [
          "«2 < 3 * 4»",
          "«2 < 12»",
          "«true»"
        ]
      }
      Then { envs.all? { |env| env == {} } }
    end

    context "where we assign" do
      Given(:expression) { Assign.new(:x, mul34) }
      Then { result.inspect == "«do-nothing»" }
      Then {
        steps == [
          "«x = 3 * 4»",
          "«x = 12»",
          "«do-nothing»"
        ]
      }
      Then { envs == [{}, {}, {x: num(12)}] }
    end

    context "where we loop" do
      Given(:varx)        { Variable.new(:x) }
      Given(:condition)   { LessThan.new(varx, num(5)) }
      Given(:body)        { Assign.new(:x, Add.new(varx, num(2))) }
      Given(:expression)  { While.new(condition, body) }
      Given(:initial_env) { { x: num(4) } }

      Then { result.inspect == "«do-nothing»" }
      Then {
        steps == [
          "«while (x < 5) { x = x + 2 }»",
          "«if (x < 5) { x = x + 2; while (x < 5) { x = x + 2 } } else { do-nothing }»",
          "«if (4 < 5) { x = x + 2; while (x < 5) { x = x + 2 } } else { do-nothing }»",
          "«if (true) { x = x + 2; while (x < 5) { x = x + 2 } } else { do-nothing }»",
          "«x = x + 2; while (x < 5) { x = x + 2 }»",
          "«x = 4 + 2; while (x < 5) { x = x + 2 }»",
          "«x = 6; while (x < 5) { x = x + 2 }»",
          "«do-nothing; while (x < 5) { x = x + 2 }»",
          "«while (x < 5) { x = x + 2 }»",
          "«if (x < 5) { x = x + 2; while (x < 5) { x = x + 2 } } else { do-nothing }»",
          "«if (6 < 5) { x = x + 2; while (x < 5) { x = x + 2 } } else { do-nothing }»",
          "«if (false) { x = x + 2; while (x < 5) { x = x + 2 } } else { do-nothing }»",
          "«do-nothing»",
        ]
      }
      Then { envs.all? { |env| env == { x: num(4) } || env == { x: num(6) } } }
    end
  end
end
```