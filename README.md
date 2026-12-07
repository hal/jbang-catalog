# HAL JBang Catalog

This repository is the [JBang](https://jbang.dev/) catalog for the HAL management console. It lets you run **halOP** (HAL on premise), the next major version of the [HAL management console](https://github.com/hal/console), with a single command and without cloning or building anything.

halOP is developed in [hal/foundation](https://github.com/hal/foundation). Its standalone edition starts a local web server (powered by Quarkus) that serves the console on its own. All it needs is access to a running WildFly or JBoss EAP management interface.

## Available Aliases

| Alias    | Description                                     | Artifact                                     |
|----------|-------------------------------------------------|----------------------------------------------|
| `hal-op` | halOP standalone console (HAL on premise)       | `org.jboss.hal:hal-op-standalone:<version>:runner` |

The catalog always points to the latest halOP release on Maven Central (see [Catalog Maintenance](#catalog-maintenance)).

## Prerequisites

- [JBang](https://www.jbang.dev/download/). If no suitable JDK is installed, JBang downloads one for you.
- A running WildFly or JBoss EAP server with a management user and halOP's origin in the allowed origins of the HTTP management interface (see [Prepare WildFly](#prepare-wildfly)).

## Usage

### Run halOP

```bash
jbang hal-op@hal
```

JBang resolves `hal-op@hal` to the `hal-op` alias in this catalog (`github.com/hal/jbang-catalog`), downloads the runner JAR from Maven Central, and starts halOP. Open http://localhost:9090 and connect to your WildFly management interface.

### Install as a Command

```bash
jbang app install hal-op@hal
hal-op
```

### Use a Different Port

halOP listens on port `9090` by default. Pass Quarkus configuration as system properties:

```bash
jbang -Dquarkus.http.port=8080 hal-op@hal
```

### Run a Specific Version

The alias always runs the latest release. To run a specific version, use the Maven coordinates directly. Replace `<version>` with a version from the [releases](https://github.com/hal/foundation/releases):

```bash
jbang org.jboss.hal:hal-op-standalone:<version>:runner
```

### Update to the Latest Version

JBang caches catalogs. To pick up a new halOP release, refresh the cache:

```bash
# Run the latest version
jbang --fresh hal-op@hal

# Update an installed command
jbang app install --fresh --force hal-op@hal
```

## Prepare WildFly

The easiest way to get a WildFly instance ready for halOP is [wado](https://github.com/hpehl/wado) (**W**ildFly **ad**min c**o**ntainers). It runs WildFly containers with preconfigured management credentials (`admin:admin`) and allowed origins for halOP:

```bash
brew tap hpehl/tap && brew install wado
wado start 42
```

This starts WildFly 42 with the management interface at http://localhost:9420. Connect halOP to this URL.

To use an existing WildFly server instead, add a management user and allow halOP's origin:

```bash
bin/add-user.sh -u admin -p admin --silent
bin/jboss-cli.sh --connect \
    --command='/core-service=management/management-interface=http-interface:list-add(name=allowed-origins,value=http://localhost:9090)'
bin/jboss-cli.sh --connect --command=reload
```

## Other Ways to Run halOP

JBang is just one option. halOP is also available as a native binary (Homebrew, GitHub releases), container image, Galleon feature pack, and is bundled with WildFly Preview. See the [halOP documentation](https://hal.github.io/foundation/editions/halop.html) for all deployment modes.

## Catalog Maintenance

The catalog is kept up to date automatically:

- [`update-hal-op.yml`](.github/workflows/update-hal-op.yml) checks Maven Central every six hours for a new `hal-op-standalone` release and updates the version in [`jbang-catalog.json`](jbang-catalog.json).
- [`build.yml`](.github/workflows/build.yml) waits until the artifact is available on Maven Central and verifies the catalog with the [JBang catalog tester](https://github.com/jbanghub/.github).

## Links

- [halOP documentation](https://hal.github.io/foundation/)
- [hal/foundation](https://github.com/hal/foundation) — source code of halOP
- [JBang catalogs](https://www.jbang.dev/documentation/guide/latest/alias_catalogs.html)

## License

[Apache License 2.0](LICENSE)
