# First run

Maven likes to talk, so expect a fair bit of output produced by `mvn -Pchecker
compile`. Here comes the first batch of diagnostics.

## Annotating possible `null` references

Scroll upwards over the verbose output for a bit, and there is this:

```
...
[INFO] -------------------------------------------------------------
[ERROR] COMPILATION ERROR :
[INFO] -------------------------------------------------------------
[ERROR] src/main/java/org/springframework/samples/petclinic/model/NamedEntity.java:
[30,8] [initialization.fields.uninitialized] the constructor does not initialize fields: name
[ERROR] src/main/java/org/springframework/samples/petclinic/model/BaseEntity.java:
[30,8] [initialization.fields.uninitialized] the constructor does not initialize fields: id
[ERROR] src/main/java/org/springframework/samples/petclinic/model/Pet.java:
[49,8] [initialization.fields.uninitialized] the constructor does not initialize fields: birthDate, type, owner, visits
[ERROR] src/main/java/org/springframework/samples/petclinic/model/Owner.java:
[46,8] [initialization.fields.uninitialized] the constructor does not initialize fields: address, city, telephone, pets
[ERROR] src/main/java/org/springframework/samples/petclinic/model/Owner.java:
[137,16] [return.type.incompatible] incompatible types in return.
  found   : null
  required: @Initialized @NonNull Pet
...
...
[INFO] 18 errors
[INFO] ------------------------------------------------------------------------
[INFO] BUILD FAILURE
[INFO] ------------------------------------------------------------------------
```

The checker found 18 errors.

The ones at the top seem quite similar. ‘Named entity’, ‘pet’, ‘owner’ ... these
are the entities from the domain model of the Pet Clinic.

Open the class in the first error message,
[`NamedEntity`](https://github.com/glts/safer-spring-petclinic/blob/71fe12968d3f90fbf9759f4edcc7852ea24a134f/src/main/java/org/springframework/samples/petclinic/model/NamedEntity.java#L30).
The message says that the constructor doesn’t initialise the field `name`. That
is true, but why is this a problem?

```java
@MappedSuperclass
public class NamedEntity extends BaseEntity {

    @Column(name = "name")
    private String name;

    public String getName() {
        return this.name;
    }

    public void setName(String name) {
        this.name = name;
    }

}
```

Recall that the Checker Framework assumes unannotated references to be non-null
by default. The ‘name’ field is implicitly of type `@NonNull String name`.

A field can only be `@NonNull` if it is initialised to some non-null value. That
doesn't happen here.

```java
NamedEntity noNameEntity = new NamedEntity();
```

`noNameEntity` will always have `name` set to null, making the `@NonNull`
assumption incorrect. So, `name` is really `@Nullable` and we must make that
explicit.

```java
    @Column(name = "name")
    @Nullable
    private String name;
```

Mutable fields like this one often come with getters and setters. If the field
may be null, the getter may return null, and the setter may accept null (run the
checker again to see if this reasoning is right).

Again, we make explicit that these references may be `null`.

```java
    @Nullable public String getName() {
        return name;
    }

    public void setName(@Nullable String name) {
        this.name = name;
    }
```

By the way, for very short one-line methods like these I like putting the
annotation inline, this is just a matter of taste.

## Iterate

Even on a small project like this one running the Checker takes time. When there
are many similar errors, addressing them as a batch speeds things up.

Try annotating all the entities in `org.springframework.samples.petclinic.model`
in the same way. This amounts to annotating

*   fields
*   getters
*   setters

as `@Nullable`. I have committed my changes in **commit
[`55f641c`](https://github.com/glts/safer-spring-petclinic/commit/55f641cbf6d6cee7c809421e2863978da2370e78)**.

As a side note on good design, When designing value classes like these it is
usually best to make them immutable.

Moving on. The annotation work we had to do on the entities was quite big, but
relax: this was already the bulk of `@Nullable` annotations in this tutorial.

Run the checker again – `mvn -Pchecker compile` – ...
