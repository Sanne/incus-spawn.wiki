# Feedback: Quarkus

Findings from the Quarkus 3.40.1.1 to 4.0.0.Beta1 upgrade, recorded in [#1714](https://github.com/Sanne/incus-spawn/issues/1714) and [PR #1693](https://github.com/Sanne/incus-spawn/pull/1693) (a redo of [#1670](https://github.com/Sanne/incus-spawn/pull/1670)).
The full record is `docs/dev/QUARKUS-4.md` on the `quarkus-4-redo` branch, with single-file Vert.x reproducers in `docs/dev/quarkus-4-repro/`.
Letters (A, B, ...) and codes (Q-\*, V-\*) refer to that record and to #1714.
Nothing here has been filed upstream yet.

Each Quarkus item has two follow-ups for Sanne:
- **Verify:** how to check it on Quarkus `main`, with the smallest reproducer we have.
- **Discuss with the team:** the upstream change we propose, and what it costs.

Unless a line says otherwise, the source checks were made on Quarkus `main` at `03ca97d69d3` (2026-10-26).

## Known upstream issues we wait on

None so far: neither #1714 nor #1693 links an upstream Quarkus, Vert.x or Netty issue.

## Other findings

- **A. Netty 4.2 `SystemTicker.START_TIME` is captured at native image build time** (Q-12).
  A native app on a host with less uptime than the builder fires its timers at once, and refires periodic ones without end.
  In isx a 60-second `vertx.setPeriodic` took the native proxy to 200 worker threads and an `OutOfMemoryError` within seconds.
  Worked around with `--initialize-at-run-time=io.netty.util.concurrent.SystemTicker`. ([#1714](https://github.com/Sanne/incus-spawn/issues/1714), [#1693](https://github.com/Sanne/incus-spawn/pull/1693))
  - **Verify:** the problem is still on `main`.
    `NettySubstitutions` only substitutes `AbstractScheduledEventExecutor.initialNanoTime()` and `defaultCurrentTimeNanos()`, through the run-time-initialized `Holder_io_netty_util_concurrent_ScheduledFutureTask`.
    Netty 4.2 schedules through `getCurrentTimeNanos()`, which calls `Ticker.systemTicker().nanoTime()`, which reads `SystemTicker.START_TIME`.
    Nothing in `NettyProcessor` defers `SystemTicker`, and Netty's own `native-image.properties` still name only the 4.1 class `ScheduledFutureTask`.
    Smallest reproducer: a `quarkus-vertx` app whose startup bean calls `vertx.setPeriodic(60_000, id -> count.incrementAndGet())`, and a plain thread that prints `count` every second.
    Build it native, then run it with the monotonic clock moved back to boot: `sudo unshare -T --monotonic=-$(cut -d. -f1 /proc/uptime) ./target/*-runner`.
    The count climbs at once and keeps climbing, where it should stay at 0 for a minute.
    The same build with `--initialize-at-run-time=io.netty.util.concurrent.SystemTicker` keeps it at 0.
    In CI the same thing happens by chance whenever the runner that runs the binary has been up for less time than the one that built it.
  - **Discuss with the team:** defer `io.netty.util.concurrent.SystemTicker` in `NettyProcessor` with a `RuntimeInitializedClassBuildItem`, as is done for the 4.1 holder.
    The alternative is to substitute `SystemTicker.START_TIME` with the existing holder's value, which keeps one time base for both paths.
    The cost of deferring is one static initializer at startup, which is nothing.
    The 4.1 substitutions are then dead code for scheduling and could go.
    Worth asking for a native test that runs under a shifted monotonic clock, since normal CI only hits this by luck.
    Netty's own `native-image.properties` should list `SystemTicker` too; that is a Netty-side change.

- **B. The Vert.x 5 port dropped the async DNS resolver substitution** (Q-1).
  It costs about 1.2 MB of native size in every `quarkus-vertx` app.
  Worked around with `VertxDnsSubstitutions`. ([#1714](https://github.com/Sanne/incus-spawn/issues/1714))
  - **Verify:** `git grep AddressResolverProvider extensions/vertx` finds nothing on `main`.
    Quarkus still forces `vertx.disableDnsResolver=true` in native (`VertxCoreProcessor`, `addNativeImageSystemProperty`), but Vert.x 5 reads it at run time in `AddressResolverProvider.factory`, so Netty's resolver stays reachable.
    Build any `quarkus-vertx` app native with `-H:+BuildReport` and look for `io.netty.resolver.dns` and `io.netty.handler.codec.dns`.
    Then add a substitution of `AddressResolverProvider.factory` that returns `new DefaultAddressResolverProvider()`, and compare sizes.
  - **Discuss with the team:** restore the substitution in its Vert.x 5 form.
    In native the async resolver is already switched off, so the only loss is a user who overrides the property at run time, and that does not work today either.

- **C. Jackson 3 databind reaches every Vert.x app** (Q-2, V-P1).
  The `vertx-core` Java21 profile adds it non-optionally, about 18 MB native.
  Worked around with an exclusion. ([#1714](https://github.com/Sanne/incus-spawn/issues/1714))
  - **Verify:** on JDK 21 or later, `mvn dependency:tree -Dincludes=tools.jackson.core` on an app with only `quarkus-vertx` shows `jackson-databind` in compile scope.
    `quarkus-vertx` declares it optional, which does not override the transitive one.
  - **Discuss with the team:** exclude it in `quarkus-vertx`, or ask Vert.x to mark the profile's dependencies optional.
    The cost: an app that uses Vert.x JSON data binding (`JsonObject.mapTo` and `mapFrom`) must then add databind itself, which the migration guide should say.

- **D. `JacksonCodec` (v3) is always registered for reflection** (Q-3).
  It costs about 0.87 MiB of native size with no JSON in use. ([#1714](https://github.com/Sanne/incus-spawn/issues/1714))
  - **Verify:** `VertxCoreProcessor` on `main` (around line 117) registers `io.vertx.core.json.jackson.v3.JacksonCodec` unconditionally.
    A native build of an app that never touches Vert.x JSON still links Jackson 3 core, which the build report shows.
  - **Discuss with the team:** register it only when Jackson 3 is on the class path, or behind a reachability condition on Vert.x's JSON classes.
    The cost is a corner case: an app that reaches the codec only reflectively would need to register it itself.

- **E. `io.netty.noUnsafe=true` in native is undocumented, and `allocator-max-order` is inert** under Netty 4.2's adaptive allocator (Q-7, Q-8). ([#1714](https://github.com/Sanne/incus-spawn/issues/1714))
  - **Verify:** `NettyProcessor` sets `io.netty.noUnsafe=true` as a native-image system property (around line 193).
    `quarkus.netty.allocator-max-order` only sets `io.netty.allocator.maxOrder`, which only the pooled allocator reads, and Netty 4.2 defaults to the adaptive one.
    In JVM mode, four 32 MB TLS relays left 68 MB of direct memory with the adaptive allocator against 8 MB pooled.
    The native measurement is still open on our side (D-3).
  - **Discuss with the team:** document `noUnsafe` and why it is set.
    Then pin `io.netty.allocator.type`, or warn when `allocator-max-order` is set while the allocator is adaptive.
    Pinning `pooled` trades the adaptive allocator's throughput for predictable memory; it needs their own benchmarks before choosing.

- **F. Vert.x 5 API removals and renames need hand ports**; `quarkus update` recipes could ease them. ([#1714](https://github.com/Sanne/incus-spawn/issues/1714))
  - **Verify:** the list in #1714 (F) and `docs/dev/QUARKUS-4.md`, "What the upgrade itself changes".
  - **Discuss with the team:** this is part of I.

- **G. Vert.x 5 behaviour changes that still compile** (V-T1, V-W1 to V-W3): hanging handshakes, SNI lookup on the event loop, dropped pipelined WebSocket frames. ([#1714](https://github.com/Sanne/incus-spawn/issues/1714))
  - **Verify:** the reproducers in `docs/dev/quarkus-4-repro/` run against plain Vert.x 5.1.8 (`run.sh`).
  - **Discuss with the team:** these belong to Vert.x; on the Quarkus side they are a "behaviour changes" list for the migration guide (J).

- **H. Jackson BOM order** (Q-5).
  The Jackson 3 BOM is imported before the Jackson 2 one, so `jackson-annotations` resolves to 2.21 while `jackson-databind` 2.22.2 asks for 2.22.
  Separately, `quarkus-jackson` is now the Jackson 3 extension while Jackson 2 is still managed; that is a documentation point (J). ([#1714](https://github.com/Sanne/incus-spawn/issues/1714))
  - **Verify:** with the 4.0.0.Beta1 BOM and `com.fasterxml.jackson.core:jackson-databind`, `mvn dependency:tree -Dincludes=com.fasterxml.jackson.core` shows annotations 2.21.
    The import order is in `bom/application/pom.xml`.
  - **Discuss with the team:** manage `jackson-annotations` explicitly at the version both Jackson lines accept, or swap the imports.
    Jackson 3 also depends on `jackson-annotations` 2.x, so the pinned version has to satisfy both.

- **I. `quarkus update` does nothing for 3.x to 4.0.0.Beta1** (Q-6), and the Jackson recipe on `main` breaks a `catch`. ([#1714](https://github.com/Sanne/incus-spawn/issues/1714))
  - **Verify:** run `quarkus update` toward 4.0 on any 3.x project that uses Vert.x: nothing changes.
    The recipe on `main` covers Jackson only, does not keep Jackson 2 defaults, and rewrites a `catch (IOException)` around a resource close into code that does not compile.
  - **Discuss with the team:** 4.0 recipes for the Vert.x 5 renames (F), the CDI API groupId and the `smallrye-common-vertx-context` rename, plus TODO markers for the behaviour changes (G).
    Recipes cannot make behaviour changes safe, so markers are the honest limit there.

- **J. Migration guide gaps** (Q-9, Q-10): no Vert.x 5 or Netty 4.2 section, Jackson 2/3 and several renames missing. ([#1714](https://github.com/Sanne/incus-spawn/issues/1714))
  - **Verify:** read the 4.0 migration guide for a Vert.x 4 to 5 or Netty 4.2 section, the Jackson 2/3 situation, `SORT_PROPERTIES_ALPHABETICALLY` in the defaults table, and the two renames.
    Q-10: every native build still prints `Warning: Using a deprecated option --enable-url-protocols`, and the `NativeConfig` javadoc still names `jdk-21` builder images.
  - **Discuss with the team:** add those sections, with a pointer to the Vert.x 5 migration guide, and the behaviour-change list from G.
    Dropping `--enable-url-protocols` may need reachability metadata in its place, so it is worth asking what replaces it.

- **Q-4. Other native size growth** (data, not a bug).
  About 1 MiB is Vert.x 5 core, 0.5 MiB FFM support for Netty 4.2's buffer cleaner, 0.7 MiB VarHandle buffer access under `io.netty.noUnsafe=true`, and 0.5 MiB the Quarkus runtime and SmallRye Config 4.
  - **Verify:** compare `-H:+BuildReport` for a minimal `quarkus-vertx` app on 3.x and 4.0.
  - **Discuss with the team:** whether native size per extension is tracked between releases; this list is input for that.

- **Q-11. Reflection-free Jackson outside REST** (suggestion).
  The build-time generated (de)serializers exist only in `quarkus-rest-jackson`, for REST endpoint types.
  - **Verify:** nothing to reproduce.
  - **Discuss with the team:** whether the generator could be offered for an application's own types and `ObjectMapper`s.
    The cost is a public API to maintain.

- **L. One unattributed macOS proxy test failure** (`ArtifactCacheProxyTest`), seen once; check whether it recurs before blaming Vert.x 5. ([#1714](https://github.com/Sanne/incus-spawn/issues/1714))
- **Vert.x-only items** V-T2 to V-T6, V-W4 to V-W6 and V-H1 to V-H3 are in `docs/dev/QUARKUS-4.md` and belong to Vert.x. ([#1714](https://github.com/Sanne/incus-spawn/issues/1714))
