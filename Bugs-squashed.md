# Bugs squashed

There are a few remaining bugs to squash before we can wrap up.

Run `mvn -Pchecker compile` and take a look at the errors around the middle.

## Missing null checks

The half a dozen reports of ‘dereference of possibly-null reference’ in
[`JdbcPetRepositoryImpl`](https://github.com/glts/safer-spring-petclinic/blob/da8d9aa69dd6e72257e0a836361268e797ed79b2/src/main/java/org/springframework/samples/petclinic/repository/jdbc/JdbcPetRepositoryImpl.java#L130-L132)
and
[`JdbcVisitRepositoryImpl`](https://github.com/glts/safer-spring-petclinic/blob/da8d9aa69dd6e72257e0a836361268e797ed79b2/src/main/java/org/springframework/samples/petclinic/repository/jdbc/JdbcVisitRepositoryImpl.java#L76-L78)
all look very much the same and can be dealt with swiftly.

Before:

```java
    private MapSqlParameterSource createVisitParameterSource(Visit visit) {
        return new MapSqlParameterSource()
            .addValue("id", visit.getId())
            .addValue("visit_date", visit.getDate().toDate())
            .addValue("description", visit.getDescription())
            .addValue("pet_id", visit.getPet().getId());
    }
```

After:

```java
    private MapSqlParameterSource createVisitParameterSource(Visit visit) {
        DateTime date = visit.getDate();
        Pet pet = visit.getPet();
    
        return new MapSqlParameterSource()
            .addValue("id", visit.getId())
            .addValue("visit_date", date == null ? null : date.toDate())
            .addValue("description", visit.getDescription())
            .addValue("pet_id", pet == null ? null : pet.getId());
    }
```

The authors of this code got lazy when they chained these calls on nullable
methods. We fix the broken code by adding the necessary null checks.

This is not an improvement to be too proud of – a better investment of time
might have been to perform proper argument validation further up. From a wider
angle, it is not hard to see that the Pet Clinic code isn’t particularly keen on
robust argument validation.

We commit this as the eleventh **commit
[`2d795dd`](https://github.com/glts/safer-spring-petclinic/commit/2d795ddcfa6d7ff98ff46e5c3192c346b5123ad0)**
and move on.

## Unboxing of null

Next on the list is a potential ‘unboxing of nullable’ in `EntityUtils.getById`
on [line
47](https://github.com/glts/safer-spring-petclinic/blob/2d795ddcfa6d7ff98ff46e5c3192c346b5123ad0/src/main/java/org/springframework/samples/petclinic/util/EntityUtils.java#L47):

```
[ERROR] src/main/java/org/springframework/samples/petclinic/util/EntityUtils.java:
[47,29] [unboxing.of.nullable] unboxing a possibly-null reference entity.getId()
```

```java
        if (entity.getId() == entityId && entityClass.isInstance(entity)) {
```

The left-hand side of the conditional expression, `entity.getId() == entityId`,
awkwardly compares `Integer` to `int`.

Well, unboxing a boxed primitive can result in a `NullPointerException` – a Java
language pitfall ([JLS
5.2](http://docs.oracle.com/javase/specs/jls/se8/html/jls-5.html#jls-5.2)). The
`==` comparison here will be done in `int`, requiring unboxing of the `Integer`
object. In case `entity.getId()` is null we will attempt to unbox `null`,
earning us the `NullPointerException`.

This is another error that is ultimately due to poor argument validation. Let’s
not worry and simply make the comparison null-safe by boxing the primitive and
then using `equals` instead of `==`. I propose the following as a substitute:

```java
Integer.valueOf(entityId).equals(entity.getId())
```

Committing this as the twelfth **commit
[`fd848ce`](https://github.com/glts/safer-spring-petclinic/commit/fd848ce61e618e4045d15a08ed44ba43c8dad7df)**,
but not without making a mental note to write a test. Some day.

## Success

I will pass over the small change required on [line
80](https://github.com/glts/safer-spring-petclinic/blob/fd848ce61e618e4045d15a08ed44ba43c8dad7df/src/main/java/org/springframework/samples/petclinic/web/PetController.java#L80)
of `PetController`, which I committed in **commit
[`77ad340`](https://github.com/glts/safer-spring-petclinic/commit/77ad34043a58a938ff85c167d7a57f44287cde7e)**.
(This one is tricky, can you explain why the change silences the error?)

The Checker Framework reports another plain-as-day possible null dereference in
`PetTypeFormatter.parse` on [line
59](https://github.com/glts/safer-spring-petclinic/blob/77ad34043a58a938ff85c167d7a57f44287cde7e/src/main/java/org/springframework/samples/petclinic/web/PetTypeFormatter.java#L59).

```java
        for (PetType type : findPetTypes) {
            if (type.getName().equals(text)) {    // line 59
                return type;
            }
        }
```

The JDK offers
[`Objects.equals`](http://docs.oracle.com/javase/8/docs/api/java/util/Objects.html#equals-java.lang.Object-java.lang.Object-)
for null-safe reference comparison, and it is just a perfect fit here.

```diff
-            if (type.getName().equals(text)) {
+            if (Objects.equals(type.getName(), text)) {
```

Committed as the fourteenth **commit
[`07d0b64`](https://github.com/glts/safer-spring-petclinic/commit/07d0b6414c5c4d0aa2010b900569be9f18621e8b)**.
Another `NullPointerException` averted.

It’s two left and we’re done.

```
[ERROR] src/main/java/org/springframework/samples/petclinic/repository/jdbc/JdbcPetVisitExtractor.java:
[44,20] [return.type.incompatible] incompatible types in return.
  found   : null
  required: @Initialized @NonNull Integer
[ERROR] src/main/java/org/springframework/samples/petclinic/web/PetTypeFormatter.java:
[53,31] [return.type.incompatible] incompatible types in return.
  found   : @Initialized @Nullable String
  required: @Initialized @NonNull String
[INFO] 2 errors
```

The statement on [line
44](https://github.com/glts/safer-spring-petclinic/blob/07d0b6414c5c4d0aa2010b900569be9f18621e8b/src/main/java/org/springframework/samples/petclinic/repository/jdbc/JdbcPetVisitExtractor.java#L44)
of `JdbcPetVisitExtractor.mapForeignKey` reads `return null;`. A return value
`null` is definitely not compatible with the declared non-null [return type
`Integer`](https://github.com/glts/safer-spring-petclinic/blob/07d0b6414c5c4d0aa2010b900569be9f18621e8b/src/main/java/org/springframework/samples/petclinic/repository/jdbc/JdbcPetVisitExtractor.java#L42),
read `@NonNull Integer`:

```java
protected @NonNull Integer mapForeignKey(@NonNull ResultSet rs)
```

The method is `@Nullable` and that’s what must be made explicit here by
annotating it as such. This is my fifteenth **commit
[`1c3c1d6`](https://github.com/glts/safer-spring-petclinic/commit/1c3c1d6c934c34e6f2cb2e1951846fb06264e12d)**.

So it has come to this: the final Checker error. A vague notion of déjà vu
strikes us as we glance at
[`PetTypeFormatter.print`](https://github.com/glts/safer-spring-petclinic/blob/1c3c1d6c934c34e6f2cb2e1951846fb06264e12d/src/main/java/org/springframework/samples/petclinic/web/PetTypeFormatter.java#L53):

```java
    @Override
    public String print(PetType petType, Locale locale) {
        return petType.getName();
    }
```

Haven’t we fixed this bug before? We did fix a variation on the theme in our
very first bugfix commit
([`ac6f454`](https://github.com/glts/safer-spring-petclinic/commit/ac6f454c48572468136c0b0eb5916037163ffe63)).
There we used `Objects.toString` to coerce the nullable return type of `getName`
to a non-null `String`. We can apply the same fix here and make this our
sixteenth **commit
[`963645b`](https://github.com/glts/safer-spring-petclinic/commit/963645b7291e4909f6fa997f46751022289b4441)**.

And with that, finally, `mvn -Pchecker compile` succeeds. We have reached ‘BUILD
SUCCESS’. A 1600 lines-of-code codebase made null-safe – it wasn’t that much
work after all.

Are we now bug-free? Wrap-up and some closing thoughts on the
[[next page|Bug-free?]].

----

**An exercise for the reader.** `mvn -Pchecker install` still does not succeed,
because we haven’t checked the *test source* yet. The `compile` Maven goal only
compiles the production source.

Try resolving all errors in the tests too, by running `mvn -Pchecker
test-compile`.

My solution is in the final three commits, **commit
[`6f0ede7`](https://github.com/glts/safer-spring-petclinic/commit/6f0ede741a32968bfc8fe19178689ef7f0779951)**,
**commit
[`ca07903`](https://github.com/glts/safer-spring-petclinic/commit/ca07903300aa5403a35b4428ba10ca00044553a5)**,
and **commit
[`9586c6c`](https://github.com/glts/safer-spring-petclinic/commit/9586c6c7c4f18b99cd1c8032d633e5a4635150a7)**.
