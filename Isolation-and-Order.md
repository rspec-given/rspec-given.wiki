### Order of Clause Summary

Keep these in mind when reading specs:

- Non-lazy Given clauses (i.e. Given! or Given without a variable name) are run first, from the outer blocks to the inner blocks.
- Lazy Given clauses run the first time they are referenced.  This could be before, during, or after the When clause.
- Givens with variable names will override definitions of the same variable in outer scopes. For any Then clause, the innermost definition of the Given (for that Then) will be the one in effect.
- When clauses are always run, from the outer scope to the inner scope containing the Then clause. When clauses in outer scopes are inherited by inner scopes.
