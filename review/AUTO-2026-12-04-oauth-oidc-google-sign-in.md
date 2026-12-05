# OAuth 2.0 & OpenID Connect (OIDC)

Example: Sign in with Google.

Assumes a server-side web application using the authorization code flow.

| Step | Actor | Action |
| :---: | --- | --- |
| 1 | User | Accesses the App. |
| 2 | User | Clicks "Sign in with Google." |
| 🔴 3 | App | Redirects the user's browser to Google (includes the `openid` scope for OIDC). |
| 4 | User | Authenticates with Google. |
| 5 | Google | Redirects the browser back to the App with an authorization code. |
| 6 | App | Exchanges the authorization code directly with Google for tokens. |
| 🔴 7 | Google | Returns an access token (typically opaque) and an ID token (JWT). |
| 🔴 | App | Validates the ID token and identifies the user. |
| 🔴 | App | Creates an authenticated session for the user (e.g., session cookie or JWT). |

- **Numbered steps:** Underlying OAuth 2.0 flow.
- **🔴 with a number:** Shared step with OIDC-specific additions.
- **🔴 without a number:** Additional authentication and application session steps.

## Token Purposes

- **Access token:** Allows the App to access authorized Google APIs.
- **ID token:** Provides authenticated user identity information to the App.

---

## Update History

| Date | Action | Description |
| --- | --- | --- |
| 2026-12-04 | Created | AI-generated Google sign-in (OIDC) review notes. |
