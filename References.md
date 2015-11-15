# References

Tony Hoare, the inventor of the `null` reference has famously called his
invention ‘his billion-dollar mistake’.

Assorted remarks about the dangers of `null` are pervasive in the Java standard
literature. I will just point to some additional resources here. We’ve linked to
the page [‘Using and avoiding
null’](https://github.com/google/guava/wiki/UsingAndAvoidingNullExplained) on
the Guava wiki in the text. The Programmers Stack Exchange has some topical
questions [‘Are null references really a bad
thing?’](http://programmers.stackexchange.com/q/12777) and [‘If null is bad, why
do modern languages implement
it?’](http://programmers.stackexchange.com/q/237697) with some insightful
answers.

Discussions of `Optional` tend to remark on `null` and the problems associated
with it. Articles I’ve found useful include [‘Avoiding Null Checks in Java
8’](http://winterbe.com/posts/2015/03/15/avoid-null-checks-in-java/) by Benjamin
Winterberg, [‘Java 8 Optional
Objects’](http://blog.informatech.cr/2013/04/10/java-optional-objects/) by Edwin
Dalorzo. Platform developer Stuart Marks talks about `Optional` at [JavaOne
2015](https://youtu.be/o10ETyiNIsM?t=1h9m23s).

Notes

todo

* checker framework ‘publications section’
* http://www.ccs.neu.edu/racket/pubs/dissertation-cobbe.pdf
* Patrice Chalin, Frédéric Rioux. 2005. Non-null References by Default in the Java Modeling Language. http://www.eecs.ucf.edu/~leavens/SAVCBS/2005/papers/Chalin-Rioux.pdf
* Patrice Chalin, Perry James. 2006. Non-Null References by Default in Java: Alleviating the Nullity Annotation Burden http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.66.2966&rep=rep1&type=pdf

* http://wiki.eclipse.org/JDT_Core/Null_Analysis, see 'hints' quote 

* David Hovemeyer, Jaime Spacco, William Pugh. 2005. Evaluating and Tuning a Static Analysis to Find Null Pointer Bugs. http://faculty.ycp.edu/~dhovemey/pubs/paste2005.pdf
* JSR 305, Annotations for Software Defect Detection, 2006 https://jcp.org/en/jsr/detail?id=305
