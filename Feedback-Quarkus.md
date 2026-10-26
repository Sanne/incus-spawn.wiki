# Feedback: Quarkus

Findings from the Quarkus 3.40.1.1 to 4.0.0.Beta1 upgrade, recorded in [#1714](https://github.com/Sanne/incus-spawn/issues/1714) and [PR #1693](https://github.com/Sanne/incus-spawn/pull/1693) (a redo of [#1670](https://github.com/Sanne/incus-spawn/pull/1670)).
The full record is `docs/dev/QUARKUS-4.md` on the `quarkus-4-redo` branch, with single-file Vert.x reproducers in `docs/dev/quarkus-4-repro/`.
Letters (A, B, ...) and codes (Q-\*, V-\*) refer to that record and to #1714.
Nothing here has been filed upstream yet.

## Known upstream issues we wait on

None so far: neither #1714 nor #1693 links an upstream Quarkus, Vert.x or Netty issue.

## Other findings

- **A. Netty 4.2 `SystemTicker.START_TIME` is captured at native image build time** (Q-12).
  A native app on a host with less uptime than the builder refires periodic timers without end; worked around with `--initialize-at-run-time`. ([#1714](https://github.com/Sanne/incus-spawn/issues/1714), [#1693](https://github.com/Sanne/incus-spawn/pull/1693))
- **B. The Vert.x 5 port dropped the async DNS resolver substitution** (Q-1).
  About 1.2 MB of native size in every `quarkus-vertx` app; worked around with `VertxDnsSubstitutions`. ([#1714](https://github.com/Sanne/incus-spawn/issues/1714))
- **C. Jackson 3 databind reaches every Vert.x app** (Q-2, V-P1).
  The `vertx-core` Java21 profile adds it non-optionally, about 18 MB native; worked around with an exclusion. ([#1714](https://github.com/Sanne/incus-spawn/issues/1714))
- **D. `JacksonCodec` (v3) is always registered for reflection** (Q-3).
  About 0.87 MiB native with no JSON in use. ([#1714](https://github.com/Sanne/incus-spawn/issues/1714))
- **E. `io.netty.noUnsafe=true` in native is undocumented, and `allocator-max-order` is inert** under Netty 4.2's adaptive allocator (Q-7, Q-8). ([#1714](https://github.com/Sanne/incus-spawn/issues/1714))
- **F. Vert.x 5 API removals and renames need hand ports**; `quarkus update` recipes could ease them. ([#1714](https://github.com/Sanne/incus-spawn/issues/1714))
- **G. Vert.x 5 behaviour changes that still compile** (V-T1, V-W1 to V-W3): hanging handshakes, SNI lookup on the event loop, dropped pipelined WebSocket frames. ([#1714](https://github.com/Sanne/incus-spawn/issues/1714))
- **H. Jackson naming and BOM order** (Q-5): `quarkus-jackson` is now Jackson 3, and the BOM order mismatches Jackson 2 annotations. ([#1714](https://github.com/Sanne/incus-spawn/issues/1714))
- **I. `quarkus update` does nothing for 3.x to 4.0.0.Beta1** (Q-6), and the Jackson recipe on `main` breaks a `catch`. ([#1714](https://github.com/Sanne/incus-spawn/issues/1714))
- **J. Migration guide gaps** (Q-9, Q-10): no Vert.x 5 or Netty 4.2 section, Jackson 2/3 and several renames missing. ([#1714](https://github.com/Sanne/incus-spawn/issues/1714))
- **L. One unattributed macOS proxy test failure** (`ArtifactCacheProxyTest`), seen once; check whether it recurs before blaming Vert.x 5. ([#1714](https://github.com/Sanne/incus-spawn/issues/1714))
- **Vert.x-only items** V-T2 to V-T6, V-W4 to V-W6 and V-H1 to V-H3 are in `docs/dev/QUARKUS-4.md` and belong to Vert.x. ([#1714](https://github.com/Sanne/incus-spawn/issues/1714))
