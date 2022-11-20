# Security

Built-in object to abstract authorization from custom implementations.

## Nomenclature

- security(customSecurity): get the security object. Defaults to load and save the Authorization token in the localStorage. Optionally, a custom manager can be set.

## Usage

- Send Authorization in request and retrieve from auth responses. The token is stored in localStorage.