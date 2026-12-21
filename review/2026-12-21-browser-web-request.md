# What happens when you enter google.com in a browser?

Assumes HTTPS using HTTP/1.1 or HTTP/2 over TCP and no existing connection.

| Step | Actor | Action |
| :---: | --- | --- |
| 1 | Browser | Resolves the domain name to an IP address (e.g., via local cache or DNS). |
| 2 | Browser / Server | TCP connection is established (three-way handshake to the target IP address and port). |
| 3 | Browser / Server | TLS connection is established (handshake to establish shared traffic keys, authenticate the server, and optionally authenticate the client via mTLS). |
| 4 | Browser | Sends the HTTP request to the server over the encrypted connection. |
| 5 | Server | Sends an HTTP response (status code, headers, and body, such as HTML). |
| 6 | Browser | Processes the response and renders the webpage (parses HTML and CSS, executes JavaScript, and makes additional HTTP requests for resources as needed). |

---

## What happens when you enter google.com in a browser using HTTP/3?

Assumes HTTPS over QUIC and no existing connection.

| Step | Actor | Action |
| :---: | --- | --- |
| 1 | Browser | Resolves the domain name to an IP address (e.g., via local cache or DNS). |
| 2 | Browser | Initiates a QUIC connection over UDP, carrying the TLS 1.3 ClientHello. |
| 3 | Browser / Server | TLS 1.3 handshake is performed as part of QUIC connection establishment. |
| 4 | Browser | Sends the HTTP/3 request over an encrypted QUIC stream. |
| 5 | Server | Sends an HTTP/3 response (status code, headers, and body, such as HTML). |
| 6 | Browser | Processes the response and renders the webpage (parses HTML and CSS, executes JavaScript, and makes additional HTTP requests for resources as needed). |

---

## Update History

| Date | Action | Description |
| --- | --- | --- |
| 2026-12-04 | Created | Original browser web request review notes. |
| 2026-12-21 | Reviewed | Reviewed the browser web request notes. |
