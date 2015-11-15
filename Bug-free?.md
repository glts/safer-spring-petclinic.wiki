# Bug-free?

The job is done, we are bug-free – or are we? Before we discuss this question
let us look at our achievements in numbers.

## Some stats

It might be interesting to look at some figures of our little project.

*   1600 <abbr title="source lines of code">SLOC</abbr> (3200 <abbr
    title="lines of code">LOC</abbr>) analysed
*   187 lines of
    [churn](https://github.com/glts/safer-spring-petclinic/compare/initial...master)
    in 19 commits
*   46 `@Nullable` annotations
*   10 bugs fixed, that is possible `NullPointerException`s averted
*   6 assertions added
*   6 warning suppressed in code

Of the 46 `@Nullable` annotations that we introduced only one was outside of
the mutable entity classes.

mention nullness annotations per loc

## What we have achieved

The promise of the Nullness Checker was that when no more errors are reported no
`NullPointerException`s can occur at run-time. I think we can say that the
changes we made we did make with confidence.

The warnings we suppressed were in the dependency injection mechanism ...

However, the `-AskipUses` flag that we used to silence warnings in code that we
don't control is a heavy tool. The result is that `NullPointerException`s are
still possible, but they will only happen at the boundaries between our
annotated system and the mistaken library use.

Conversely, any future client modules designed to use our public APIs will be
able to enjoy compile-time null-safety. I think we can be happy with this
achievement.

outlook, end, link to references

## Outlook

At the time of writing, the Checker Framework has not yet arrived in the
mainstream Java community. In any case, other competing or complementary static
analysis tools are also worth investigating. Some well-known names with various
scope are [SonarQube](http://www.sonarqube.org/),
[FindBugs](http://findbugs.sourceforge.net/), [PMD](https://pmd.github.io/),
[Error Prone](http://errorprone.info/).

IDEs like
[Eclipse](https://www.eclipse.org/eclipse/news/4.5/jdt.php#JavaCompiler) and
[IntelliJ
IDEA](http://blog.jetbrains.com/idea/2014/10/automatic-notnullnullablecontract-inference-in-intellij-idea-14/)
have also gained excellent nullness inference capabilities in recent years. The
Checker Framework plugin for Eclipse has worked well for me and can be used
without even touching a Maven POM.
