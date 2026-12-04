# What Happens When a User Types google.com in Their Browser?

Assumes HTTPS using HTTP/1.1 or HTTP/2 over TCP and no existing connection.

| Step | Actor | Action |
| :---: | --- | --- |
| 1 | Browser | Resolves the domain name to an IP address (e.g., via local cache or DNS). |
| 2 | Browser / Server | TCP connection is established (three-way handshake to the target IP address and port). |
| 3 | Browser / Server | TLS connection is established (handshake to establish shared traffic keys, authenticate the server, and optionally authenticate the client via mTLS). |
| 4 | Browser | Sends the HTTP request to the server over the encrypted connection. |
| 5 | Server | Sends an HTTP response (status code, headers, and body, such as HTML). |
| 6 | Browser | Processes the response and renders the webpage (parses HTML and CSS, executes JavaScript, and makes additional HTTP requests for resources as needed). |

## Exceptions

- HTTP/3 uses QUIC over UDP, integrating TLS 1.3 into connection establishment.
- Cached DNS records can avoid a new DNS query; existing connections can avoid new TCP and TLS handshakes.

---

## Update History

| Date | Action | Description |
| --- | --- | --- |
| 2026-12-04 | Created | Original browser web request review notes. |
| 2026-12-04 | Updated | Expanded the six-step HTTPS browser flow and added exceptions. |
