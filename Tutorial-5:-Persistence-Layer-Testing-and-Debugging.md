_NOTE_: This is only a _brief_ summary of what was covered in tutorial 5. More detailed notes will be posted soon for all the tutorials.

# Debugging
## Setup
I _highly_ recommend enabling full stack traces for failed tests. This will provide you with much more useful error messages. Add the following snippet to the `test` task in `build.gradle`:
```
testLogging {
    exceptionFormat "full"
}
```
See the `main` branch of this repo for an example.

When a test fails, it's usually useful to scan the stack trace from bottom to top and focus on the "Caused by" parts.

## Common Errors
- Missing or badly-formatted data in `application.properties`. You need a database driver, the URL of an existing database, a username, and a password. The database URL is particularly easy to mess up: it needs to follow the format `jdbc:postgresql://localhost:port/database_name`.
- Using reserved keywords for class names (e.g., `User`). This will result in a nasty SQL syntax error.
- Incorrectly named repository methods. For example, if you have a property `eventName` and you call your repository method `findEventByName()`, Spring will complain that there's no property `name`.
- Missing annotations. For example, if you forget an `@Id` annotation, Spring will complain that there's no unique identifier for your class.