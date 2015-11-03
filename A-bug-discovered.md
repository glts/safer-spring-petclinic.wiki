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

...