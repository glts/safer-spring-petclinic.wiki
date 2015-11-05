# Our mission

The goal of this tutorial is to learn what the Checker Framework
can do for us in a little real-life project.

## Checker Framework

What does it do.

Nullness Checker. Why?

## Null-safe programming

The first rule of null-safe programming is *don't use `null`*. Others have [explained this well](https://github.com/google/guava/wiki/UsingAndAvoidingNullExplained). The gist is if you don't use `null` you don't get `NullPointerException`s. A number of strategies exist to avoid using `null`, such as using null-objects, preferring immutable value objects whose fields are never `null`, returning empty collections instead of `null`, and failing fast on `null` arguments -- we won't get into this topic here.

The idea then is that nothing is ever `null`. Coincidentally, that is also the assumption of the Nullness Checker. The Nullness Checker assumes that every type use is non-null. In other words, it carries an implicit `@NonNull` annotation.

On the other hand, everything that may be `null`, is what deserves special marking.
References that are possibly null need to stand out. There we will need to add the `@Nullable` annotation.

Mention that non-null default is modern practice, but it can be difficult
to apply modern practice to sloppy, null-everywhere legacy code.

## The Pet Clinic

We're going to learn how to use the Checker Framework's Nullness Checker.
We're going to learn this by integrating it into an existing (sufficiently)
real-world project.

As a project I picked the [Spring Framework](http://spring.io)'s [Pet Clinic](https://github.com/spring-projects/spring-petclinic) web app.
While perhaps not the most appealing choice, the Pet Clinic does have some characteristics
that make it a good candidate.

The Pet Clinic is essentially a typical legacy project, updated over many years. There
is bound to be some shoddy code in there. That's for the Checker Framework to chew into.

Let's get started.

Move this:

This is a hands-on tutorial, do play along on your machine!
A good way to play along is to clone this repository and check out the
first commit. I looked up the command for you:

    git checkout $(git rev-list --max-parents=0 HEAD)

Then just follow along.

Another option is to just read the tutorial – I include links to the
relevant commits so you can look at the diff for each step on GitHub.
