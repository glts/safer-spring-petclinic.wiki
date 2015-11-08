# A bug discovered

Another run of `mvn -Pchecker compile`, another screen full of errors.

```
...
[INFO] 37 errors
[INFO] ------------------------------------------------------------------------
[INFO] BUILD FAILURE
[INFO] ------------------------------------------------------------------------
```

37 errors! This could mean that we're on the right track though: We're shaking
out the suspicious null references.

## Suspicious code

The first error is again in `NamedEntity`, and the suspicious code is in its
[`toString` method](https://todo).

```java
    @Override
    public String toString() {
        return this.getName();
    }
```

```
[ERROR] src/main/java/org/springframework/samples/petclinic/model/NamedEntity.java:
[47,28] [return.type.incompatible] incompatible types in return.
  found   : @Initialized @Nullable String
  required: @Initialized @NonNull String
```

The author of this method intended ‘named entities’ like `Pet` and `Owner` to
have their name as their string representation. But they forgot to think of a
corner case that is now glaringly obvious for us: we’ve just annotated `getName`
as `@Nullable` – but `toString()` is not nullable and shouldn't be.

Imagine that somebody were trying to sort pets by their string representation:

```java
List<Pet> pets = ...;
pets.sort(Comparator.comparing(Pet::toString));
```

It’s not obvious, but this code will blow up with a `NullPointerException` as
soon as there is a pet with no name in the list.

Fixing this is easy with the JDK's
[`Objects.toString`](http://docs.oracle.com/javase/8/docs/api/java/util/Objects.html#toString-java.lang.Object-)
method.

```java
    @Override
    public String toString() {
        return Objects.toString(getName());
    }
```

As good citizens we should also verify the changed behaviour with a test. Check
out my **commit HASH** LINK.

## And another

The next error on the screen is in [`Owner`](https://todo):

```
[ERROR] src/main/java/org/springframework/samples/petclinic/model/Owner.java:
[137,28] [dereference.of.nullable] dereference of possibly-null reference compName
```

```java
    @Nullable
    public Pet getPet(String name, boolean ignoreNew) {
        name = name.toLowerCase();
        for (Pet pet : getPetsInternal()) {
            if (!ignoreNew || !pet.isNew()) {
                String compName = pet.getName();
                compName = compName.toLowerCase();          // line 137
                if (compName.equals(name)) {
                    return pet;
                }
            }
        }
        return null;
    }
```

`getPet` is a public method and therefore a public API, and yet it makes
assumptions about the current state of the object, which is mutable.

Suspicious. Clearly, if `pet.getName()` can return null, then calling
`toLowerCase` on it is wrong. An additional null check is needed. I’ve committed
my solution in **commit HASH** LINK (again with a test).

That’s two bugs fixed. todo link to next page
