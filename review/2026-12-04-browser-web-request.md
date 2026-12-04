# What Happens When a User Types google.com in Their Browser?

Assumes HTTPS over TCP and no existing connection.

| Step | Actor | Action |
| :---: | --- | --- |
| 1 | Browser | Resolves the domain name to an IP address. |
| 2 | Browser / Server | TCP connection is established. |
| 3 | Browser / Server | TLS connection is established. |
| 4 | Browser | Sends the HTTP request to server. |
| 5 | Server | Responds with HTTP response. |
| 6 | Browser | Processes the response and renders as a webpage. |

---

## Update History

| Date | Action | Description |
| --- | --- | --- |
| 2026-12-04 | Created | Original browser web request review notes. |
