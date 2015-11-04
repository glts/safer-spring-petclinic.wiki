# A bug discovered

```
...
[INFO] 37 errors
[INFO] ------------------------------------------------------------------------
[INFO] BUILD FAILURE
[INFO] ------------------------------------------------------------------------
```

37 errors now! This could mean that we're on the right track though:
We're shaking out the suspicious null references.

The first error is again in `NamedEntity`, and the suspicious code is in its `toString` method.

```
[ERROR] src/main/java/org/springframework/samples/petclinic/model/NamedEntity.java:
[47,28] [return.type.incompatible] incompatible types in return.
  found   : @Initialized @Nullable String
  required: @Initialized @NonNull String
```

```java
@Override
public String toString() {
    return this.getName();
}
```

The author of this method intended 'named entities' like `Pet` and `Owner` to
have their name as their string representation. But they forgot to think of a
corner case that is now glaringly obvious for us: we just annotated `getName`
as `@Nullable` – but `toString()` is not nullable and shouldn't be.

Imagine that somebody were trying to order pets by their string representation:

```java
List<Pet> pets = ...
pets.sort(Comparator.comparing(Pet::toString));
```

It's a bit difficult to see, but this code would blow up with a `NullPointerException`
as soon as there is a pet with no name in the list.

Fixing this is easy with the JDK's `Objects.toString` utility.

```java
@Override public String toString() {
    return Objects.toString(getName());
}
```

As good citizens we're also covering the changed behaviour with a test.
Check out **commit HASH**.
