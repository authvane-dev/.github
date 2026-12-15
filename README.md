<p align="center">
  <img src="https://raw.githubusercontent.com/authvane-dev/authvane/main/docs/assets/authvane-profile-banner.png" alt="Authvane, headless identity and access management" width="100%">
</p>

<p align="center">
  <a href="https://docs.authvane.dev"><img src="https://img.shields.io/badge/docs-docs.authvane.dev-2563eb?style=flat-square" alt="Documentation"></a>
  <a href="https://github.com/authvane-dev/authvane/releases"><img src="https://img.shields.io/github/v/release/authvane-dev/authvane?label=release&color=2563eb&style=flat-square" alt="Latest release"></a>
  <a href="https://central.sonatype.com/artifact/dev.authvane/authvane-connector-spring-boot-starter"><img src="https://img.shields.io/maven-central/v/dev.authvane/authvane-connector-spring-boot-starter?label=connector&color=1e40af&style=flat-square" alt="Spring connector on Maven Central"></a>
</p>

**Authvane** is an open-source, headless IAM (Identity and Access Management) server for multi-tenant SaaS (Software as a Service) products. You host it yourself, your apps build their own sign-in screens, and your services verify the issued tokens offline.

- **Headless:** a stateless REST API instead of hosted login pages and server-side sessions.
- **Multi-tenant:** many Apps on one server, each with isolated tenants, users, roles and signing keys.
- **Complete:** email and password, MFA (Multi-Factor Authentication), Google and OIDC (OpenID Connect) sign-in, RBAC (Role-Based Access Control) and a management console.
- **Self-hosted:** Docker images for `amd64` and `arm64`, with PostgreSQL as the only dependency.

### Repositories

- [**authvane**](https://github.com/authvane-dev/authvane): the server, the management console, the OpenAPI contract and the documentation. Start here.
- [**authvane-connector-spring**](https://github.com/authvane-dev/authvane-connector-spring): Spring Boot starter that validates Authvane tokens and enforces endpoint permissions.
- [**authvane-examples**](https://github.com/authvane-dev/authvane-examples): sample services and UIs that show Authvane in a real setup.

### Get started

1. Run Authvane locally with the [quick start](https://github.com/authvane-dev/authvane#quick-start). It takes a few minutes with Docker.
2. Read the [concepts](https://docs.authvane.dev/getting-started/concepts) to understand Apps, tenants, roles and permissions.
3. Connect your first service with the [Spring Boot connector](https://docs.authvane.dev/protect-your-services/spring-connector) or [validate tokens yourself](https://docs.authvane.dev/protect-your-services/validate-access-tokens) in any language.
4. Deploy it with the [self-hosting guide](https://docs.authvane.dev/self-hosting/overview).

### Get involved

- Found a bug or have an idea? [Open an issue](https://github.com/authvane-dev/authvane/issues/new/choose).
- Want to contribute code or docs? Read the [contributing guide](https://github.com/authvane-dev/authvane/blob/main/CONTRIBUTING.md).
- Found a vulnerability? [Report it privately](https://github.com/authvane-dev/authvane/security/advisories/new) or email [security@authvane.dev](mailto:security@authvane.dev).

<sub>The server is licensed under AGPL-3.0, the Spring connector under Apache-2.0 and the examples under MIT.</sub>
