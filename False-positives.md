# False positives

We’ve silenced the errors in foreign code. 17 errors remain, and they should all
be in the Pet Clinic’s application code.

Some of these errors may be false positives that we want to dismiss. For this we
have basically two means: suppressing the errors, and assertions.

## Suppressing errors

Scanning over the remaining errors you’ll notice a few saying ‘the constructor
does not initialise fields’. For example,
[`JpaPetRepositoryImpl`](https://github.com/glts/safer-spring-petclinic/blob/27871844b0a323e01405c306df28053067be392c/src/main/java/org/springframework/samples/petclinic/repository/jpa/JpaPetRepositoryImpl.java#L38)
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

Well, we know that in a JPA context an
[`EntityManager`](http://docs.oracle.com/javaee/7/api/javax/persistence/EntityManager.html)
annotated with
[`@PersistenceContext`](http://docs.oracle.com/javaee/7/api/javax/persistence/PersistenceContext.html)
is meant to be
[*injected*](https://docs.oracle.com/javaee/7/tutorial/persistence-intro003.htm#JEETT00682)
during application wiring at start-up. As long as the application is configured
correctly, the application container ensures that `em` holds a reference to an
`EntityManager` at run-time. Unfortunately, the Checker Framework can’t know
this and there is no clean way of expressing it.

In this case, suppressing the error is the best option. We use the JDK’s
[`@SuppressWarnings`](http://docs.oracle.com/javase/8/docs/api/java/lang/SuppressWarnings.html)
annotation and supply the appropriate suppression key as the value (the
[Initialization
Checker](http://types.cs.washington.edu/checker-framework/current/checker-framework-manual.html#initialization-checker)
is part of the Nullness Checker):

```java
    @PersistenceContext
    @SuppressWarnings("initialization")
    private EntityManager em;
```

It is usually a good idea to add a comment about why an `@SuppressWarnings`
annotation (or an `assert`, see in a minute) was thought appropriate in each
instance.

I’ve made this change to all four injected `EntityManager` instances in the
ninth **commit
[`eba849f`](https://github.com/glts/safer-spring-petclinic/commit/eba849fd458f13349fe74fca963d161069fc7156)**.

## Using assertions

Suppressing errors with `@SuppressWarnings` is the right approach in situations
like the above, but there is something blunt about it. It’s good to explore
other means to steer the checker towards the proper reasoning first.

The [`assert`
statement](http://docs.oracle.com/javase/8/docs/technotes/guides/language/assert.html)
is a powerful but underused feature of Java. The purpose of an `assert`
statement is to express some invariant, something known to be the case (unless
the logic is faulty). Because the Checker Framework understands and honours
propositions made with `assert`, it sometimes presents an attractive
alternative to `@SuppressWarnings`.

I find `assert` works best when combined with the
[`-AassumeAssertionsAreEnabled`](http://types.cs.washington.edu/checker-framework/current/checker-framework-manual.html#type-refinement-assertions)
flag. Without this flag, the Checker Framework only considers `assert`
statements that have a special
[`"@AssumeAssertion(...)"`](http://types.cs.washington.edu/checker-framework/current/checker-framework-manual.html#assumeassertion)
string key as the message. Personally, I prefer to forgo this device and simply
assume that assertions are enabled. (I also run all my JVMs with
[`-ea`](http://docs.oracle.com/javase/8/docs/technotes/tools/unix/java.html#BABDJJFI)
but that may be just me.)

Let’s see how it works. Open `JdbcPetRepositoryImpl` on [line
100](https://github.com/glts/safer-spring-petclinic/blob/eba849fd458f13349fe74fca963d161069fc7156/src/main/java/org/springframework/samples/petclinic/repository/jdbc/JdbcPetRepositoryImpl.java#L100).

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

        // line 100:
        List<Visit> visits = this.visitRepository.findByPetId(pet.getId());
```

```
[ERROR] src/main/java/org/springframework/samples/petclinic/repository/jdbc/JdbcPetRepositoryImpl.java:
[100,72] [argument.type.incompatible] incompatible types in argument.
  found   : @Initialized @Nullable Integer
  required: @Initialized @NonNull Integer
```

The checker complains that `pet.getId()` is nullable, but `findByPetId` does not
accept a null argument. Inspecting the code we realise that `pet` at this point
will always be a `Pet` instance populated from the database. Since the ID of a
database record cannot be null, neither can the ID of this `pet`. We can state
this fact about the code with `assert`:

```java
        Integer petId = pet.getId();
        assert petId != null;
        List<Visit> visits = this.visitRepository.findByPetId(petId);
```

The error in `JdbcOwnerRepositoryImpl.loadPetsAndVisits` on [line
112](https://github.com/glts/safer-spring-petclinic/blob/eba849fd458f13349fe74fca963d161069fc7156/src/main/java/org/springframework/samples/petclinic/repository/jdbc/JdbcOwnerRepositoryImpl.java#L112)
is similar.

```java
    public void loadPetsAndVisits(final Owner owner) {
        Map<String, Object> params = new HashMap<>();
        params.put("id", owner.getId());                  // line 112
        // ...
    }
```

What’s the type of the values in the `params` map? Why, it’s
<code><strong>@NonNull</strong> Object</code> of course, and so adding a `null`
value to the map is not allowed. That appears to be the problem here, because
`Owner.getId` is annotated as being `@Nullable`.

Try tracking all incoming calls to `loadPetsAndVisits` in your text editor or
IDE. You’ll find that this method is used only locally (make it `private`), and
on all paths leading to it, `owner` has been populated with an owner from the
database. Again, database primary keys are definitely not null, so again we are
confident that `getId` cannot ever return null:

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
90](https://github.com/glts/safer-spring-petclinic/blob/eba849fd458f13349fe74fca963d161069fc7156/src/main/java/org/springframework/samples/petclinic/web/OwnerController.java#L90).
Blindingly obvious for us but the checker needs a little help.

```java
        if (owner.getLastName() == null) {
            owner.setLastName("");
        }

        Collection<Owner> results = this.clinicService.findOwnerByLastName(owner.getLastName());
```

As before, `Owner.getLastname` carries the `@Nullable` annotation, but
`findOwnerByLastName` does not accept a null argument. Clearly, the `if
(owner.getLastname() == null)` guard block has just ruled out a `null` last
name, but the checker does not understand the special relationship between the
getters and setters. Once we’re past the `owner.getLastName() == null` guard an
assertion that the last name is now not null is necessary.

I have committed all this in the tenth **commit
[4518957](https://github.com/glts/safer-spring-petclinic/commit/4518957082eee611acdac630b005e2b52b84820d)**.

All that remains now is a couple of real bugs. Give it a try squashing them
yourself or follow me to the discussion on the [[next page|Bugs-squashed]],
before we wrap up.
