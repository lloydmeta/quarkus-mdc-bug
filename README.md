# quarkus-mdc-bug

[![Build and Test](https://github.com/lloydmeta/quarkus-mdc-bug/actions/workflows/build.yml/badge.svg?branch=main)](https://github.com/lloydmeta/quarkus-mdc-bug/actions/workflows/build.yml)

Behaviour monitor for [quarkusio/quarkus#51808](https://github.com/quarkusio/quarkus/issues/51808): MDC entries put by a `@PreMatching` JAX-RS request filter must still be on the access log record after a `@WithSpan` method has run during the request.  The tests assert the desired behaviour, so a green build means the behaviour holds on the Quarkus version in `build.gradle.kts`.

## What the tests guard

`MdcCaptureTest` captures the `io.quarkus.http.access-log` record in memory and checks the MDC copied onto it:

* `request.filter.field` (a `String`) and `request.filter.non_string_field` (a `Map`, compared by type as well as value), put by `ReqRespFilter` on the request path
* `response.filter.field`, put by `ReqRespFilter` on the response path

Each check runs against three endpoints:

* `/v1/greeting/hello`: `@Authenticated`, so `SleepAuthMechanism#authenticate` (annotated `@WithSpan`) runs
* `/v1/greeting/hello-unauthed-calling-service`: calls `GreetingService#processGreeting` (annotated `@WithSpan`)
* `/v1/greeting/hello-unauthed`: control, no `@WithSpan` method runs (the endpoint is not `@Authenticated` and `quarkus.http.auth.proactive=false`, so the auth mechanism is not invoked)

`GreetingResourceTest` is a smoke test for the endpoints.

## Current status

Fixed upstream.  All tests pass on Quarkus 4.0.2 (local run and CI).

The regression shipped in 3.30.5 and was fixed in two steps:

* [quarkusio/quarkus#51844](https://github.com/quarkusio/quarkus/pull/51844) (milestone 3.30.7) carries non-tracing MDC entries over when the Vert.x MDC is reinitialised, which closed quarkusio/quarkus#51808
* [quarkusio/quarkus#52137](https://github.com/quarkusio/quarkus/pull/52137) (milestone 3.30.8, fixes [#52138](https://github.com/quarkusio/quarkus/issues/52138)) keeps non-`String` MDC values as their original type instead of converting them to `String`

Local runs with the `io.quarkus` Gradle plugin and `quarkus-bom` both set to the listed version:

| Quarkus | Result | Failing tests |
|---|---|---|
| 3.30.4 | pass | none |
| 3.30.5 | fail | the two request-filter tests on `@WithSpan` paths: `request.filter.field` is missing |
| 3.30.6 | fail | same as 3.30.5 |
| 3.30.7 | fail | same two tests: `request.filter.field` is present, but `request.filter.non_string_field` is a `String` instead of a `Map` |
| 3.30.8 | pass | none |
| 3.31.1 | pass | none |
| 4.0.2 | pass | none |

There is no `quarkus-bom` 3.31.0 on Maven Central, so 3.31.1 is the first 3.31.x platform release.  Both fixes are cherry-picked onto the 3.30.8 and 3.31.1 tags.  On 4.x the carry-over code they added to `VertxMDC#reinitializeVertxMdc` is gone: the OpenTelemetry extension's Vert.x 5 migration in [quarkusio/quarkus#53832](https://github.com/quarkusio/quarkus/pull/53832) (commit [`58b28f6bc3`](https://github.com/quarkusio/quarkus/commit/58b28f6bc345841bc4a6375668e7d3dcc5e311a5)) replaced it with removing only the tracing keys from the context's MDC map in place (see `VertxMDC.java` at the [4.0.2 tag](https://github.com/quarkusio/quarkus/blob/4.0.2/extensions/vertx/runtime/src/main/java/io/quarkus/vertx/core/runtime/VertxMDC.java)).  On 4.x the tests therefore guard that newer implementation, not the original fix code.

## Reading CI

* green: request and response filter MDC entries survive `@WithSpan` methods on the Quarkus version in `build.gradle.kts`
* red only in `unauthedEndpoint_shouldHaveExpectedMdcFields_fromRequestFilter` (the control, no `@WithSpan` method runs): a request filter MDC entry is missing or has the wrong type without any `@WithSpan` method running, so the cause is not the `@WithSpan` path described in quarkusio/quarkus#51808 and quarkusio/quarkus#52138 (inferred: this test passed on 3.30.5 to 3.30.7, where both bugs were present)
* red in a `MdcCaptureTest` `fromRequestFilter` test on a `@WithSpan` path (`authedEndpoint_...` or `unauthedEndpointCallingService_...`): likely a regression of quarkusio/quarkus#51808 or quarkusio/quarkus#52138; the assertion message prints the MDC seen on the access log record, and comparing it with the 3.30.5 and 3.30.7 rows above shows which one
* red in a `MdcCaptureTest` `fromResponseFilter` test: an MDC regression on the response path, which neither upstream issue covers
* red anywhere else (compilation, dependency resolution, `GreetingResourceTest`): probably a build or upgrade problem rather than this bug

Keep `quarkus-bom` and the `io.quarkus` plugin on the same version so CI tests one Quarkus release.  Dependabot has bumped `quarkus-bom` but never the plugin: its Gradle parser only reads plugin versions written as `id("...") version "..."` ([file_parser.rb](https://github.com/dependabot/dependabot-core/blob/main/gradle/lib/dependabot/gradle/file_parser.rb)), and the plugin used the `.version("...")` form, so it stayed on 3.31.1 while the BOM moved to 4.0.1.  The plugin now uses the infix form.  Inferred, not yet observed: Dependabot will open plugin bumps from now on, as a separate PR from the BOM bump.

## Running locally

```shell
./gradlew test
```

To check another version, set the `io.quarkus` plugin and `quarkus-bom` versions in `build.gradle.kts` to the same value.  Releases before 3.31.0 have no `io.quarkus:quarkus-junit` artifact, so use `io.quarkus:quarkus-junit5` there.
