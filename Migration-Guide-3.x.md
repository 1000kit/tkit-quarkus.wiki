Quarkus version: **3.20 LTS**

Documentation: [page](https://1000kit.github.io/tkit-quarkus/current/tkit-quarkus/index.html)

## Breaking changes

* `rest-dto` - this deprecated extension have been removed.
* `cdi-log` - the autodiscovery deprecated feature has been removed.

## Deprecation

* `jap` - the DAO method `findAll` is markt as deprecated and will be replace by `findAllAsList` method

## New features

* `agroal` - extension implements connection min/max metrics for agroal database connection
* `oidc-health` - extension implements health-check for multi-tenant-keycloak setup
* `security-test` - test extension introduce `@GenerateKeycloakClient` annotation to create client with defined scopes in the Keycloak during the test.
* `security` - this extends add security logs events for 403/401 error codes.


