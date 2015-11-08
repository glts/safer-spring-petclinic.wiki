# Our mission

The goal of this tutorial is to learn how to use the Checker Framework –
specifically the Nullness Checker – on a real-life project.

Ideally, once we’re done we can be sure that our code is totally safe from
`NullPointerException`s.

## The Nullness Checker

The [Nullness
Checker](http://types.cs.washington.edu/checker-framework/current/checker-framework-manual.html#nullness-checker)’s
promise is that once it

> issues no warnings for a given program, then running that program will never
> throw a null pointer exception.

To keep that promise it needs a little help from us, the programmer. We need to
make some of our knowledge of nullness in the program explicit by annotating
types as either
[`@Nullable`](http://types.cs.washington.edu/checker-framework/current/api/org/checkerframework/checker/nullness/qual/Nullable.html)
(possibly `null`) or
[`@NonNull`](http://types.cs.washington.edu/checker-framework/current/api/org/checkerframework/checker/nullness/qual/NonNull.html)
(never `null`). So, the signature of `makeSlug` from the introduction is really

```java
public @NonNull String makeSlug(@NonNull String s)
```

and the signature of `getTitle`, if it might return `null`, is properly

```java
public @Nullable String getTitle()
```

Now needing to annotate every reference in our code as either `@Nullable` or
`@NonNull` would quickly get tedious. Conveniently, the Nullness Checker makes a
sane default assumption: every unannotated reference is assumed to be
`@NonNull`.

Just to make sure we’re on the same page, a quick word on the idea of
‘null-safe’ programming.

## Null-safe programming

The first rule of null-safe programming is *don't use `null`*. Others have
[explained this
well](https://github.com/google/guava/wiki/UsingAndAvoidingNullExplained). The
gist is if you don't use `null` you don't get `NullPointerException`s. A number
of strategies exist to avoid using `null`, such as using null-objects,
preferring immutable value objects whose fields are never `null`, returning
empty collections instead of `null`, and failing fast on `null` arguments -- we
won't get into this topic here.

The idea then is that nothing is ever `null`. Coincidentally, that is also the
assumption of the Nullness Checker. The Nullness Checker assumes that every type
use is non-null. In other words, it carries an implicit `@NonNull` annotation.

On the other hand, everything that may be `null`, is what deserves special
marking. References that are possibly null need to stand out. There we will need
to add the `@Nullable` annotation.

Mention that non-null default is modern practice, but it can be difficult to
apply modern practice to sloppy, null-everywhere legacy code.

todo

## The Pet Clinic

Enough theory, let's get started.

So, our mission is to learn how to use the Nullness Checker, and we're going to
learn this by integrating it into a real-world (work with me) project.

We're going to use the [Spring Framework](http://spring.io)'s [Pet
Clinic](https://github.com/spring-projects/spring-petclinic) sample web app.

The Pet Clinic is perhaps not the most appealing project, but it does have some
characteristics that make it a good candidate.

*   The Pet Clinic has some typical enterprisey bits to it which many
    programmers must (for better or worse) work with every day.
*   The Pet Clinic is a typical legacy software project. There is bound to be
    some shoddy code in there and that's for the Checker Framework to chew into.

Ok, on to checking out the code and setting up the project on the
[[next page|Setup]].
