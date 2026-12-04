# Sign in with Google (OpenID Connect)

Assumes a server-side web application using the authorization code flow.

| Step | Actor | Action |
| :---: | --- | --- |
| 1 | User | Accesses the App. |
| 2 | User | Clicks "Sign in with Google." |
| 3 | App | Redirects the user's browser to Google. |
| 4 | User | Authenticates with Google. |
| 5 | Google | Redirects the browser back to the App with an authorization code. |
| 6 | App | Exchanges the authorization code directly with Google for tokens. |
| 7 | Google | Returns an access token (typically opaque) and an ID token (JWT). |
| 8 | App | Validates the ID token and identifies the user. |
| 9 | App | Creates an authenticated session for the user (e.g., session cookie or JWT). |

## Token Purposes

- **Access token:** Allows the App to access authorized Google APIs.
- **ID token:** Provides authenticated user identity information to the App.

---

## Update History

| Date | Action | Description |
| --- | --- | --- |
| 2026-12-04 | Created | AI-generated Google sign-in (OIDC) review notes. |
