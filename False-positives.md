# False positives

We have silenced the errors in foreign code. 17 errors remain, and they should
all be in the Pet Clinic’s application code.

However, some of the errors reported in our own code may also be false positives
that we want to dismiss. For this we have basically two means: suppressing the
errors, and assertions.

## Suppressing errors

Scanning over the remaining errors you’ll notice a few saying `the constructor
does not initialize fields`. For example,
[`JpaPetRepositoryImpl`](https://github.com/glts/safer-spring-petclinic/blob/76f2ac65aeec574ebeb26cac4287840a66d6688b/src/main/java/org/springframework/samples/petclinic/repository/jpa/JpaPetRepositoryImpl.java#L38)
appears not to initialise the `em` field.

```
[ERROR] src/main/java/org/springframework/samples/petclinic/repository/jpa/JpaPetRepositoryImpl.java:
[38,8] [initialization.fields.uninitialized] the constructor does not initialize fields: em
```

```java
@Repository
public class JpaPetRepositoryImpl implements PetRepository {

    @PersistenceContext
    private EntityManager em;

    @Override
    public Pet findById(int id) {
        return this.em.find(Pet.class, id);
    }

    // ...

}
```

Indeed, `em` is not initialised, but it must also be non-null or else the call
to `em.find` in `findById` could never succeed.

Well, we know that as long as the application is configured correctly, the
`EntityManager` instance is going to be *injected* as part of the application
wiring. Unfortunately, the Checker Framework doesn’t know this and there is no
clean way of expressing this.

In this case, suppression of warning is the only option. We can use the JDK
[`@SuppressWarnings`](http://docs.oracle.com/javase/8/docs/api/java/lang/SuppressWarnings.html)
annotation and supply the name of the checker as the value (the `initialization`
checker is part of the Nullness Checker).

```java
    @PersistenceContext
    @SuppressWarnings("initialization")
    private EntityManager em;
```

I’ve made this change on all four injected `EntityManager` instances of the
error in the ninth **commit
[`b5443b5`](https://github.com/glts/safer-spring-petclinic/commit/b5443b5b8f921739b53e9a604c7cc2b90d25253b)**.
With that we are down to 13 errors.

## Using assertions

Suppressing warnings is really the only option in situations like the above,
where the programmer knows something about the application that the Checker
cannot. However, it’s good to explore other means to steer the Checker towards
the proper reasoning before applying the `@SuppressWarnings` chloroform.

The [`assert`
statement](http://docs.oracle.com/javase/8/docs/technotes/guides/language/assert.html)
is a useful but underused feature of Java. Combined with the flag
`-AassumeAssertionsAreEnabled` it becomes a useful tool to express ...

I’m going to pick three interesting instances where `assert` ... the errors in
the Controller classes and the errors in the corresponding JDBC repositories.

Open `JdbcPetRepositoryImpl` on [line
100](https://github.com/glts/safer-spring-petclinic/blob/b5443b5b8f921739b53e9a604c7cc2b90d25253b/src/main/java/org/springframework/samples/petclinic/repository/jdbc/JdbcPetRepositoryImpl.java#L100).

```java
        try {
            Map<String, Object> params = new HashMap<>();
            params.put("id", id);
            pet = this.namedParameterJdbcTemplate.queryForObject(
                "SELECT id, name, birth_date, type_id, owner_id FROM pets WHERE id=:id",
                params,
                new JdbcPetRowMapper());
        } catch (EmptyResultDataAccessException ex) {
            throw new ObjectRetrievalFailureException(Pet.class, id);
        }

        // ...

        List<Visit> visits = this.visitRepository.findByPetId(pet.getId());   // line 100
```

The Checker complains that `pet.getId()` is nullable, but `findByPetId` does not
accept a null argument. Inspecting the code we see that `pet` at this point will
always be a `Pet` instance populated from the database, so it must have an ID –
the ID cannot be `null`. We can express this knowledge about the code with an
`assert` statement:

```java
        Integer petId = pet.getId();
        assert petId != null;
        List<Visit> visits = this.visitRepository.findByPetId(petId);
```

The error in `JdbcOwnerRepositoryImpl` on [line
112](https://github.com/glts/safer-spring-petclinic/blob/b5443b5b8f921739b53e9a604c7cc2b90d25253b/src/main/java/org/springframework/samples/petclinic/repository/jdbc/JdbcOwnerRepositoryImpl.java#L112)
is quite similar.

```java
    public void loadPetsAndVisits(final Owner owner) {
        Map<String, Object> params = new HashMap<>();
        params.put("id", owner.getId());                  // line 112
        // ...
    }
```

By default, values in `Map` must not be null, but `owner.getId` is annotated to
be `@Nullable`. `loadPetsAndVisits` is a method used only locally (make it
`private`), and all paths to the method obtain the `owner` from the database.
Again we are sure, that given our knowledge of this code ...

```java
    private void loadPetsAndVisits(final Owner owner) {
        Integer ownerId = owner.getId();
        assert ownerId != null;
        Map<String, Object> params = new HashMap<>();
        params.put("id", ownerId);
        // ...
    }
```

The final error in this batch is in `OwnerController` on [line
90](https://github.com/glts/safer-spring-petclinic/blob/b5443b5b8f921739b53e9a604c7cc2b90d25253b/src/main/java/org/springframework/samples/petclinic/web/OwnerController.java#L90).
Blindingly obvious for us but the Checker needs a little help.

```java
        // ...
        if (owner.getLastName() == null) {
            owner.setLastName("");
        }

        Collection<Owner> results = this.clinicService.findOwnerByLastName(owner.getLastName());
        // ...
```

As before, `owner.getLastname` carries the `@Nullable` annotation, but
`findOwnerByLastName` does not accept a null argument. It is true that we’ve
just ruled out this case in the guard block above, but the checker does not
understand the special relationship between the getters and setters. Once we’re
past the `owner.getLastName() == null` guard an assertion that the last name is
now not null is necessary.

I have committed all this in the tenth **commit
[da8d9aa](https://github.com/glts/safer-spring-petclinic/commit/da8d9aa69dd6e72257e0a836361268e797ed79b2)**.

All that remains now are a couple of real bugs, ten to be precise.

Give it a try squashing them yourself or follow me to the discussion on the
[[next page|Bugs-squashed]], before we wrap up.
