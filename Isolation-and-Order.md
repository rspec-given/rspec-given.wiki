# Order of Clause Execution

Keep these in mind when reading specs:

For each Then clause in the spec:

- Non-lazy Given clauses (i.e. Given! or Given without a variable name) are run first, from the outermost blocks to the innermost blocks.
- Lazy Given clauses run the first time they are referenced.  This could be before, during, or after the When clause.
- Givens with variable names will override definitions of Givens with the same variable name in outer scopes. For any Then clause, only the innermost definition of the Given (for that particular Then clause) will be the one in effect.
- When clauses (if any) are run after all the non-lazy Givens, from the outer scope to the inner scope containing the Then clause. When clauses in outer scopes are inherited by inner scopes.
- Any Invariant clause in the scope of the current Then clause will be run before the Then clause.

## Pre-2.0 Notes

There are a couple of differences in clause execution order in RSpec/Given prior to version 2.0.

- There is a bug in RSpec/Given prior to version 2.0 where nested non-lazy Givens were not run before the When clause. That meant you had to be careful when using non-lazy Given clauses and inherited When clauses.
- Invariants were not supported prior to version 2.0
