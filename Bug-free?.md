
# Bug-free?

The job is done, we are bug-free – or are we? Before we discuss this question
let us look at our achievements in numbers.

## Stats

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

In this project, we have integrated the Checker Framework’s Nullness Checker
into our build and resolved all the errors that were reported. What have we
achieved by doing this?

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

    if more work can be invested: stub files for used APIs, also some problems
    like JdbcPetVisitExtractor.mapForeignKey [override.return.invalid] need to
    be resolved: @Nullable overrides @NonNull!

    some real programming errors were present before but masked due to skipUses:
    example JdbcPetRowMapper.mapRow: result column with value `null` will be
    turned into date = now, bc Joda-Time LocalDate(null) is now!

        Date birthDate = rs.getDate("birth_date");
        pet.setBirthDate(new LocalDate(birthDate));

*   Superficiality of improvements. The Pet Clinic codebase is now reasonably
    null-safe, but if you have glanced over the code above and below the code
    that we touched, you’ll have noticed that there are more problems.

    Argument validation is especially poor and Javadoc insofar as it does at all
    exist often leaves it unspecified what may and may not be null. Here, the
    code would profit from more extensive refactoring.

    a non-null parameter of a public is a *requirement* for clients: as long
    as the requirement is satisfied we guarantee no NPE

    For example, the following code in
    [`Owner`](https://github.com/glts/safer-spring-petclinic/blob/9586c6c7c4f18b99cd1c8032d633e5a4635150a7/src/main/java/org/springframework/samples/petclinic/model/Owner.java#L125-L143)
    is correct: `name` is dereferenced inside the method, and this is fine,
    since `name` is of type `@NonNull String` implicitly. In theory this code is
    perfectly sound, yet from reading the doc comment it is not at all clear
    whether the creators of this (`public`!) method ever contemplated the case
    of a `null` argument.

    ```java
    /**
     * Return the Pet with the given name, or null if none found for this Owner.
     *
     * @param name to test
     * @return true if pet name is already in use
     */
    @Nullable
    public Pet getPet(String name, boolean ignoreNew) {
        name = name.toLowerCase();
        // ...
    ```

    If safety and correctness is at a prime, likely more work needs to be done.

It is clear that an endeavour such as this one, making the Pet Clinic null-safe,
is dependent on priorities and resources available.

[quote from FAQ] using the checker framework has a cost ... If the property is
important to you, is difficult for people to reason about, or has caused
problems in the past, then you should run that checker. For other properties,
the benefits may not repay the effort to use it.

todo

Here the tutorial ends. I hope you enjoyed it!

I have some additional links in the [[References]] section.
