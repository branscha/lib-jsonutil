# AGENTS.md

Guidance for AI coding agents (and humans) working in this repository.

## Project

`branscha:jsonutil` — a small, zero-dependency Java library of utility methods to
parse/render JSON to/from nested maps, plus path-expression accessors of the form
`mymap.element.arr[5][3].nested`.

- Main code: `src/main/java/branscha/json/JsonUtil.java` (single utility class).
- Tests: `src/test/java/branscha/json/JsonUtilTest.java` (JUnit 4, Mockito for
  mocking `StreamTokenizer` edge cases).

## Build & test

The build is Maven. The project targets **Java 21** (see `maven-compiler-plugin`
with `<release>21</release>` in `pom.xml`).

```bash
mvn clean test      # run the unit tests
mvn clean package   # build the jar into target/
mvn clean install   # build and install into the local repository
```

- Run the tests before committing or pushing; there is no CI pipeline configured
  for this repository.
- The runtime code has **no dependencies** — do not add compile/runtime
  dependencies. JUnit and Mockito are test-scoped only.

## Code conventions

- Keep `JsonUtil` a utility class: `final`, private constructor, static methods
  only.
- Keep existing Javadoc style; every public method is documented.
- Parse error messages use the `JSON00x` code convention (`JSON001`,
  `JSON002`, ...). Reuse existing codes where possible, add a new code when a
  genuinely new error condition is introduced.
- Every source file starts with the MIT license header block. Preserve it in
  new files.
- Follow the existing formatting (4-space indent, braces on all control
  statements).

## Security

These protections are deliberate — do not remove them:

- The parser rejects data nested deeper than `JsonUtil.MAX_PARSE_DEPTH` with a
  `JSON005` error. Without this limit deeply nested input crashes the parser
  with a `StackOverflowError` (denial of service).
- `convertToJson` escapes keys and values through `escapeJson` so special
  characters cannot break the JSON structure (JSON injection). Comments
  (`/ ...`) are not part of JSON and are rejected by the parser.
- Path expressions cap list indexes at `JsonUtil.MAX_LIST_INDEX` to prevent
  memory exhaustion from huge indexes.
- Exception messages truncate the parsed context (`errContext`) so a huge or
  hostile input cannot be echoed wholesale into logs.

## Git workflow

- `master` and `develop` exist; `develop` is kept fast-forwardable with
  `master`. Commit new work on `develop`, or ask which branch to use.
- Do not push unless explicitly asked.
