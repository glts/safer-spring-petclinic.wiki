# Bug-free?

The job is done, we are bug-free – or are we? Before we discuss this question
let us look at our achievements in numbers.

## Stats

Here are some key figures about our little project.

*   1600 <abbr title="source lines of code">sloc</abbr> (3200 <abbr
    title="lines of code">loc</abbr>) analysed
*   187 lines of
    [churn](https://github.com/glts/safer-spring-petclinic/compare/initial...master)
    in 19 commits
*   46 `@Nullable` annotations added
*   10 bugs fixed, that is possible `NullPointerException`s averted
*   6 assertions added
*   6 `@SuppressWarnings` annotations added

Of the 46 `@Nullable` annotations that we introduced only one was outside of the
mutable entity classes. We talked about how state in the entity classes is
nullable (and mutable) through and through, flying in the face of the modern aim
and the Checker’s preference for non-nullness (and immutability) everywhere.

Disregarding the entity classes, I think we can be pretty pleased with the
outcome: we did prevent ten actual `NullPointerException`s, and paid for it with
only a small handful of code changes.

## What we have achieved …

In this project, we ran the Checker Framework’s Nullness Checker on our codebase
and managed to resolve all the errors that were reported. What have we achieved
by doing this?

The promise of the Nullness Checker was that when no more errors are reported no
`NullPointerException`s can occur at run-time. I think we can say that all the
code changes we made we did make with confidence. Our justification for
suppressing an error seemed to be sound in each instance. On the face of it, we
really did make the Pet Clinic code null-safe. Any clients relying on our
annotated and checked public API get a guarantee that as long as the Null
Checker reports no errors in their code, their code will be null-safe, too.

However, there are two points that sabotage our ability to answer the titular
question with ‘Yes’.

## … and what we haven’t

First, we used the `-AskipUses` flag to silence errors in foreign library code.
`-AskipUses` is a heavy tool. At the risk of stating the obvious, **suppressing
errors without review invalidates the Checker’s promise**. As a matter of fact,
`NullPointerException`s are still possible. Hopefully, they will surface only at
the boundaries between our annotated system and the mistaken library use, but
basically, all bets are off.

This is a disappointment. There are remedies for those willing to invest more
time. Forking the library and annotating it is an option, but not a realistic
one. Annotating just those library APIs that we actually use is a better option,
and is possible by using [stub
classes](http://types.cs.washington.edu/checker-framework/current/checker-framework-manual.html#stub).

For example, one of the errors that we suppressed is in this fragment from
[`JdbcPetRowMapper.mapRow`](https://github.com/glts/safer-spring-petclinic/blob/9586c6c7c4f18b99cd1c8032d633e5a4635150a7/src/main/java/org/springframework/samples/petclinic/repository/jdbc/JdbcPetRowMapper.java#L38):

```java
        Date birthDate = rs.getDate("birth_date");
        pet.setBirthDate(new LocalDate(birthDate));   // line 38
```

```
[ERROR] src/main/java/org/springframework/samples/petclinic/repository/jdbc/JdbcPetRowMapper.java:
[38,40] [argument.type.incompatible] incompatible types in argument.
  found   : @Initialized @Nullable Date
  required: @Initialized @NonNull Object
```

Here,
[`LocalDate`](http://www.joda.org/joda-time/apidocs/org/joda/time/LocalDate.html)
is a class from the Joda-Time library. `LocalDate` is not annotated, so the
Checker assumes its constructor does not accept a null argument. The `birthDate`
that we got out of the result set on the line before, however, will be `null` if
the database record has a null birthdate for some reason. That is, the birthdate
`Date` is `@Nullable` – hence the error.

Now, according to the Javadoc, the [`LocalDate`
constructor](http://www.joda.org/joda-time/apidocs/org/joda/time/LocalDate.html#LocalDate-java.lang.Object-)
handles null arguments just fine. We are therefore perfectly in the right to
introduce a stub class for `LocalDate` that declares the constructor argument
nullable:

```java
package org.joda.time;

class LocalDate {
    LocalDate(@Nullable Object instant);
}
```

This Checker error goes away, and we’re safe again.

A closer reading of the Javadoc reveals that the code is still wrong in another
way. `new LocalDate(null)` creates a date representing the *current* date. So, a
`NULL` date is going to be mapped to the current date, for all we know this
cannot have been the intent of this code. The lesson here is that with some
effort we can drop `-AskipUses` and make our code correct with respect to
nullness, but not necessarily correct in terms of semantics.

This brings us to the other item.

Second, our **strict focus on null-safety has resulted in a certain
superficiality of improvements**. The Pet Clinic codebase is now reasonably
null-safe, but if you have glanced over the code above and below the code that
we touched, you’ll have noticed that there are more problems.

Argument validation in particular is done very negligently, and Javadoc insofar
as it does at all exist often leaves unspecified what may and may not be null.

For example, the following code in
[`Owner`](https://github.com/glts/safer-spring-petclinic/blob/9586c6c7c4f18b99cd1c8032d633e5a4635150a7/src/main/java/org/springframework/samples/petclinic/model/Owner.java#L125-L143)
is correct: `name` is dereferenced inside the method, and this is fine, since
`name` is of type `@NonNull String`. In theory this code is perfectly sound, yet
from reading the shoddy doc comment it is not at all clear whether the creators
of this (public!) method ever contemplated the case of a `null` argument.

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

Here as elsewhere, the code would profit from more extensive refactoring.

todo [finish by talking again about correctness/convenience trade-off]
With that we end. In the wise words from the
[FAQ](http://types.cs.washington.edu/checker-framework/current/checker-framework-manual.html#faq-first-checker),
using the Checker Framework has a cost. We could invest more time and sweat, if
we believed that the Pet Clinic were worth the investment. I’m happy to call it
a day at this point.

Here the tutorial ends. I hope you enjoyed it!

I have some additional links in the [[References]] section.
