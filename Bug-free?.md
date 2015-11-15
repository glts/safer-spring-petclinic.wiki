# Bug-free?

The job is done, we are bug-free – or are we? Before we discuss this question
let us look at our achievements in numbers.

## Some stats

Here are some key figures about our little project.

*   1600 <abbr title="source lines of code">SLOC</abbr> (3200 <abbr
    title="lines of code">LOC</abbr>) analysed
*   187 lines of
    [churn](https://github.com/glts/safer-spring-petclinic/compare/initial...master)
    in 19 commits
*   46 `@Nullable` annotations added
*   10 bugs fixed, that is possible `NullPointerException`s averted
*   6 assertions added
*   6 nullness warnings suppressed in code

Of the 46 `@Nullable` annotations that we introduced only one was outside of
the mutable entity classes. We talked about how state in the entity classes is
nullable and mutable through and through, running in the face of the modern aim
for immutability and non-nullness everywhere.

Disregarding the entity classes, I think we can be pretty happy with the
results: we did prevent ten actual `NullPointerException`s, and paid for it with
only a small handful of code changes.

## What we have achieved

The promise of the Nullness Checker was that when no more errors are reported no
`NullPointerException`s can occur at run-time.

I think we can say that the changes we made we did make with confidence. Errors
suppressed through assertions or `@SuppressWarnings` all seemed to be safe.
There are however two aspects that I think I must point out.

*   `-AskipUses` flag that we used to silence warnings in code that we don't
    control is a heavy tool. The result is that `NullPointerException`s are
    still possible, but they will only happen at the boundaries between our
    annotated system and the mistaken library use.

    Conversely, any future client modules designed to use our public APIs will
    be able to enjoy compile-time null-safety. I think we can be happy with this
    achievement. todo

*   Superficiality of improvements. The Pet Clinic codebase is now reasonably
    null-safe, but if you have glanced over the code above and below the code
    that we touched, you’ll have noticed that there are more problems.

    Argument validation is especially poor and Javadoc insofar as it does at all
    exist often leaves it unspecified what may and may not be null. Here, the
    code would profit from more extensive refactoring.

It is clear that an endeavour such as this one, making the Pet Clinic null-safe,
is dependent on priorities and resources available.

todo

Here the tutorial ends. I hope you enjoyed it!

I have some additional links in the [[References]] section.
