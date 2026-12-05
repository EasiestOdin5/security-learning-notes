# OAuth 2.0 & OpenID Connect (OIDC)

Example: Sign in with Google.

Assumes a server-side web application using the authorization code flow.

| Step | Actor | Action | Mechanism |
| :---: | --- | --- | --- |
| 1 | User | Accesses the App. | Common |
| 2 | User | Clicks "Sign in with Google." | Common |
| 🔴 3 | App | Redirects the user's browser to Google (includes the `openid` scope for OIDC). | OAuth 2.0 + OIDC (`openid` scope) |
| 4 | User | Authenticates with Google. | Common |
| 5 | Google | Redirects the browser back to the App with an authorization code. | OAuth 2.0 |
| 6 | App | Exchanges the authorization code directly with Google for tokens. | OAuth 2.0 |
| 🔴 7 | Google | Returns an access token (typically opaque) and an ID token (JWT). | OAuth 2.0 + **OIDC** |
| 🔴 | App | Validates the ID token and identifies the user. | **OIDC** |
| 🔴 | App | Creates an authenticated session for the user (e.g., session cookie or JWT). | Session management |

Common means the step can occur in both OAuth 2.0 and OIDC flows. OIDC builds on OAuth 2.0 by adding user authentication through an ID token.

## Token Purposes

- **Access token:** Allows the App to access authorized Google APIs.
- **ID token:** Provides authenticated user identity information to the App.

---

## Update History

| Date | Action | Description |
| --- | --- | --- |
| 2026-12-04 | Created | AI-generated Google sign-in (OIDC) review notes. |
