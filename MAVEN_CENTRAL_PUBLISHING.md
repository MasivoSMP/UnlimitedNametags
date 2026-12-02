# Local Maven installation (multi-module)

The MasivoSMP fork keeps Maven publications for local development. GitHub Actions does not publish snapshots or releases to Maven Central, and local installations do not require GPG signing.

Artifacts (coordinates follow `group` from root `build.gradle.kts`, `version` from `gradle.properties`):

| Module        | Artifact ID                 | Typical use |
|---------------|-----------------------------|-------------|
| `common`      | `unlimitednametags-common`  | Shared config, JEXL, animations, platform bridges (optional) |
| `api`         | `unlimitednametags-api`     | UUID + Adventure service interfaces (no Paper) |
| `api-paper`   | `unlimitednametags-api-paper` | Paper/`Player` API: `UNTPaperAPI`, `Formatter`, `*Paper` defaults |
| `paper`       | —                           | Server plugin packaged separately as a shaded JAR |

## Installing with `maven-publish`

The build applies `maven-publish` to **`common`**, **`api`**, and **`api-paper`**. To build the server plugin, run `./gradlew :paper:build`. The `:paper:shadowJar` task writes the deployable JAR to `target/UnlimitedNametags.jar`.

Example install:

```bash
./gradlew :common:publishToMavenLocal :api:publishToMavenLocal :api-paper:publishToMavenLocal
```

- **Addon integrations** (`UNTPaperAPI`, `Player` overloads): `compileOnly` **`api-paper`** (transitively exposes **`api`** + **`common`**).
- **Headless / UUID-only** integrations: **`api`** or **`common`** only.
- Do **not** bundle classes from **`plugin`**.
