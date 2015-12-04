# References

**Checker Framework.** [*The Checker Framework
Manual*](http://types.cs.washington.edu/checker-framework/current/checker-framework-manual.html),
links to which were sprinkled throughout the text, is a great resource worth
scrolling through. They also have [a
tutorial](http://types.cs.washington.edu/checker-framework/tutorial/).

**`null`.** Tony Hoare, the inventor of the `null` reference famously called his
invention his [‘billion-dollar
mistake’](http://www.infoq.com/presentations/Null-References-The-Billion-Dollar-Mistake-Tony-Hoare).
Assorted remarks about the dangers of `null` are pervasive in the printed Java
literature. Some useful online resources include the Guava wiki page [‘Using and
avoiding
null’](https://github.com/google/guava/wiki/UsingAndAvoidingNullExplained), and
the topical questions and answers on the Programmers Stack Exchange, [‘Are null
references really a bad thing?’](http://programmers.stackexchange.com/q/12777)
and [‘If null is bad, why do modern languages implement
it?’](http://programmers.stackexchange.com/q/237697). Discussions of the
`Optional` class tend to remark on `null` and the problems associated with it: I
found the articles by Edwin Dalorzo, [‘Java 8 Optional
Objects’](http://blog.informatech.cr/2013/04/10/java-optional-objects/), and
Benjamin Winterberg, [‘Avoiding Null Checks in Java
8’](http://winterbe.com/posts/2015/03/15/avoid-null-checks-in-java/), useful.
Java platform developer Stuart Marks talks about `Optional` at [JavaOne
2015](https://youtu.be/o10ETyiNIsM?t=1h9m23s).

**Similar tools.** The Checker Framework is great, but it’s also a good idea to
investigate competing or complementary tools. Some well-known names are
[SonarQube](http://www.sonarqube.org/),
[FindBugs](http://findbugs.sourceforge.net/), [PMD](https://pmd.github.io/), and
[Error Prone](http://errorprone.info/). IDEs have gained excellent [nullness
inference](http://wiki.eclipse.org/JDT_Core/Null_Analysis) capabilities over the
years, and these are proudly being advertised, too
([Eclipse](https://www.eclipse.org/eclipse/news/4.5/jdt.php#JavaCompiler),
[IntelliJ
IDEA](http://blog.jetbrains.com/idea/2014/10/automatic-notnullnullablecontract-inference-in-intellij-idea-14/),
[NetBeans](https://blogs.oracle.com/geertjan/entry/netbeans_ide_7_3_knows)). The
Checker Framework plugin for Eclipse works well out of the box and can be used
without even touching the Maven POM.

**Research.** The Checker Framework comes out of academia, and there are lots of
interesting papers about nullness analysis in Java out there. The
[‘Publications’
section](http://types.cs.washington.edu/checker-framework/current/checker-framework-manual.html#publications)
in the Checker Framework manual has papers about the Checker Framework itself.
Patrice Chalin and Perry James’s [‘Non-Null References by Default in Java:
Alleviating the Nullity Annotation
Burden’](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.66.2966&rep=rep1&type=pdf)
(2006) may be a good starting point for some empirical findings about the
nullability of references in Java. 
