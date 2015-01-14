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
| `host.dynamic` | |

## Application Layers

## Tests

### Unit Tests

### Integration Tests