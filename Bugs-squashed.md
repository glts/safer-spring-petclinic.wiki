# Bugs squashed

There are a few remaining bugs to squash before we can wrap this up.

## Missing null checks

The ‘dereferences of possibly-null reference’ in
[`JdbcPetRepositoryImpl`](https://github.com/glts/safer-spring-petclinic/blob/da8d9aa69dd6e72257e0a836361268e797ed79b2/src/main/java/org/springframework/samples/petclinic/repository/jdbc/JdbcPetRepositoryImpl.java#L130-L132)
and
[`JdbcVisitRepositoryImpl`](https://github.com/glts/safer-spring-petclinic/blob/da8d9aa69dd6e72257e0a836361268e797ed79b2/src/main/java/org/springframework/samples/petclinic/repository/jdbc/JdbcVisitRepositoryImpl.java#L76-L78)
can be dealt with swiftly.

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

And after:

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

Not an improvement to be proud of – a better investment of time might have been
to perform proper argument validation everywhere. (Defocusing for a moment it is
not hard to see that the entire app doesn’t do particularly robust argument
validation.) We commit this in **commit
[`2d795dd`](https://github.com/glts/safer-spring-petclinic/commit/2d795ddcfa6d7ff98ff46e5c3192c346b5123ad0)**
and move on. Five to go.

## Unboxing of null

Next on the list is a potential ‘unboxing of nullable’ in
[`EntityUtils`](https://github.com/glts/safer-spring-petclinic/blob/2d795ddcfa6d7ff98ff46e5c3192c346b5123ad0/src/main/java/org/springframework/samples/petclinic/util/EntityUtils.java#L47).

```java
entity.getId() == entityId
```

What happens when the entity’s ID is `null` ...

This error is again due to poor argument validation. Still we can make the
comparison null safe by boxing the primitive and then using `equals` instead of
`==`.

```java
Integer.valueOf(entityId).equals(entity.getId())
```

Committing this as **commit
[`fd848ce`](https://github.com/glts/safer-spring-petclinic/commit/fd848ce61e618e4045d15a08ed44ba43c8dad7df)**.

After another **commit
[`77ad340`](https://github.com/glts/safer-spring-petclinic/commit/77ad34043a58a938ff85c167d7a57f44287cde7e)**
(bit tricky this one, can you explain why the fix works?), there is another
possible null dereference in
[`PetTypeFormatter`](https://github.com/glts/safer-spring-petclinic/blob/77ad34043a58a938ff85c167d7a57f44287cde7e/src/main/java/org/springframework/samples/petclinic/web/PetTypeFormatter.java#L59).

... another NPE averted

## Success

It’s two left and we’re done

...

Finally `mvn -Pchecker compile` succeeds. After 16 commits we have reached
‘BUILD SUCCESS’.

Are we now bug-free? Some closing thoughts on the [[next page|Bug-free?]].

**An exercise for the reader.** `mvn -Pchecker install` still does not succeed,
because we haven’t checked the *test* source yet. (`mvn compile` only compiles
the production source.) Try resolving all errors in the tests too.

My solution is in the final three commits, **commit
[`aaaaefd`](https://github.com/glts/safer-spring-petclinic/commit/aaaaefda991b9f436dc8b0a13ed9444d59cf5a45)**,
**commit
[`a0a076a`](https://github.com/glts/safer-spring-petclinic/commit/a0a076a72111eb36db1ba059793506afcd9ca064)**,
and **commit
[`40d765d`](https://github.com/glts/safer-spring-petclinic/commit/40d765df7784d036e9949a75c171bd6b16c15aaf)**.
