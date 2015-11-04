# Wrapping up

There are a few remaining bugs before we can wrap this up.

The 'dereferences of possibly-null reference' in `JdbcPetRepositoryImpl` and
`JdbcVisitRepositoryImpl` can be dealt with swiftly.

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

Not an improvement to be proud of – a better investment of time might
have been to perform proper argument validation everywhere. (Defocusing for a
moment it is not hard to see that the entire app isn't particularly robust.)
We commit this in **commit HASH** LINK and move on. Five to go.

...

## Exercise for the reader: tests

Tests have errors too.

`mvn -Pchecker compile` to compile just the production source.

My commits are here ...
