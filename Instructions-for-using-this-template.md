> **For coding agents:** Follow these steps in order. Ask the user every question that needs a decision, including the project name and the components to keep.

## Steps

1. Clone the template into the new project.
2. Decide the project name: a human-facing product name, and a kebab-case identifier for packages and the project.
3. Decide which components to keep. See [Components](#components).
4. Ask for project-specific requirements: deployment, domains, email sender, storage provider, sign-in methods and supported locales.
5. Rename the project. See [Renaming](#renaming).
6. Remove every component that was not kept: its dependencies, environment variables, local containers, server registrations, database schema, routes, UI, tests and documentation. Keep the shared foundations that the kept components need, and check imports, build configuration, generated files, tests and CI before removing a dependency.
7. Delete `docs/conventions/`. Keep the conventions line under Development in `README.md`, which links to the template's conventions.
8. Update `README.md` so that setup, environment variables, development services and test commands match the project.
9. Run formatting, linting, type checking, unit tests and end-to-end tests. Report any check that cannot run, with its cause.
10. Squash all commits into one commit, `chore: set up project`, and point the remote at the new repository.

## Components

| Component | Keep when | Remove when not needed |
| --- | --- | --- |
| PostgreSQL | The application stores data. | Drizzle, database container and environment, schema, database registration, database tests. |
| Email | The application sends email. | Email adapter and environment, Mailpit container, email tests. |
| S3-compatible storage | The application stores files. | AWS SDK packages, storage adapter and environment, S3 container, storage tests. |
| Authentication | The application requires sign-in. | Better Auth, sign-in email, auth schema and tests, authenticated layout, dashboard route, navigation, end-to-end tests. |

Authentication requires PostgreSQL and email.

Always keep internationalisation, CSP and security headers, environment validation, logging, CI, accessibility tests, formatting and type checks, unless the user explicitly asks to remove them.

## Renaming

The template's identifier is `web-app-template` and its product name is `Web Application Template`. Change:

- **Package identifiers:** the `name` fields in `package.json` and `packages/web/package.json`, and the package table in `README.md`.
- **Compose project name:** the `name` field in `development/docker-compose.yaml`. It namespaces local containers and volumes, so an unchanged name collides with other checkouts of the template.
- **User-facing strings:** the document title, landing page, sign-in email and its subject, the `SYSTEM_EMAIL_FROM` display name in `packages/web/.env.development`, and the homepage end-to-end assertion.

Confirm nothing was missed:

```sh
git grep -in "web-app-template"
git grep -in "Web Application Template"
```
