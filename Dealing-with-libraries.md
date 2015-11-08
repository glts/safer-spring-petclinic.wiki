# Dealing with libraries

We have eliminated two errors and with that two bugs, but there are still 35
more to go. But there’s a realisation to be had in the next few error messages,
and it will cut down our work considerably.

## Unannotated libraries

The topmost errors are again in
[`Owner`](https://github.com/glts/safer-spring-petclinic/blob/01d5c6b06b5ae874cc0f69e80e583a1088a495af/src/main/java/org/springframework/samples/petclinic/model/Owner.java#L149-L155).
The Checker outputs an error on almost every call to `append` in the following
code.

```java
    @Override
    public String toString() {
        return new ToStringCreator(this)
            .append("id", this.getId())
            .append("new", this.isNew())
            .append("lastName", this.getLastName())       // line 151
            .append("firstName", this.getFirstName())
            .append("address", this.address)
            .append("city", this.city)
            .append("telephone", this.telephone)
            .toString();
    }
```

For example, on the line with the last name the error is:

```
[151,49] [argument.type.incompatible] incompatible types in argument.
  found   : @Initialized @Nullable String
  required: @Initialized @NonNull Object
```

The assumption that all references are non-null by default makes an other
appearance, but this time in code that we don’t control. The `append` calls are
on an `org.springframework.core.style.ToStringCreator` object. This is a class
from the Spring library, and because it is unannotated, the Checker assumes that
all arguments passed to `append` must be `@NonNull`.

However, judging from the code this `append` method is null-tolerant. Otherwise
the author would not recklessly pass in nullable references (unless the code is
seriously broken).

`ToStringCreator` is null-tolerant. We would have to check the documentation of
this class to make sure the code is correct as it is.

## Ignoring library usage

So here we are going to use a flag to tell the Checker Framework to ignore all
Spring library usage: The
[`-AskipUses`](http://types.cs.washington.edu/checker-framework/current/checker-framework-manual.html#askipuses)
flag instructs the Nullness Checker to ignore all uses of classes below some
package. We will simply ignore all Spring framework uses for now.

One complication here is that our project is in the package
`org.springframework.samples`, which is inside the package for the Spring
Framework itself. I’ve extracted a list of packages to exclude, you can simply
copy and paste it into your POM.

```xml
<arg>-AskipUses=org\.springframework\.beans\.|org\.springframework\.core\.|org\.springframework\.dao\.|org\.springframework\.data\.|org\.springframework\.format\.|org\.springframework\.jdbc\.|org\.springframework\.orm\.|org\.springframework\.stereotype\.|org\.springframework\.ui\.|org\.springframework\.util\.|org\.springframework\.validation\.|org\.springframework\.web\.</arg>
```

I’ve committed this flag in **commit
[`1209ed3`](https://github.com/glts/safer-spring-petclinic/commit/1209ed3345dd7651e2efab12ec087751d4884d22)**.
I ask you to also ignore the Joda-Time library, use of which is responsible for
two more errors. See the small **commit
[`76f2ac6`](https://github.com/glts/safer-spring-petclinic/commit/76f2ac65aeec574ebeb26cac4287840a66d6688b)**.

An alternative to enumerating library packages is to use another flag,
[`-AuseSafeDefaultsForUnannotatedSourceCode`](http://types.cs.washington.edu/checker-framework/current/checker-framework-manual.html#AuseSafeDefaultsForUnannotatedSourceCode).

With this configuration-only change we’ve managed to cut the number of errors in
half. See for yourself by running `mvn -Pchecker compile` and
[[turn the page|False-positives]].
