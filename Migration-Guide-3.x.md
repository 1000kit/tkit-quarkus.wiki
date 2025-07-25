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
* add optional public key URL for identity token validation [#318](https://github.com/1000kit/tkit-quarkus/pull/318)  [documentation](https://1000kit.github.io/tkit-quarkus/current/tkit-quarkus/tkit-quarkus-rest-context.html#tkit-quarkus-rest-context_tkit-rs-context-token-public-key-location-url)
* add header response propagation [#320](https://github.com/1000kit/tkit-quarkus/pull/320)  [documentation](https://1000kit.github.io/tkit-quarkus/current/tkit-quarkus/tkit-quarkus-rest.html#tkit-quarkus-rest_tkit-rs-response-propagation-headers)



