# False positives

We have silenced the errors to do with (unannotated) library usage.

However, some of the errors reported in our own code may also be
false positives that we want to dismiss. For this we have mostly two
means: suppressing the errors, and assertions.

## Suppressing errors

Scanning over the remaining errors you'll notice a few
`[initialization.fields.uninitialized] the constructor does not initialize fields`
errors. For example, `JpaPetRepositoryImpl` appears not to initialise the `em` field.

```java
@Repository
public class JpaPetRepositoryImpl implements PetRepository {
    @PersistenceContext
    private EntityManager em;

    @Override
    public Pet findById(int id) {
        return em.find(Pet.class, id);
    }

    ...
}
```

Indeed, `em` is not initialised, but it must also be non-null or else the call to
`em.find` could never succeed.

talk about dependency injection
`@SuppressWarnings("initialization.fields.uninitialized")` on the class

## Using assertions

...