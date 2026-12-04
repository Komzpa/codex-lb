## ADDED Requirements

### Requirement: The company sign-in and recovery page

`docs/sso.md` SHALL appear beside Authentication in the site navigation and link to the specifications and reverse-proxy deployment guide. It MUST cover all three local-login policies, identity-provider outages, lost authenticators and all four host recovery commands with complete standard-image, distroless and Helm examples. Explain the proxy administrator’s two-factor prerequisite for managing people. Link to the authentication contract and omit realistic secret values.

#### Scenario: The page builds and is reachable

- **WHEN** the docs workflow runs `mkdocs build --strict`
- **THEN** the build succeeds, `sso.md` is in the navigation, and every internal link and anchor it uses resolves

#### Scenario: A locked-out operator finds the way back

- **WHEN** an operator whose identity provider is down opens the page
- **THEN** it names the command that re-opens local sign-in and the command that resets a password, and states that both act on the database directly and need no environment variable

#### Scenario: The proxy admin learns the enrolment requirement before it bites

- **WHEN** an operator setting up a reverse-proxy install reads the page
- **THEN** it states that the administrator must enrol two-factor before it can manage people, and links to the section of the authentication page that governs step-up
