<div align="center">

<h1>Awesome Rust Packages</h1>

<p>A curated list of Rust crates, tools, and resources.</p>

<p>
  <a href="https://github.com/coffeeinit/awesome-rust/actions">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/github/ci/coffeeinit/awesome-rust.svg?variant=secondary&size=sm&mode=dark" />
      <img alt="CI" src="https://shieldcn.dev/github/ci/coffeeinit/awesome-rust.svg?variant=secondary&size=sm&mode=light" />
    </picture>
  </a>
  <a href="https://github.com/coffeeinit/awesome-rust/releases">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/github/release/coffeeinit/awesome-rust.svg?variant=secondary&size=sm&mode=dark" />
      <img alt="Latest release" src="https://shieldcn.dev/github/release/coffeeinit/awesome-rust.svg?variant=secondary&size=sm&mode=light" />
    </picture>
  </a>
  <a href="https://github.com/coffeeinit/awesome-rust/blob/main/LICENSE">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/github/license/coffeeinit/awesome-rust.svg?variant=secondary&size=sm&mode=dark" />
      <img alt="License" src="https://shieldcn.dev/github/license/coffeeinit/awesome-rust.svg?variant=secondary&size=sm&mode=light" />
    </picture>
  </a>
  <a href="https://github.com/coffeeinit/awesome-rust/stargazers">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/github/stars/coffeeinit/awesome-rust.svg?variant=secondary&size=sm&mode=dark" />
      <img alt="Stars" src="https://shieldcn.dev/github/stars/coffeeinit/awesome-rust.svg?variant=secondary&size=sm&mode=light" />
    </picture>
  </a>
  <a href="https://github.com/coffeeinit/awesome-rust/commits">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/github/last-commit/coffeeinit/awesome-rust.svg?variant=secondary&size=sm&mode=dark" />
      <img alt="Last commit" src="https://shieldcn.dev/github/last-commit/coffeeinit/awesome-rust.svg?variant=secondary&size=sm&mode=light" />
    </picture>
  </a>
</p>

</div>

---

Rust crates worth knowing, grouped by what you are trying to build. Standard library is preferred where it is good enough; third-party crates are listed when they clearly earn their place. Contributions are welcome: see [Contributing](#contributing).

## Contents

- [Web Frameworks & Routers](#web-frameworks--routers)
- [Laravel-Style Rust](#laravel-style-rust)
- [HTTP Clients & Networking](#http-clients--networking)
- [API: GraphQL, gRPC, OpenAPI](#api-graphql-grpc-openapi)
- [Databases & Drivers](#databases--drivers)
- [ORMs & Query Builders](#orms--query-builders)
- [Migrations](#migrations)
- [Caching & Redis](#caching--redis)
- [Messaging & Queues](#messaging--queues)
- [Background Jobs & Scheduling](#background-jobs--scheduling)
- [Authentication & Security](#authentication--security)
- [CLI & TUI](#cli--tui)
- [Configuration](#configuration)
- [Logging & Observability](#logging--observability)
- [Error Handling](#error-handling)
- [Validation](#validation)
- [Serialization](#serialization)
- [Concurrency, Async & Utilities](#concurrency-async--utilities)
- [Testing](#testing)
- [Templates & Frontend](#templates--frontend)
- [Real-time & WebSockets](#real-time--websockets)
- [Files, Storage & Cloud](#files-storage--cloud)
- [Email & Notifications](#email--notifications)
- [Geospatial](#geospatial)
- [AI, LLMs & MCP](#ai-llms--mcp)
- [Search & Payments](#search--payments)
- [Self-Hosted Apps & Tools Built with Rust](#self-hosted-apps--tools-built-with-rust)
- [From Zerodha Tech](#from-zerodha-tech)
- [DevOps & Infrastructure](#devops--infrastructure)
- [Dev Tools & Linters](#dev-tools--linters)
- [Embedded, Systems & Game Dev](#embedded-systems--game-dev)
- [Resources](#resources)
- [Contributing](#contributing)

## Web Frameworks & Routers

- [axum](https://github.com/tokio-rs/axum) - Ergonomic, modular web framework built on Tokio, Tower, and Hyper.
- [actix-web](https://github.com/actix/actix-web) - Powerful, fast web framework.
- [Rocket](https://github.com/rwf2/Rocket) - Type-safe, ergonomic web framework.
- [poem](https://github.com/poem-web/poem) - Full-featured, easy-to-use framework with OpenAPI support.
- [salvo](https://github.com/salvo-rs/salvo) - Simple, powerful web framework.
- [warp](https://github.com/seanmonstar/warp) - Composable filter-based web framework.
- [hyper](https://github.com/hyperium/hyper) - Fast, correct HTTP implementation.
- [tower](https://github.com/tower-rs/tower) - Modular middleware and service abstractions.
- [tower-http](https://github.com/tower-rs/tower-http) - HTTP-specific Tower middleware.
- [tide](https://github.com/http-rs/tide) - Minimal async framework (async-std).
- [rouille](https://github.com/tomaka/rouille) - Synchronous micro web framework.
- [pavex](https://github.com/LukeMathWalker/pavex) - Compile-time web framework toolkit.
- [Leptos](https://github.com/leptos-rs/leptos) - Full-stack, isomorphic web framework with fine-grained reactivity.
- [Dioxus](https://github.com/DioxusLabs/dioxus) - Full-stack UI for web, desktop, and mobile.
- [Yew](https://github.com/yewstack/yew) - Component-based WebAssembly frontend framework.
- [Sycamore](https://github.com/sycamore-rs/sycamore) - Reactive WebAssembly frontend library.

## Laravel-Style Rust

Batteries-included frameworks for people who like the Laravel (or Rails/Django) developer experience: generators, ORM, migrations, queues, mailers, auth, and a CLI. Rust has no direct Laravel port, so these are the closest.

- [Loco](https://github.com/loco-rs/loco) - Rails-inspired, batteries-included framework on Axum and SeaORM: generators, migrations, background workers, mailers, auth, and a CLI. The closest to Laravel in Rust.
- [Cot](https://github.com/cot-rs/cot) - Django-inspired web framework with ORM, admin, and project scaffolding.
- [Rust on Nails](https://github.com/rust-on-nails/rust-on-nails) - Opinionated full-stack architecture and starter (Axum, Postgres, Dioxus SSR).
- [Rocket](https://github.com/rwf2/Rocket) - Batteries-included feel with typed routing, forms, and fairings.
- [cargo-generate](https://github.com/cargo-generate/cargo-generate) - Project scaffolding from templates.

### Laravel concept -> Rust equivalent

| Laravel | Rust option |
| --- | --- |
| Artisan | [clap](https://github.com/clap-rs/clap), Loco's CLI |
| Eloquent | [SeaORM](https://github.com/SeaQL/sea-orm), [Diesel](https://github.com/diesel-rs/diesel), [toasty](https://github.com/tokio-rs/toasty) |
| Query builder | [SeaQuery](https://github.com/SeaQL/sea-query), [sqlx](https://github.com/launchbadge/sqlx), [sea-query](https://github.com/SeaQL/sea-query) |
| Migrations | [sea-orm-migration](https://github.com/SeaQL/sea-orm), [refinery](https://github.com/rust-db/refinery), [diesel_migrations](https://github.com/diesel-rs/diesel) |
| Queues / Horizon | [apalis](https://github.com/geofmureithi/apalis), [sidekiq-rs](https://github.com/film42/sidekiq-rs), [fang](https://github.com/ayrat555/fang) |
| Task scheduling | [tokio-cron-scheduler](https://github.com/mvniekerk/tokio-cron-scheduler), [cron](https://github.com/zslayton/cron) |
| Blade | [askama](https://github.com/askama-rs/askama), [maud](https://github.com/lambda-fairy/maud), [Tera](https://github.com/Keats/tera), [minijinja](https://github.com/mitsuhiko/minijinja) |
| Form requests / validation | [validator](https://github.com/Keats/validator), [garde](https://github.com/jprochazk/garde) |
| Collections | `Iterator` (stdlib), [itertools](https://github.com/rust-itertools/itertools) |
| Sanctum / Passport | [jsonwebtoken](https://github.com/Keats/jsonwebtoken), [oauth2](https://github.com/ramosbugs/oauth2-rs) |
| Socialite | [openidconnect](https://github.com/ramosbugs/openidconnect-rs), [oauth2](https://github.com/ramosbugs/oauth2-rs) |
| Gates and Policies | [casbin-rs](https://github.com/casbin/casbin-rs), [oso](https://github.com/osohq/oso) |
| Mail | [lettre](https://github.com/lettre/lettre) |
| Storage (Flysystem) | [object_store](https://github.com/apache/arrow-rs-object-store), [opendal](https://github.com/apache/opendal) |
| Cache | [moka](https://github.com/moka-rs/moka), [redis-rs](https://github.com/redis-rs/redis-rs) |
| Events | [tokio::sync::broadcast](https://docs.rs/tokio/latest/tokio/sync/broadcast/index.html), [eventually-rs](https://github.com/get-eventually/eventually-rs) |
| Broadcasting / Echo | [axum WebSockets](https://docs.rs/axum/latest/axum/extract/ws/index.html), [tokio-tungstenite](https://github.com/snapview/tokio-tungstenite) |
| Tinker | [evcxr](https://github.com/evcxr/evcxr) (Rust REPL) |
| Dusk | [thirtyfour](https://github.com/Stevepryde/thirtyfour), [fantoccini](https://github.com/jonhoo/fantoccini) |
| Telescope / Pulse | [tracing](https://github.com/tokio-rs/tracing), [OpenTelemetry Rust](https://github.com/open-telemetry/opentelemetry-rust) |

## HTTP Clients & Networking

- [reqwest](https://github.com/seanmonstar/reqwest) - Ergonomic, batteries-included HTTP client.
- [ureq](https://github.com/algesten/ureq) - Simple, synchronous HTTP client.
- [hyper-util](https://github.com/hyperium/hyper-util) - Utilities for hyper, including a legacy client.
- [reqwest-middleware](https://github.com/TrueLayer/reqwest-middleware) - Middleware for reqwest.
- [reqwest-retry](https://github.com/TrueLayer/reqwest-middleware) - Retry middleware for reqwest.
- [scraper](https://github.com/causal-agent/scraper) - HTML parsing with CSS selectors.
- [spider](https://github.com/spider-rs/spider) - Web crawler and scraper.
- [quinn](https://github.com/quinn-rs/quinn) - QUIC implementation.
- [h3](https://github.com/hyperium/h3) - HTTP/3 implementation.
- [hickory-dns](https://github.com/hickory-dns/hickory-dns) - DNS client, server, and resolver (formerly trust-dns).
- [pnet](https://github.com/libpnet/libpnet) - Cross-platform low-level networking.
- [socket2](https://github.com/rust-lang/socket2) - Low-level socket utilities.
- [url](https://github.com/servo/rust-url) - URL parsing.

## API: GraphQL, gRPC, OpenAPI

- [async-graphql](https://github.com/async-graphql/async-graphql) - High-performance GraphQL server library.
- [juniper](https://github.com/graphql-rust/juniper) - GraphQL server library.
- [cynic](https://github.com/obmarg/cynic) - Type-safe GraphQL client.
- [tonic](https://github.com/hyperium/tonic) - gRPC over HTTP/2 with async/await.
- [prost](https://github.com/tokio-rs/prost) - Protocol Buffers implementation.
- [buf](https://github.com/bufbuild/buf) - Protobuf tooling and linting.
- [utoipa](https://github.com/juhaku/utoipa) - Compile-time OpenAPI documentation.
- [aide](https://github.com/tamasfe/aide) - Code-first OpenAPI generation.
- [progenitor](https://github.com/oxidecomputer/progenitor) - OpenAPI client generator.
- [jsonrpsee](https://github.com/paritytech/jsonrpsee) - JSON-RPC client and server.
- [tarpc](https://github.com/google/tarpc) - RPC framework.
- [capnp-rpc](https://github.com/capnproto/capnproto-rust) - Cap'n Proto RPC.

## Databases & Drivers

- [sqlx](https://github.com/launchbadge/sqlx) - Async, pure Rust SQL toolkit with compile-time checked queries.
- [tokio-postgres](https://github.com/sfackler/rust-postgres) - Async PostgreSQL client.
- [rusqlite](https://github.com/rusqlite/rusqlite) - Ergonomic SQLite bindings.
- [turso](https://github.com/tursodatabase/turso) - SQLite-compatible database rewritten in Rust.
- [mysql_async](https://github.com/blackbeam/mysql_async) - Async MySQL driver.
- [mongodb](https://github.com/mongodb/mongo-rust-driver) - Official MongoDB driver.
- [clickhouse](https://github.com/ClickHouse/clickhouse-rs) - Official ClickHouse client.
- [redb](https://github.com/cberner/redb) - Embedded key-value database.
- [sled](https://github.com/spacejam/sled) - Embedded database.
- [rocksdb](https://github.com/rust-rocksdb/rust-rocksdb) - RocksDB bindings.
- [fjall](https://github.com/fjall-rs/fjall) - LSM-tree embedded key-value store.
- [DuckDB](https://github.com/duckdb/duckdb-rs) - DuckDB bindings.
- [deadpool](https://github.com/bikeshedder/deadpool) - Dead simple async pool.
- [bb8](https://github.com/djc/bb8) - Async connection pool.
- [r2d2](https://github.com/sfackler/r2d2) - Generic connection pool.

## ORMs & Query Builders

- [SeaORM](https://github.com/SeaQL/sea-orm) - Async, dynamic ORM.
- [Diesel](https://github.com/diesel-rs/diesel) - Safe, extensible ORM and query builder.
- [SeaQuery](https://github.com/SeaQL/sea-query) - Dynamic SQL query builder.
- [toasty](https://github.com/tokio-rs/toasty) - Async ORM from the Tokio team.
- [rbatis](https://github.com/rbatis/rbatis) - Async ORM and SQL toolkit.
- [cornucopia](https://github.com/cornucopia-rs/cornucopia) - Generate Rust from SQL queries.
- [clorinde](https://github.com/halcyonnouveau/clorinde) - Cornucopia fork that generates Rust from SQL.
- [ormlite](https://github.com/kurtbuilds/ormlite) - Lightweight ORM on sqlx.

## Migrations

- [sea-orm-migration](https://github.com/SeaQL/sea-orm) - Migrations for SeaORM.
- [refinery](https://github.com/rust-db/refinery) - Powerful SQL migration toolkit.
- [diesel_migrations](https://github.com/diesel-rs/diesel) - Diesel migrations.
- [sqlx-cli](https://github.com/launchbadge/sqlx) - sqlx migrations and offline mode.
- [Atlas](https://github.com/ariga/atlas) - Declarative schema migrations (language-agnostic).

## Caching & Redis

- [redis-rs](https://github.com/redis-rs/redis-rs) - Redis client.
- [fred](https://github.com/aembke/fred.rs) - Async Redis client.
- [moka](https://github.com/moka-rs/moka) - High-performance concurrent cache.
- [quick_cache](https://github.com/arthurprs/quick-cache) - Lightweight, high-performance cache.
- [cached](https://github.com/jaemk/cached) - Caching macros and structures.
- [mini-moka](https://github.com/moka-rs/mini-moka) - Light edition of moka.
- [dashmap](https://github.com/xacrimon/dashmap) - Concurrent hashmap.
- [blobasaur](https://github.com/iamd3vil/blobasaur) - SQLite-backed blob store with the Redis protocol (Zerodha).

## Messaging & Queues

- [rdkafka](https://github.com/fede1024/rust-rdkafka) - Kafka client based on librdkafka.
- [rskafka](https://github.com/influxdata/rskafka) - Pure Rust Kafka client.
- [async-nats](https://github.com/nats-io/nats.rs) - NATS and JetStream client.
- [lapin](https://github.com/amqp-rs/lapin) - AMQP client.
- [pulsar-rs](https://github.com/streamnative/pulsar-rs) - Apache Pulsar client.
- [iggy](https://github.com/apache/iggy) - Persistent message streaming platform.
- [flume](https://github.com/zesterer/flume) - Fast multi-producer channels.
- [crossbeam-channel](https://github.com/crossbeam-rs/crossbeam) - Multi-producer, multi-consumer channels.

## Background Jobs & Scheduling

- [apalis](https://github.com/geofmureithi/apalis) - Background jobs and message processing.
- [fang](https://github.com/ayrat555/fang) - Background job processing.
- [sidekiq-rs](https://github.com/film42/sidekiq-rs) - Sidekiq-compatible job server.
- [tokio-cron-scheduler](https://github.com/mvniekerk/tokio-cron-scheduler) - Async cron scheduling.
- [cron](https://github.com/zslayton/cron) - Cron expression parser.
- [job_scheduler](https://github.com/lholden/job_scheduler) - Simple job scheduler.
- [Temporal Rust SDK](https://github.com/temporalio/sdk-core) - Durable workflow SDK core.

## Authentication & Security

- [jsonwebtoken](https://github.com/Keats/jsonwebtoken) - JWT encode and decode.
- [oauth2](https://github.com/ramosbugs/oauth2-rs) - OAuth2 client.
- [openidconnect](https://github.com/ramosbugs/openidconnect-rs) - OpenID Connect client.
- [axum-login](https://github.com/maxcountryman/axum-login) - User identification, authentication, and authorization for axum.
- [tower-sessions](https://github.com/maxcountryman/tower-sessions) - Sessions as a Tower middleware.
- [argon2](https://github.com/RustCrypto/password-hashes) - Argon2 password hashing.
- [RustCrypto](https://github.com/RustCrypto) - Pure Rust cryptographic algorithms.
- [rustls](https://github.com/rustls/rustls) - Modern TLS library.
- [ring](https://github.com/briansmith/ring) - Safe, fast cryptographic primitives.
- [webauthn-rs](https://github.com/kanidm/webauthn-rs) - WebAuthn and passkeys.
- [casbin-rs](https://github.com/casbin/casbin-rs) - Authorization library.
- [oso](https://github.com/osohq/oso) - Authorization policy engine.
- [Kanidm](https://github.com/kanidm/kanidm) - Identity management platform.
- [cargo-audit](https://github.com/rustsec/rustsec) - Audit dependencies for known vulnerabilities.
- [cargo-deny](https://github.com/EmbarkStudios/cargo-deny) - Lint dependencies for licenses, bans, and advisories.
- [cargo-vet](https://github.com/mozilla/cargo-vet) - Supply chain audit tool.

## CLI & TUI

- [clap](https://github.com/clap-rs/clap) - Command-line argument parser.
- [argh](https://github.com/google/argh) - Derive-based argument parser.
- [bpaf](https://github.com/pacak/bpaf) - Parser combinators for CLI.
- [ratatui](https://github.com/ratatui/ratatui) - Terminal UI library.
- [crossterm](https://github.com/crossterm-rs/crossterm) - Cross-platform terminal manipulation.
- [dialoguer](https://github.com/console-rs/dialoguer) - Interactive prompts.
- [inquire](https://github.com/mikaelmello/inquire) - Prompts library.
- [indicatif](https://github.com/console-rs/indicatif) - Progress bars.
- [console](https://github.com/console-rs/console) - Terminal and console abstraction.
- [owo-colors](https://github.com/owo-colors/owo-colors) - Zero-allocation terminal colors.
- [comfy-table](https://github.com/nukesor/comfy-table) - Terminal tables.
- [termimad](https://github.com/Canop/termimad) - Markdown in the terminal.
- [cargo-binstall](https://github.com/cargo-bins/cargo-binstall) - Install prebuilt binaries.

## Configuration

- [config](https://github.com/rust-cli/config-rs) - Layered configuration.
- [figment](https://github.com/SergioBenitez/Figment) - Hierarchical configuration library.
- [dotenvy](https://github.com/allan2/dotenvy) - Load `.env` files.
- [envy](https://github.com/softprops/envy) - Deserialize environment variables into structs.
- [serde_yaml_ng](https://github.com/acatton/serde-yaml-ng) - YAML for serde.
- [toml](https://github.com/toml-rs/toml) - TOML parser and serializer.
- [toml_edit](https://github.com/toml-rs/toml) - Format-preserving TOML editing.
- [directories](https://github.com/dirs-dev/directories-rs) - Standard config, cache, and data locations.

## Logging & Observability

- [tracing](https://github.com/tokio-rs/tracing) - Structured, async-aware instrumentation.
- [tracing-subscriber](https://github.com/tokio-rs/tracing) - Subscribers and formatting for tracing.
- [log](https://github.com/rust-lang/log) - Logging facade.
- [env_logger](https://github.com/rust-cli/env_logger) - Environment-configured logger.
- [OpenTelemetry Rust](https://github.com/open-telemetry/opentelemetry-rust) - Traces, metrics, and logs.
- [metrics](https://github.com/metrics-rs/metrics) - Metrics facade.
- [prometheus](https://github.com/tikv/rust-prometheus) - Prometheus instrumentation.
- [sentry-rust](https://github.com/getsentry/sentry-rust) - Error tracking.
- [tokio-console](https://github.com/tokio-rs/console) - Debugger for async Rust.
- [pprof-rs](https://github.com/tikv/pprof-rs) - CPU profiler.
- [tracing-appender](https://github.com/tokio-rs/tracing) - Non-blocking, rolling log files.
- [tracing-opentelemetry](https://github.com/tokio-rs/tracing-opentelemetry) - Bridge tracing with OpenTelemetry.
- [Vector](https://github.com/vectordotdev/vector) - High-performance observability data pipeline.

## Error Handling

- [thiserror](https://github.com/dtolnay/thiserror) - Derive `std::error::Error`.
- [anyhow](https://github.com/dtolnay/anyhow) - Flexible concrete error type.
- [eyre](https://github.com/eyre-rs/eyre) - Error reporting with context.
- [miette](https://github.com/zkat/miette) - Fancy diagnostic reporting.
- [snafu](https://github.com/shepmaster/snafu) - Context-based error handling.
- [color-eyre](https://github.com/eyre-rs/color-eyre) - Colorful error reports.

## Validation

- [validator](https://github.com/Keats/validator) - Struct validation derive.
- [garde](https://github.com/jprochazk/garde) - Validation library.
- [jsonschema](https://github.com/Stranger6667/jsonschema) - JSON Schema validation.
- [schemars](https://github.com/GREsau/schemars) - Generate JSON Schema from types.
- [nutype](https://github.com/greyblake/nutype) - Newtype with validation and sanitization.

## Serialization

- [serde](https://github.com/serde-rs/serde) - Serialization framework.
- [serde_json](https://github.com/serde-rs/json) - JSON support.
- [simd-json](https://github.com/simd-lite/simd-json) - SIMD-accelerated JSON.
- [sonic-rs](https://github.com/cloudwego/sonic-rs) - Fast JSON library.
- [rmp-serde](https://github.com/3Hren/msgpack-rust) - MessagePack.
- [bincode](https://github.com/bincode-org/bincode) - Binary encoding.
- [postcard](https://github.com/jamesmunns/postcard) - Compact binary format.
- [rkyv](https://github.com/rkyv/rkyv) - Zero-copy deserialization.
- [csv](https://github.com/BurntSushi/rust-csv) - CSV reading and writing.
- [quick-xml](https://github.com/tafia/quick-xml) - XML parsing.
- [apache-avro](https://github.com/apache/avro-rs) - Avro.

## Concurrency, Async & Utilities

- [tokio](https://github.com/tokio-rs/tokio) - Async runtime.
- [async-std](https://github.com/async-rs/async-std) - Async version of the standard library.
- [smol](https://github.com/smol-rs/smol) - Small async runtime.
- [futures](https://github.com/rust-lang/futures-rs) - Async primitives.
- [rayon](https://github.com/rayon-rs/rayon) - Data parallelism.
- [crossbeam](https://github.com/crossbeam-rs/crossbeam) - Concurrent programming tools.
- [parking_lot](https://github.com/Amanieu/parking_lot) - Faster mutexes and locks.
- [tokio-util](https://github.com/tokio-rs/tokio) - Tokio utilities.
- [governor](https://github.com/boinkor-net/governor) - Rate limiting.
- [backon](https://github.com/Xuanwo/backon) - Retry with backoff.
- [tokio-retry](https://github.com/srijs/rust-tokio-retry) - Retry strategies.
- [failsafe](https://github.com/dmexe/failsafe-rs) - Circuit breaker.
- [itertools](https://github.com/rust-itertools/itertools) - Extra iterator adaptors.
- [uuid](https://github.com/uuid-rs/uuid) - UUID generation.
- [ulid](https://github.com/dylanhart/ulid-rs) - Sortable unique identifiers.
- [rust_decimal](https://github.com/paupino/rust-decimal) - Decimal numbers.
- [chrono](https://github.com/chronotope/chrono) - Date and time.
- [jiff](https://github.com/BurntSushi/jiff) - Modern date and time library.
- [time](https://github.com/time-rs/time) - Date and time.
- [regex](https://github.com/rust-lang/regex) - Regular expressions.
- [once_cell / LazyLock](https://docs.rs/once_cell) - Lazy statics (now in std).
- [bytes](https://github.com/tokio-rs/bytes) - Efficient byte buffers.
- [smallvec](https://github.com/servo/rust-smallvec) - Small-size optimized vectors.
- [indexmap](https://github.com/indexmap-rs/indexmap) - Insertion-ordered hash map.

## Testing

- [cargo test](https://doc.rust-lang.org/cargo/commands/cargo-test.html) - Built-in test runner.
- [cargo-nextest](https://github.com/nextest-rs/nextest) - Faster, nicer test runner.
- [proptest](https://github.com/proptest-rs/proptest) - Property-based testing.
- [quickcheck](https://github.com/BurntSushi/quickcheck) - Property testing.
- [insta](https://github.com/mitsuhiko/insta) - Snapshot testing.
- [mockall](https://github.com/asomers/mockall) - Mock objects.
- [wiremock](https://github.com/LukeMathWalker/wiremock-rs) - HTTP mocking.
- [httpmock](https://github.com/httpmock/httpmock) - HTTP mock server.
- [testcontainers](https://github.com/testcontainers/testcontainers-rs) - Throwaway containers for integration tests.
- [rstest](https://github.com/la10736/rstest) - Fixture-based and parameterized tests.
- [criterion](https://github.com/bheisler/criterion.rs) - Statistical benchmarking.
- [divan](https://github.com/nvzqz/divan) - Benchmarking library.
- [cargo-fuzz](https://github.com/rust-fuzz/cargo-fuzz) - Fuzzing with libFuzzer.
- [cargo-llvm-cov](https://github.com/taiki-e/cargo-llvm-cov) - Code coverage.
- [cargo-mutants](https://github.com/sourcefrog/cargo-mutants) - Mutation testing.
- [assert_cmd](https://github.com/assert-rs/assert_cmd) - CLI integration testing.
- [fake](https://github.com/cksac/fake-rs) - Fake data generation.
- [axum-test](https://github.com/JosephLenton/axum-test) - Test helpers for axum.
- [thirtyfour](https://github.com/Stevepryde/thirtyfour) - Selenium/WebDriver client.

## Templates & Frontend

- [askama](https://github.com/askama-rs/askama) - Type-safe, compiled Jinja-like templates.
- [maud](https://github.com/lambda-fairy/maud) - Compile-time HTML templates.
- [Tera](https://github.com/Keats/tera) - Jinja2/Django-style templates.
- [minijinja](https://github.com/mitsuhiko/minijinja) - Jinja2 for Rust.
- [Leptos](https://github.com/leptos-rs/leptos) - Full-stack reactive framework.
- [Dioxus](https://github.com/DioxusLabs/dioxus) - Cross-platform UI.
- [Tauri](https://github.com/tauri-apps/tauri) - Desktop and mobile apps with web frontends.
- [egui](https://github.com/emilk/egui) - Immediate-mode GUI.
- [Iced](https://github.com/iced-rs/iced) - Cross-platform GUI inspired by Elm.
- [Slint](https://github.com/slint-ui/slint) - Declarative GUI toolkit.
- [Trunk](https://github.com/trunk-rs/trunk) - WASM web application bundler.
- [wasm-bindgen](https://github.com/rustwasm/wasm-bindgen) - WASM and JS interop.
- [pulldown-cmark](https://github.com/pulldown-cmark/pulldown-cmark) - Markdown parser.
- [comrak](https://github.com/kivikakk/comrak) - CommonMark and GFM parser.
- [Zola](https://github.com/getzola/zola) - Static site generator.
- [mdBook](https://github.com/rust-lang/mdBook) - Book builder from Markdown.
- [rust-embed](https://github.com/pyrossh/rust-embed) - Embed static files into binaries.
- [include_dir](https://github.com/Michael-F-Bryan/include_dir) - Embed directory trees.

## Real-time & WebSockets

- [tokio-tungstenite](https://github.com/snapview/tokio-tungstenite) - Async WebSockets.
- [tungstenite](https://github.com/snapview/tungstenite-rs) - WebSocket implementation.
- [fastwebsockets](https://github.com/denoland/fastwebsockets) - Fast WebSocket library.
- [socketioxide](https://github.com/Totodore/socketioxide) - Socket.IO server for Rust.
- [webrtc-rs](https://github.com/webrtc-rs/webrtc) - Pure Rust WebRTC.
- [LiveKit](https://github.com/livekit/rust-sdks) - LiveKit Rust SDKs.
- [axum SSE](https://docs.rs/axum/latest/axum/response/sse/index.html) - Server-sent events in axum.

## Files, Storage & Cloud

- [object_store](https://github.com/apache/arrow-rs-object-store) - Unified object storage API (S3, GCS, Azure).
- [opendal](https://github.com/apache/opendal) - One layer, all storage.
- [aws-sdk-rust](https://github.com/awslabs/aws-sdk-rust) - AWS SDK.
- [rust-s3](https://github.com/durch/rust-s3) - S3 client.
- [notify](https://github.com/notify-rs/notify) - File system notifications.
- [walkdir](https://github.com/BurntSushi/walkdir) - Recursive directory traversal.
- [ignore](https://github.com/BurntSushi/ripgrep/tree/master/crates/ignore) - Gitignore-aware walking.
- [tempfile](https://github.com/Stebalien/tempfile) - Temporary files and directories.
- [image](https://github.com/image-rs/image) - Image encoding and decoding.
- [printpdf](https://github.com/fschutt/printpdf) - PDF generation.
- [lopdf](https://github.com/J-F-Liu/lopdf) - PDF manipulation.
- [calamine](https://github.com/tafia/calamine) - Read Excel and ODS files.
- [rust_xlsxwriter](https://github.com/jmcnamara/rust_xlsxwriter) - Write Excel files.
- [zip](https://github.com/zip-rs/zip2) - ZIP archives.
- [tar](https://github.com/alexcrichton/tar-rs) - TAR archives.

## Email & Notifications

- [lettre](https://github.com/lettre/lettre) - Email client library.
- [mail-send](https://github.com/stalwartlabs/mail-send) - SMTP client.
- [mail-parser](https://github.com/stalwartlabs/mail-parser) - Email parsing.
- [hedwig](https://github.com/iamd3vil/hedwig) - High-performance minimalist SMTP server (Zerodha).
- [Stalwart](https://github.com/stalwartlabs/stalwart) - All-in-one mail and collaboration server.
- [web-push](https://github.com/pimeys/rust-web-push) - Web Push notifications.
- [teloxide](https://github.com/teloxide/teloxide) - Telegram bot framework.
- [serenity](https://github.com/serenity-rs/serenity) - Discord library.
- [slack-morphism](https://github.com/abdolence/slack-morphism-rust) - Slack client.

## Geospatial

- [geo](https://github.com/georust/geo) - Geospatial primitives and algorithms.
- [geozero](https://github.com/georust/geozero) - Zero-copy geospatial data processing.
- [geojson](https://github.com/georust/geojson) - GeoJSON library.
- [proj](https://github.com/georust/proj) - PROJ bindings for coordinate transforms.
- [h3o](https://github.com/HydroniumLabs/h3o) - Pure Rust H3 implementation.
- [geohash](https://github.com/georust/geohash) - Geohash encoding and decoding.
- [s2](https://github.com/yjh0502/rust-s2) - S2 geometry.
- [rstar](https://github.com/georust/rstar) - R*-tree spatial index.
- [flatgeobuf](https://github.com/flatgeobuf/flatgeobuf) - Performant geospatial binary encoding.
- [geoidx](https://github.com/coffeeinit/geoidx) - Pure-Rust geohash and grid geospatial index.
- [geofence](https://github.com/coffeeinit/geofence) - Geofence event engine (enter and exit events) built on geoidx.

## AI, LLMs & MCP

- [rmcp](https://github.com/modelcontextprotocol/rust-sdk) - Official MCP Rust SDK.
- [candle](https://github.com/huggingface/candle) - Minimalist ML framework.
- [burn](https://github.com/tracel-ai/burn) - Deep learning framework.
- [tch-rs](https://github.com/LaurentMazare/tch-rs) - PyTorch bindings.
- [ort](https://github.com/pykeio/ort) - ONNX Runtime bindings.
- [rig](https://github.com/0xPlaygrounds/rig) - Modular LLM application framework.
- [async-openai](https://github.com/64bit/async-openai) - OpenAI client.
- [genai](https://github.com/jeremychone/rust-genai) - Multi-provider generative AI client.
- [ollama-rs](https://github.com/pepperoni21/ollama-rs) - Ollama client.
- [tokenizers](https://github.com/huggingface/tokenizers) - Fast tokenizers.
- [qdrant-client](https://github.com/qdrant/rust-client) - Qdrant vector database client.
- [polars](https://github.com/pola-rs/polars) - Fast DataFrames.
- [DataFusion](https://github.com/apache/datafusion) - Query engine on Arrow.

## Search & Payments

- [tantivy](https://github.com/quickwit-oss/tantivy) - Full-text search engine library.
- [meilisearch-sdk](https://github.com/meilisearch/meilisearch-rust) - Meilisearch client.
- [tantivy-jieba](https://github.com/jiegec/tantivy-jieba) - Chinese tokenizer for tantivy.
- [async-stripe](https://github.com/arlyon/async-stripe) - Stripe client.
- [fuzzy-matcher](https://github.com/lotabout/fuzzy-matcher) - Fuzzy matching.
- [nucleo](https://github.com/helix-editor/nucleo) - Fast fuzzy matcher.

## Self-Hosted Apps & Tools Built with Rust

- [ripgrep](https://github.com/BurntSushi/ripgrep) - Line-oriented search tool.
- [fd](https://github.com/sharkdp/fd) - Fast, friendly `find`.
- [bat](https://github.com/sharkdp/bat) - `cat` with syntax highlighting.
- [eza](https://github.com/eza-community/eza) - Modern `ls`.
- [starship](https://github.com/starship/starship) - Cross-shell prompt.
- [Helix](https://github.com/helix-editor/helix) - Modal text editor.
- [Zed](https://github.com/zed-industries/zed) - High-performance multiplayer code editor.
- [Alacritty](https://github.com/alacritty/alacritty) - GPU-accelerated terminal.
- [Nushell](https://github.com/nushell/nushell) - Structured-data shell.
- [uv](https://github.com/astral-sh/uv) - Fast Python package manager.
- [Ruff](https://github.com/astral-sh/ruff) - Fast Python linter and formatter.
- [Deno](https://github.com/denoland/deno) - JavaScript and TypeScript runtime.
- [SWC](https://github.com/swc-project/swc) - Fast TypeScript and JavaScript compiler.
- [Rspack](https://github.com/web-infra-dev/rspack) - Fast Rust-based web bundler.
- [Meilisearch](https://github.com/meilisearch/meilisearch) - Search engine.
- [Qdrant](https://github.com/qdrant/qdrant) - Vector database.
- [SurrealDB](https://github.com/surrealdb/surrealdb) - Multi-model database.
- [TiKV](https://github.com/tikv/tikv) - Distributed transactional key-value database.
- [Databend](https://github.com/databendlabs/databend) - Cloud data warehouse.
- [Stalwart](https://github.com/stalwartlabs/stalwart) - Mail and collaboration server.
- [Pingora](https://github.com/cloudflare/pingora) - Cloudflare's proxy framework.
- [Linkerd2-proxy](https://github.com/linkerd/linkerd2-proxy) - Service mesh proxy.
- [RustDesk](https://github.com/rustdesk/rustdesk) - Remote desktop.
- [Atuin](https://github.com/atuinsh/atuin) - Shell history sync.

## From Zerodha Tech

Rust projects from [zerodha.tech/projects](https://zerodha.tech/projects/): FOSS built and dog-fooded at Zerodha. Only Rust is listed here; Go projects are in [awesome-go](https://github.com/coffeeinit/awesome-go).

- [blobasaur](https://github.com/iamd3vil/blobasaur) - Blob store based on SQLite, compatible with the Redis protocol. AGPL-3.0.
- [hedwig](https://github.com/iamd3vil/hedwig) - High-performance, minimalist SMTP server. AGPL-3.0.
- [oore.build](https://github.com/devaryakjha/oore.build) - Self-hosted, Flutter-first mobile CI and internal app distribution platform. MIT.

Related reading: [Zerodha's open source page](https://zerodha.com/open-source). Their 2024 report lists direct contributions to Typst and DuckDB, among others.

## DevOps & Infrastructure

- [kube](https://github.com/kube-rs/kube) - Kubernetes client and controller runtime.
- [k8s-openapi](https://github.com/Arnavion/k8s-openapi) - Kubernetes API types.
- [bollard](https://github.com/fussybeaver/bollard) - Docker daemon API client.
- [Firecracker](https://github.com/firecracker-microvm/firecracker) - MicroVM monitor written in Rust.
- [cloud-hypervisor](https://github.com/cloud-hypervisor/cloud-hypervisor) - Virtual machine monitor.
- [youki](https://github.com/containers/youki) - OCI container runtime.
- [wasmCloud](https://github.com/wasmCloud/wasmCloud) - WebAssembly application platform.
- [wasmtime](https://github.com/bytecodealliance/wasmtime) - Fast WebAssembly runtime.
- [tonic-health](https://github.com/hyperium/tonic) - gRPC health checks.
- [Pingora](https://github.com/cloudflare/pingora) - Proxy framework.
- [cross](https://github.com/cross-rs/cross) - Zero-setup cross compilation.
- [cargo-dist](https://github.com/axodotdev/cargo-dist) - Ship Rust binaries and installers.
- [release-plz](https://github.com/release-plz/release-plz) - Automated releases and changelogs.
- [cargo-release](https://github.com/crate-ci/cargo-release) - Release automation.
- [sccache](https://github.com/mozilla/sccache) - Shared compilation cache.

## Dev Tools & Linters

- [rustup](https://github.com/rust-lang/rustup) - Toolchain installer.
- [rust-analyzer](https://github.com/rust-lang/rust-analyzer) - Language server.
- [Clippy](https://github.com/rust-lang/rust-clippy) - Linter.
- [rustfmt](https://github.com/rust-lang/rustfmt) - Formatter.
- [cargo-watch](https://github.com/watchexec/cargo-watch) - Rebuild on change.
- [bacon](https://github.com/Canop/bacon) - Background code checker.
- [cargo-expand](https://github.com/dtolnay/cargo-expand) - Macro expansion.
- [cargo-edit / cargo add](https://github.com/killercup/cargo-edit) - Manage dependencies from the CLI.
- [cargo-machete](https://github.com/bnjbvr/cargo-machete) - Find unused dependencies.
- [cargo-udeps](https://github.com/est31/cargo-udeps) - Find unused dependencies.
- [cargo-outdated](https://github.com/kbknapp/cargo-outdated) - Show outdated dependencies.
- [cargo-semver-checks](https://github.com/obi1kenobi/cargo-semver-checks) - Catch semver violations.
- [cargo-flamegraph](https://github.com/flamegraph-rs/flamegraph) - Flamegraph profiling.
- [cargo-bloat](https://github.com/RazrFalcon/cargo-bloat) - Find what takes space in binaries.
- [cargo-make](https://github.com/sagiegurari/cargo-make) - Task runner.
- [just](https://github.com/casey/just) - Command runner.
- [mold](https://github.com/rui314/mold) - Faster linker.
- [Miri](https://github.com/rust-lang/miri) - Undefined behavior detector.
- [typos](https://github.com/crate-ci/typos) - Source code spell checker.

## Embedded, Systems & Game Dev

- [embassy](https://github.com/embassy-rs/embassy) - Async embedded framework.
- [embedded-hal](https://github.com/rust-embedded/embedded-hal) - Hardware abstraction layer.
- [RTIC](https://github.com/rtic-rs/rtic) - Real-time interrupt-driven concurrency.
- [probe-rs](https://github.com/probe-rs/probe-rs) - Debugging and flashing toolkit.
- [Bevy](https://github.com/bevyengine/bevy) - Data-driven game engine.
- [macroquad](https://github.com/not-fl3/macroquad) - Simple game library.
- [wgpu](https://github.com/gfx-rs/wgpu) - Cross-platform graphics API.
- [winit](https://github.com/rust-windowing/winit) - Window creation and event loop.
- [nix](https://github.com/nix-rust/nix) - Rust-friendly Unix APIs.
- [libc](https://github.com/rust-lang/libc) - Raw FFI bindings.
- [rustix](https://github.com/bytecodealliance/rustix) - Safe Rust bindings to POSIX syscalls.

## Resources

- [The Rust Book](https://doc.rust-lang.org/book/) - Official introduction.
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/) - Annotated examples.
- [Rustlings](https://github.com/rust-lang/rustlings) - Small exercises.
- [The Cargo Book](https://doc.rust-lang.org/cargo/) - Package manager docs.
- [The Rustonomicon](https://doc.rust-lang.org/nomicon/) - Unsafe Rust.
- [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/) - Designing idiomatic APIs.
- [Async Book](https://rust-lang.github.io/async-book/) - Async programming in Rust.
- [Comprehensive Rust](https://google.github.io/comprehensive-rust/) - Google's Rust course.
- [Zero To Production In Rust](https://www.zero2prod.com) - Backend development with Rust.
- [crates.io](https://crates.io) and [docs.rs](https://docs.rs) - Crate registry and docs.
- [lib.rs](https://lib.rs) - Alternative crate index with better discovery.
- [blessed.rs](https://blessed.rs) - Unofficial guide to the crates ecosystem.
- [Are we web yet?](https://www.arewewebyet.org) - Web ecosystem status.
- [This Week in Rust](https://this-week-in-rust.org) - Weekly newsletter.
- [Awesome Rust (rust-unofficial)](https://github.com/rust-unofficial/awesome-rust) - The original, much larger list.
- [Zerodha Tech projects](https://zerodha.tech/projects/) - FOSS built and dog-fooded at Zerodha.
- [Awesome Go](https://github.com/coffeeinit/awesome-go) - The Go companion to this list.

## Contributing

Pull requests are welcome.

1. One crate per line, alphabetical within its section.
2. Format: `- [name](url) - Short, factual description.`
3. The crate should be maintained, documented, and have a license.
4. Prefer crates with a clear reason to exist over thin wrappers.

## License

[MIT](LICENSE)
