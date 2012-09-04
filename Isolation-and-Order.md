### Order of Clause Summary

Keep these in mind when reading specs:

For each Then clause in the spec:

- Non-lazy Given clauses (i.e. Given! or Given without a variable name) are run first, from the outermost blocks to the innermost blocks.
- Lazy Given clauses run the first time they are referenced.  This could be before, during, or after the When clause.
- Givens with variable names will override definitions of Givens with the same variable name in outer scopes. For any Then clause, only the innermost definition of the Given (for that particular Then clause) will be the one in effect.
- When clauses (if any) are run after all the non-lazy Givens, from the outer scope to the inner scope containing the Then clause. When clauses in outer scopes are inherited by inner scopes.
