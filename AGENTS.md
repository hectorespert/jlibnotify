# AGENTS.md

Guidance for AI coding agents working in this repository.

## What this is

`es.blackleg:jlibnotify` is a small Java 8 library that wraps the native GNOME
[libnotify](https://developer.gnome.org/libnotify/) C library through
[JNA](https://github.com/java-native-access/jna), so JVM applications can raise desktop
notifications on Linux. It is published to Maven Central and consumed by external projects
(NetBeans Native Notifications, MediathekView), so the public API in
`es.blackleg.jlibnotify` is effectively frozen — adding to it is fine, changing or removing
from it is a breaking change for downstream users.

## Build and test

The Maven wrapper is checked in; always use `./mvnw`.

```bash
./mvnw verify                 # full build: unit tests + integration tests + sources/javadoc jars + coverage
./mvnw test                   # unit tests only (Surefire, *Test classes)
./mvnw verify -DskipITs       # skip the native-dependent integration tests
./mvnw verify -DskipPitest    # skip the mutation analysis
./mvnw verify site            # build and generate the Maven site, in one invocation (as CI does)
./mvnw clean                  # also cleans the generated .flattened-pom.xml
```

Running a single test:

```bash
./mvnw test -Dtest=DefaultJLibnotifyTest
./mvnw test -Dtest=DefaultJLibnotifyTest#testInit
./mvnw verify -Dit.test=JLibnotifyLoaderIT     # single integration test (Failsafe)
```

### Integration tests need a real libnotify

`*IT` classes load `libnotify.so.4` through JNA and will fail anywhere the shared library is
absent — including macOS and Windows. CI installs `libnotify4` and `libnotify-bin` on
ubuntu-latest before building. On a non-Linux machine, run `./mvnw test` (or `verify -DskipITs`)
and rely on CI for the integration layer; the repo also ships a `.devcontainer` (Java 21) for a
Linux environment.

Several assertions in `JLibnotifyIT` (server info, server capabilities, showing a notification)
are `@Ignore`d because they need a live D-Bus notification daemon, which headless CI does not have.

## Architecture

Four layers, top to bottom:

1. **Public API** — `es.blackleg.jlibnotify.*`: the interfaces `JLibnotifyLoader`,
   `JLibnotify`, `JLibnotifyNotification`, `ServerInfo`, plus the checked exception hierarchy
   `JLibnotifyException` → `JLibnotifyLoadException` / `JLibnotifyInitException`. Consumers should
   only ever touch these types plus `DefaultJLibnotifyLoader.init()`.
2. **Implementations** — `es.blackleg.jlibnotify.core.*`: `Default*` classes implementing the
   interfaces above, plus `BasicServerInfo` and `ServerCapabilitiesReader`.
3. **JNA binding** — `es.blackleg.jlibnotify.jna.NativeLibnotify`: a `com.sun.jna.Library`
   interface whose methods mirror the C symbols one-for-one (`notify_init`,
   `notify_notification_new`, …). Method names deliberately keep C snake_case; do not rename them.
4. **Native libnotify** itself.

### Entry point and object flow

`DefaultJLibnotifyLoader.init().load()` is the only documented way in. `load()` builds a JNA
`DefaultTypeMapper` with an `EnumConverter` for `GBoolean`, calls `Native.load("libnotify.so.4", …)`,
and wraps the result in a `DefaultJLibnotify`. Any `Throwable` from that (including
`UnsatisfiedLinkError`) is translated into a checked `JLibnotifyLoadException` — that
catch-Throwable is intentional, since native loading failures are `Error`s, not `Exception`s.

From there: `init(appName)` → `createNotification(summary, body, icon)` returns a
`DefaultJLibnotifyNotification` holding the raw `Pointer` from `notify_notification_new`, and every
`show`/`update`/`close` call is delegated straight to the native pointer. Finish with `unInit()`.

### Two conventions that matter

- **`GBoolean` instead of `boolean`.** libnotify returns C `gboolean`; JNA maps it via the enum
  `GBoolean { FALSE, TRUE }` (ordinal-based, so the declaration order is load-bearing) registered
  through the type mapper in the loader. Native-facing methods must return `GBoolean`, and
  implementations compare with `== GBoolean.FALSE` / `== GBoolean.TRUE` before converting to Java
  `boolean` at the API boundary.
- **`ServerCapabilitiesReader` walks a GList by hand.** `notify_get_server_caps()` returns a raw
  `Pointer` to a `GList`; `DefaultServerCapabilitiesReader` reads it as a pointer array where index 0
  is the string payload and index 1 is the `next` node. This is the one place doing manual native
  memory traversal — it is deliberately isolated behind an interface so `DefaultJLibnotify` stays
  testable.

### Testing strategy

Unit tests substitute `NativeLibNotifyMock` (`src/test/java/es/blackleg/jlibnotify/test/`), a pure-Java
implementation of the `NativeLibnotify` interface, so no native library is required. It has magic
inputs — passing the app name `"failOnInit"` makes `notify_init` return `GBoolean.FALSE`, which is how
the failure path is exercised. Extend that mock rather than introducing a mocking framework; there is
no Mockito on the classpath.

Tests are written against the **JUnit 4** API (`org.junit.Test`, `@Before`, `@Ignore`) and run on the
JUnit Platform via `junit-vintage-engine` (the POM tracks the JUnit 6 BOM). Assertions use AssertJ (`assertThat(...)`). Match the
existing style in new tests rather than mixing in JUnit 5 annotations.

### Mutation testing

PIT runs at `verify` (`pitest-maven`, goal `mutationCoverage`) and writes `target/pit-reports`,
which the `report` goal then publishes to the site. Two settings matter:

- `targetTests` is pinned to `es.blackleg.jlibnotify.*Test`. Without it PIT also picks up the
  `*IT` classes, and since they cannot pass without a real `libnotify.so.4` it aborts the whole
  run with *"tests did not pass without mutation"* — mutation testing requires a green suite.
  Mutation coverage therefore reflects the unit tests only.
- `testStrengthThreshold` is `100` and there is deliberately **no** `mutationThreshold`. Test
  strength counts only mutations on lines the tests actually execute, so the rule is "whatever the
  tests touch, they must assert on"; the classes with no unit tests at all (the loader, the
  capabilities reader) drag the mutation score down but are JaCoCo's business, not PIT's. Dropping
  a single assertion from a covered test drops the score below 100 and fails the build.

At the time it was added the numbers were 28 mutations, 7 killed (25%), 21 uncovered, test
strength 100%. Killing the uncovered ones means writing unit tests around `NativeLibNotifyMock`,
not touching the PIT configuration.

## Versioning and release

The POM uses Maven CI-friendly versions: `${revision}${sha1}${changelist}`, defaulting to
`1.0.1-SNAPSHOT`, resolved at build time by `flatten-maven-plugin` into `.flattened-pom.xml`
(git-ignored and regenerated by every build — it is what gets published, but never edit or commit
it). Releases are cut by creating a GitHub Release; `.github/workflows/publish.yml` then runs
`./mvnw deploy -P release -Drevision=$GITHUB_REF_NAME -Dchangelist=`, which GPG-signs and publishes to
Maven Central via the Sonatype central plugin, and deploys the Maven site to GitHub Pages. **Never
bump a version by editing `<version>`** — the tag name is the version.

## Conventions

- Java 8 source/target (`maven.compiler.source/target` = `1.8`), even though CI builds on JDK 21.
  No lambdas-only APIs, no `var`, no `List.of` — stay inside the Java 8 language and library surface.
- Every source file starts with the Apache 2.0 license header and carries an `@author Hector Espert`
  javadoc tag. Copy the header from a neighbouring file when adding one.
- **Javadoc is enforced.** The javadoc plugin runs with `doclint` set to `all` and
  `failOnWarnings`, so a missing `@param`, a broken `{@link}` or an undocumented public member
  fails the build. Every package also has a `package-info.java`. Run `./mvnw clean javadoc:javadoc`
  after touching comments — without `clean` the plugin skips regeneration and reports nothing.
- The site reports come from the `<reporting>` section: Javadoc, the cross-referenced sources
  (JXR), the Surefire/Failsafe test results, the JaCoCo coverage, the PIT mutation coverage and the
  japicmp API compatibility report. Most of them read what the build left in `target`, and
  japicmp (0.24 onwards) also resolves the project's own artifact for its classpath, which Maven
  only serves from the reactor of the invocation that packaged it or from the local repository.
  So run `verify site` as one command, as CI does: a separate `mvnw site` after `verify` fails on
  japicmp with `Could not find artifact es.blackleg:jlibnotify:jar:<version>` unless the jar was
  installed, and on a clean checkout it also silently omits the test and coverage reports. Do not
  paper over it with japicmp's `ignoreMissingNewVersion`: it would also skip the comparison
  silently when the built jar is missing. The release build is unaffected, since `deploy`
  installs the jar before its `site` step.
  `-DskipPitest` and `site` in the same command fail the same way: PIT's report mojo aborts the
  whole site when `target/pit-reports` is missing, rather than skipping itself.
- **The Checkstyle ruleset in `checkstyle.xml` encodes the conventions of this file**, not a general
  purpose style: the licence header, the `@author` tag, the four space indentation, the absence
  of wildcard imports and three spacing rules, plus a few correctness checks. Keep it that way — a violation should always
  mean a real departure from the project style. It covers the test sources too, reports at severity
  `warning` and does not fail the build; the tree is at zero violations, so anything the report
  shows is new.
- **CycloneDX writes an SBOM** at `package`, so `verify` and `deploy` both produce it. It needs
  `skipNotDeployed` set to `false`: that parameter defaults to `true`, and the release profile hands
  deployment to `central-publishing-maven-plugin`, which disables the standard deploy plugin — so
  CycloneDX read the release build as a module that is not deployed and skipped itself, logging
  `Skipping CycloneDX goal, because module skips deploy`. 1.3.2 went to Maven Central without an
  SBOM because of it. Reproduce with `-Dmaven.deploy.skip=true`. It is not a
  site report: it attaches `-cyclonedx.xml` and `-cyclonedx.json` as artifacts, which the release
  deploys to Maven Central next to the jar, the sources and the javadoc, signed by the same GPG key.
  It records that the two JNA dependencies are dual licensed, LGPL-2.1-or-later and Apache-2.0, so a
  consumer can see the whole chain is available under Apache-2.0. Its two schema validation warnings
  are noise from the JSON validator; the BOM is written and validated regardless.
- **Taglist lists the open work** — `TODO`, `FIXME` and `XXX`, in the main and test sources. There
  is exactly one today, in `DefaultJLibnotifyNotification.show()`, about capturing the native error
  instead of throwing a bare `RuntimeException`.
- **SpotBugs runs at max effort and low threshold**, tests included, filtered by
  `spotbugs-exclude.xml`. That filter is only for what does not apply to a native binding — today a
  single entry, the pointer `DefaultJLibnotifyNotification` has to hold. Real findings are left
  visible: the four `THROWS_METHOD_THROWS_RUNTIMEEXCEPTION` are the bare `RuntimeException` that
  `getServerInfo`, `show`, `update` and `close` throw, the same gap the TODO in `show()` records.
  Do not silence those; fixing them means changing the exceptions the public API declares.
  Note SpotBugs cannot read Java 25 class files, so run it on the JDK 21 CI uses, or on 17.
- **Apache RAT audits the licence headers** of every file, not just the `.java` ones Checkstyle
  covers. Two traps worth knowing: RAT excludes any directory named `core` by default, meant for
  Unix core dumps, which silently skipped the whole `es.blackleg.jlibnotify.core` package until an
  `inputInclude` brought it back; and its configuration lives in `<reporting>`, so running
  `rat:check` from the command line ignores it and reports a different set of files than the site
  does. Prose and IDE files are excluded; the XML the project owns carries the header.
- **japicmp compares the built jar against the latest release**, so it reports what a consumer
  upgrading from the published version would see. The baseline is the `japicmp.baseline` property,
  `RELEASE` by default — the newest version in the repository, which is the right answer for local
  and PR builds. It is *not* the right answer during a release: `deploy` installs the version being
  released before `site` runs, so `RELEASE` resolves to it and the report compares the jar against
  itself, which is what the 1.3.2 site shipped. `publish.yml` therefore resolves the newest release
  tag below the one being built and passes it explicitly. A version range like `(,1.3.2)` does not
  work here — japicmp resolves the artifact directly, without range resolution. It only produces the HTML report; its XML, diff and markdown outputs are switched off so they
  do not end up published alongside the site. It does not fail the build yet — turning on
  `breakBuildOnBinaryIncompatibleModifications` would make the frozen public API enforceable.
- The site pages live in `src/site/markdown` and its menus in `src/site/site.xml` (Doxia 2 format,
  root element `<site>`, banner and menu names are attributes). Links to hosts already used by the
  project `<url>` get relativised by Doxia, so check generated hrefs after adding one.
- 4-space indent, no wildcard imports, fields `private final` and constructor-injected.
- Dependency bumps arrive as monthly Dependabot PRs; that is the normal shape of commits on `master`.
