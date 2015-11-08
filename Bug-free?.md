# Bug-free?

discussion

skipUses silences legitimate warnings

what it means for clients of our code

## Summary

It might be interesting to look at some figures of our little project.

*   1600 <abbr title="source lines of code">SLOC</abbr> (3200 <abbr
    title="lines of code">LOC</abbr>) analysed
*   188 lines of
    [churn](https://github.com/glts/safer-spring-petclinic/compare/initial...master)
    in 18 commits
*   47 `@Nullable` annotations
*   9 bugs fixed, that is `NullPointerException`s averted
*   6 assertions added
*   6 warning suppressed in code

Of the 47 `@Nullable` annotations that we introduced only two were outside of
the mutable entity classes.

outlook, end, link to references
