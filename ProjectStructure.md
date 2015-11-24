# Project Structure

## Layout

The project follows the [Maven Standard Directory Layout](http://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html)

## Package Structure

The base package of the project is `com.github.K0zka.kerub`

The list of sub-packages:

| package | description |
|:--------|-------------|
| `model` | General datamodel for the most used entities and base-classes for the entities. Classes of this package are changed by user-interactions, the frequently-changing state data is represented by the `host.dynamic package` |
| `model.expectations` | Various subclasses of the Expectation entity, there may be very many of this |
| `model.history` | History records, e.g. virtual machines and host load history |
| `host.dynamic` | Dynamic entities store data that changes frequently, typically state information. |
| `utils` | Utility classes. Note: Most of these utilities are not specific to the project at all, they are temporary (e.g. StringUtils, MapUtils, ArrayUtils) and should be removed when replacement is provided by kotlin-stdlib. |
| `utils.version` | Version util - the only task it does is to tell what version of kerub is running. |
| `utils.activeobject` | An implementation of the active object design pattern. |
| `data` | Data Access Object interfaces |
| `data.dynamic` | Data Access Object interfaces for dynamic entities |
| `data.ispn` | Data Access Object implementations built on [infinispan](http://infinispan.org) |


## Application Layers

## Tests

### Unit Tests

### Integration Tests

The integration tests are mostly built around cucumber.
