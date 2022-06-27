# Git

## Issues

When creating a new issue, at least add an assignee, a milestone and frontend/backend tag. Further tags and a detailed description are very welcome and make working with issues easier.

## Commits

We decided on using **feature branches**. The master branch should always be functional, as well as the dev branch. When working on a new feature, create and checkout a new branch from dev. Push your commits to this branch. Always pull before pushing in case someone else is working on this branch too. When the feature is complete, merge the dev branch into your feature branch and resolve possible conflicts. Always check for checkstyle violations and resolve them! Then merge the feature branch into dev. You can now delete that branch.

When committing, always refer to the issue you are working on with "#issue-id". Write a descriptive but brief commit message, details should be explained in the referred issue.

# Coding

## General

Just like in the individual assignment:

- Code (class names, variable names, method names) must be written in english
- Purpose and meaning of exception classes must be described
- There must be JavaDoc for all interfaces and declarations in interfaces
- JavaDoc contains information about parameters, return values, possible errors and exceptions
- JavaDoc is written in english
- Naming conventions of the used language/technology must be obeyed
- Names of classes must reflect their purpose (e.g. service, DAO,...)
- Uniform code formatting (indenting, spacing in brackets,...)
- No dead code: delete unused imports and commented code

## Backend
Backend specific coding practises and guidelines can be found here.

### Validation

We will use Jakarta Bean Validation to validate simple attributes of Input Dtos. This is done by annotating fields in Dtos with existing or user-defined annotations. For a list of existing annotations see [here](https://jakarta.ee/specifications/bean-validation/3.0/apidocs/). To then trigger the validation, add the @Valid annotation in front of the parameter dto. See saveArtist in ArtistEndpoint as an example. To write your own annotations and for more information, see this link [here](https://reflectoring.io/bean-validation-with-spring-boot/).

Rekursive validation of Dtos is possible by annotating the dto fields inside a Dto with @Valid.

For more complex validation, it is best to write a custom annotation for each entity (e.g. @ValidApplicationUser). The same principle can then be applied to the service layer, by again marking parameters with @Valid. This will automatically validate the entites and ensure the service layer does not process invalid entities.

Certain issues should not be validated as they can be handled by JPA itself. These include checking wether an entity with the given Id actually exists or checking wether entities that are part of an entity via a relationship actually exist. For example an Artist can have some artworks. We do not know if these exist (after we have just recieved an artistDto) but checking would require unneccesary lookup in the DB. As long as the values for artwork are valid, we can just insert this aritist entity into the DB and then let JPA deal with this issue. In case an artwork for example doesn´t exist, it will violate a foreign key constraint and return an exception.

### Error Handling

It was decided to use RunTimeExceptions and a global error handler as our error handling strategy. The exception handler can be found under java.at.ac.tuwien.sepm.groupphase.backend.endpoint.exceptionhandler. This has the advantage that all exceptions can be handled in one place and then mapped into meaningfull Http exceptions. 

The workflow for throwing exceptions is now as follows. Some code would be written and at some point an exception would occur. When dealing with custom exceptions, it is necessary to define a method in the exception handler for this type. An example can be found for the NotFoundException. 

When there is a need to send a custom response for already predefined exceptions, we need to override the corresponding ResponseEntityExceptionHandler method. An example for this can be seen with the MethodArgumentNotValid or ConstrainViolation Exception.

Make sure to include the correct HTTP Status code and return an appropriate error message to the frontend. This has the advantage, that no further error message handling or formatting is necessary in the frontend.

### Logging

In every class of endpoint, service or persistence layer, the logger is defined by putting @Slf4j above class or interface declaration. Just like in the individual assignment, choose appropriate loglevels. All methods in the mentioned layers must be logged like `log.info("Example msg " + example.toString)` with a meaningful but short message.

### Entities/DTOs

- Ids are saved as Long (big l)
- Attribute names must reflect their content - not only what's in them but in which form: an array of arwork IDs should be named `artworksIds`, an array of artwork DTOs should be named `artworksDtos`. If in toString only the IDs of `artworksDtos` are needed, write `"artworksDtosIds=" + ...`
- Nullable attributes must be nullchecked in toString before calling `attribute.getId()` or similar
- Parts of the class are ordered from top to bottom as follows: declarations, constructor, toString, hashcode, equals

### Endpoints

- Parts of the class are ordered from top to bottom as follows: declarations, constructor, getAll, getByCriteria, post, put, delete
