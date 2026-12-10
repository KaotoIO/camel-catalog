# Catalog versions

The catalog versions the generator builds are declared in [`index.js`](../index.js)
(`CATALOGS` + `KAMELETS_VERSION`). This document explains where those versions come
from, how provenance is resolved, and how to verify them against the Maven registries.

## Input semantics per runtime

Each list holds the value `camel run` consumes for that runtime — **not** necessarily
the Apache Camel version:

| Runtime      | List entry is…                          | Notes |
|--------------|-----------------------------------------|-------|
| `Main`       | the Apache Camel version                | Used as-is. |
| `Quarkus`    | the **Quarkus platform** version        | What `camel run --quarkus-version` takes. The camel-quarkus and Apache Camel versions are derived from it (see mapping below). |
| `SpringBoot` | the Camel Spring Boot version           | The Apache Camel version is read from `camel-spring-boot-dependencies` (Red Hat builds have their own build numbers, e.g. Camel Spring Boot 4.18.3.redhat-00006 uses Apache Camel 4.18.3.redhat-00005); the Spring Boot framework version is resolved transitively. |
| `Citrus`     | the Citrus catalog version              | Used as-is. |

## Provenance: community vs. Red Hat

Provenance is **inferred per version** from the `redhat-` marker — no per-version flags:

- **Community** (no `redhat-`) → groupId `io.quarkus.platform`, repositories: Maven Central.
- **Red Hat / productized** (contains `redhat-`) → groupId `com.redhat.quarkus.platform`,
  repositories: Maven Central + Red Hat GA.

A single build run can therefore mix community and productized versions in one list.
Extra corporate-mirror repositories can be appended via `CATALOG_EXTRA_REPOS` (passed to
the generator as `--repos`); they are additive and never replace the inferred ones.

> The `redhat-` marker is matched anywhere in the version string, so every productized
> version format is detected.

## Quarkus platform → camel-quarkus → Apache Camel

Quarkus versioning involves three numbers that are easy to conflate. This project only
configures and resolves the first two; the diagram below shows the exact Maven artifact
read at each hop so any value can be verified by hand.

```
 STEP 1 — INPUT (configured in index.js)
 ┌───────────────────────────────────────────────────────────┐
 │ Quarkus platform version              e.g. 3.40.1         │
 │ (what `camel run --quarkus-version` takes)                │
 │                                                            │
 │ groupId   io.quarkus.platform                             │
 │           (com.redhat.quarkus.platform if productized)    │
 │ artifact  quarkus-camel-bom                               │
 └───────────────────────────────────────────────────────────┘
                             │
                             │  read the managed
                             │  org.apache.camel.quarkus:camel-quarkus-catalog
                             │  version from this POM's <dependencyManagement>
                             ▼
 STEP 2 — DERIVED (provider)
 ┌───────────────────────────────────────────────────────────┐
 │ camel-quarkus version                 e.g. 3.40.0         │
 │ ("runtime provider")                                      │
 │                                                            │
 │ groupId   org.apache.camel.quarkus                        │
 │           (same groupId for community + productized)      │
 │ artifact  camel-quarkus-catalog, camel-quarkus-bom         │
 └───────────────────────────────────────────────────────────┘
                             │
                             │  read the managed version of any
                             │  org.apache.camel:* dependency in this POM's
                             │  <dependencyManagement> (preferring a
                             │  .redhat- qualified one when both exist)
                             ▼
 STEP 3 — DERIVED (final)
 ┌───────────────────────────────────────────────────────────┐
 │ Apache Camel version                  e.g. 4.22.1         │
 │ (catalog.getCatalogVersion())                             │
 │                                                            │
 │ groupId   org.apache.camel                                │
 │ artifact  camel-catalog, camel-yaml-dsl                    │
 └───────────────────────────────────────────────────────────┘
```

There is a **fourth** number you may run into that this project does *not* track: the
actual Quarkus core/framework version (`io.quarkus:quarkus-bom`, e.g. `3.40.1`), shown as
the separate `QUARKUS` column in `camel version list --runtime=quarkus`. It is irrelevant
here — the generator only reads Camel/camel-quarkus metadata, never actual Quarkus
framework classes — so it is intentionally absent from the mapping table below.

| Term used in this doc                | Role                          | Maven coordinates (community)                          | Maven coordinates (productized)                              |
|---------------------------------------|-------------------------------|---------------------------------------------------------|-----------------------------------------------------------------|
| **Quarkus platform version** (input)  | value configured in `index.js`| `io.quarkus.platform:quarkus-camel-bom`                | `com.redhat.quarkus.platform:quarkus-camel-bom`                 |
| **camel-quarkus version** (provider)  | derived, 2nd hop               | `org.apache.camel.quarkus:camel-quarkus-catalog`       | same groupId, resolved via Red Hat GA repo                      |
| **Apache Camel version**              | derived, final                 | `org.apache.camel:camel-catalog` / `camel-yaml-dsl`    | same groupId, resolved via Red Hat GA repo                      |

### YAML DSL Schema Resolution for Quarkus

The `camel-quarkus-yaml-dsl` artifact does not contain the `schema/camelYamlDsl.json` file
directly — only Quarkus-specific metadata. However, it declares `camel-yaml-dsl` as a
transitive dependency, which _does_ contain the schema.

The generator loads this transitive dependency, but uses version-aware resource filtering
(`KaotoMavenVersionManager.getResourceAsStream`) that only loads resources whose URL path
contains the requested version. This means:

Example using the productized `3.33.4.redhat-00003` row from the mapping table below —
note this walks through the **provider** (`3.33.0.redhat-00011`) and **Apache Camel**
(`4.18.4.redhat-00007`) versions *derived from* that platform version, not the platform
version itself:

- Requesting `camel-quarkus-yaml-dsl:3.33.0.redhat-00011` (the provider version) downloads both:
  - `camel-quarkus-yaml-dsl-3.33.0.redhat-00011.jar` (no schema)
  - `camel-yaml-dsl-4.18.4.redhat-00007.jar` (has schema) — transitive dependency
- But the version filter looks for `3.33.0.redhat-00011` in the resource URL
- The schema is in a JAR with `4.18.4.redhat-00007` in its path → **filtered out**

To work around this, `CamelCatalogVersionLoader.getYamlDslMavenCoordinates()` uses the
_resolved Apache Camel version_ (from `ResolvedVersions.camelCatalogVersion()`) to load
the core `camel-yaml-dsl` artifact directly instead of the Quarkus variant. This ensures
the version filter matches and the schema is found.

The mappings below were verified against the registries:

| Platform version (input) — `quarkus-camel-bom` | camel-quarkus (provider) — `camel-quarkus-catalog` | Apache Camel — `camel-yaml-dsl` / `camel-catalog` |
|--------------------------------------------------|-------------------------------------------------------|------------------------------------------------------|
| **Registry** — [community](https://repo1.maven.org/maven2/io/quarkus/platform/quarkus-camel-bom/) · [Red Hat GA](https://maven.repository.redhat.com/ga/com/redhat/quarkus/platform/quarkus-camel-bom/) | **Registry** — [community](https://repo1.maven.org/maven2/org/apache/camel/quarkus/camel-quarkus-catalog/) · [Red Hat GA](https://maven.repository.redhat.com/ga/org/apache/camel/quarkus/camel-quarkus-catalog/) | **Registry** — [community](https://repo1.maven.org/maven2/org/apache/camel/camel-yaml-dsl/) · [Red Hat GA](https://maven.repository.redhat.com/ga/org/apache/camel/camel-yaml-dsl/) |
| `3.40.1`                                        | `3.40.0`                                              | `4.22.1`                                              |
| `3.33.4`                                        | `3.33.3`                                              | `4.18.4`                                              |
| `3.27.5`                                        | `3.27.5`                                              | `4.14.8`                                              |
| `3.20.6`                                        | `3.20.4`                                              | `4.10.8`                                              |
| `3.40.1.redhat-00004`                           | `3.40.0.redhat-00003`                                 | `4.22.1.redhat-00008`                                 |
| `3.33.4.redhat-00003`                           | `3.33.0.redhat-00011`                                 | `4.18.4.redhat-00007`                                 |
| `3.27.3.redhat-00003`                           | `3.27.1.redhat-00004`                                 | `4.14.2.redhat-00020`                                 |
| `3.20.6.redhat-00004`                           | `3.20.0.redhat-00011`                                 | `4.10.3.redhat-00034`                                 |

To re-verify a row, open that platform's `quarkus-camel-bom` POM inside the matching
registry directory listed below and read the managed
`org.apache.camel.quarkus:camel-quarkus-catalog` version — e.g.
<https://repo1.maven.org/maven2/io/quarkus/platform/quarkus-camel-bom/3.40.1/quarkus-camel-bom-3.40.1.pom>.

**Verification links for YAML DSL resolution** (matching the `3.33.0.redhat-00011` /
`4.18.4.redhat-00007` example above; the Red Hat GA repo requires no authentication for GET
requests):
- Quarkus YAML DSL POM (shows transitive dependency): <https://maven.repository.redhat.com/ga/org/apache/camel/quarkus/camel-quarkus-yaml-dsl/3.33.0.redhat-00011/camel-quarkus-yaml-dsl-3.33.0.redhat-00011.pom>
- Quarkus YAML DSL JAR (no schema inside): <https://maven.repository.redhat.com/ga/org/apache/camel/quarkus/camel-quarkus-yaml-dsl/3.33.0.redhat-00011/camel-quarkus-yaml-dsl-3.33.0.redhat-00011.jar>
- Core Camel YAML DSL JAR (schema is here): <https://maven.repository.redhat.com/ga/org/apache/camel/camel-yaml-dsl/4.18.4.redhat-00007/camel-yaml-dsl-4.18.4.redhat-00007.jar>

## Listing available versions

With Camel JBang:

```bash
camel version list --fresh --runtime=main         # add --repo=redhat for productized
camel version list --fresh --runtime=quarkus
camel version list --fresh --runtime=spring-boot
```

Or browse the registry directories below (append `maven-metadata.xml` to any of them for
the raw version list):

| Artifact                                   | Community (Maven Central)                                                                      | Red Hat (GA)                                                                                          |
|--------------------------------------------|-----------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|
| Camel catalog (`Main`)                     | https://repo1.maven.org/maven2/org/apache/camel/camel-catalog/                                 | https://maven.repository.redhat.com/ga/org/apache/camel/camel-catalog/                                |
| Quarkus platform (`quarkus-camel-bom`)     | https://repo1.maven.org/maven2/io/quarkus/platform/quarkus-camel-bom/                          | https://maven.repository.redhat.com/ga/com/redhat/quarkus/platform/quarkus-camel-bom/                 |
| Spring Boot provider                       | https://repo1.maven.org/maven2/org/apache/camel/springboot/camel-catalog-provider-springboot/  | https://maven.repository.redhat.com/ga/org/apache/camel/springboot/camel-catalog-provider-springboot/ |
| Camel Spring Boot starter (framework src)  | https://repo1.maven.org/maven2/org/apache/camel/springboot/camel-core-starter/                 | https://maven.repository.redhat.com/ga/org/apache/camel/springboot/camel-core-starter/                |
| Kamelets                                   | https://repo1.maven.org/maven2/org/apache/camel/kamelets/camel-kamelets/                        | https://maven.repository.redhat.com/ga/org/apache/camel/kamelets/camel-kamelets/                      |
| Citrus catalog schema                      | https://repo1.maven.org/maven2/org/citrusframework/citrus-catalog-schema/                       | —                                                                                                    |

## Updating versions

1. Edit the relevant list in [`index.js`](../index.js) (and `KAMELETS_VERSION` if needed).
2. Update this document's mapping table when adding/removing Quarkus platform versions.
3. Run `yarn build` and commit the regenerated `catalog/`.
