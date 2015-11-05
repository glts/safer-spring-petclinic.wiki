# Dealing with libraries

We have eliminated two errors and with that two bugs, but there are still
35 more to go. But there's a realisation to be had in the next few
error messages, and it will cut down our work considerably.

The topmost errors are again in `Owner` LINK. The Checker outputs an error on
every `append` call in the following code.

```java
@Override
public String toString() {
    return new ToStringCreator(this)
            .append("id", this.getId())
            .append("new", this.isNew())
            .append("lastName", this.getLastName())
            .append("firstName", this.getFirstName())
            .append("address", this.address)
            .append("city", this.city)
            .append("telephone", this.telephone)
            .toString();
}
```

For example, on the line with the last name the error is

```
[151,49] [argument.type.incompatible] incompatible types in argument.
  found   : @Initialized @Nullable String
  required: @Initialized @NonNull Object
```

The assumption that all references are non-null by default makes an other appearance,
but this time in code that we don't control. The `append` calls are on an `org.springframework.core.style.ToStringCreator` object. Apparently, since the author
of the code recklessly passes in nullable references to `append`, this `ToStringCreator`
is null-tolerant. We would have to check the documentation of this class to make sure
the code is correct as it is.

talk about skipUses

Mention -AuseSafeDefaultsForUnannotatedSourceCode as an alternative to skipUses

One complication here is that our project is in the package `org.springframework.samples`,
which is inside the package for the Spring Framework itself. I've extracted a list of packages
to exclude, you can simply copy and paste it into your POM.

```xml
<arg>-AskipUses=org\.springframework\.beans\.|org\.springframework\.core\.|org\.springframework\.dao\.|org\.springframework\.data\.|org\.springframework\.format\.|org\.springframework\.jdbc\.|org\.springframework\.orm\.|org\.springframework\.stereotype\.|org\.springframework\.ui\.|org\.springframework\.util\.|org\.springframework\.validation\.|org\.springframework\.web\.</arg>
```

I've committed this flag in **commit HASH** LINK. I ask you to also ignore the Joda-Time
library, use of which is responsible for two more errors. See the small **commit HASH** LINK.

...

With this configuration-only change we've managed to cut the number of errors
in half. See for yourself by running `mvn -Pchecker install` and turn the page.
