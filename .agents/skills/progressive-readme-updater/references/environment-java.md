# Reference: Environment Setup — Java

Use for requests about a Java development environment — JDK version, `JAVA_HOME`, Maven, Gradle,
or an SDK manager like `sdkman`.

## Outline

```
## Environment Setup

### Java

<required JDK version line>

<select / verify the JDK>

<build with Maven or Gradle>
```

## Formatting example (canonical: Maven)

````markdown
## Environment Setup

### Java

Requires **JDK 21+**. Verify your toolchain:

```bash
java -version
echo "$JAVA_HOME"
```

Build and run with Maven:

```bash
./mvnw clean install      # build + run tests
./mvnw spring-boot:run    # run the application
```
````

## Formatting example (Gradle)

````markdown
### Java (Gradle)

Requires **JDK 21+**.

```bash
./gradlew build           # compile + test
./gradlew bootRun         # run the application
```
````

## Formatting example (SDKMAN! toolchain pin)

````markdown
Install the project's JDK with [SDKMAN!](https://sdkman.io/):

```bash
sdk env install          # reads .sdkmanrc
sdk env                  # activate it for this shell
```
````

## Injection rule

- Heading: `## Environment Setup`, with a `### Java` sub-heading.
- Canonical position: **section 4**, after `## Installation` and before `## Usage`.
- If `## Environment Setup` already exists, add or replace the `### Java` block only — leave any
  `### Python` / `### Node.js` siblings untouched.
- Pin the JDK version. Prefer the project's wrapper (`./mvnw` / `./gradlew`) over a global tool.

## Table-of-contents entry

```markdown
- [Environment Setup](#environment-setup)
```
