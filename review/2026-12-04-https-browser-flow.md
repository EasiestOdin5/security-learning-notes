# HTTPS Browser Communication Flow

Typical HTTPS connection using HTTP/1.1 or HTTP/2 over TCP.

1. **Browser resolves the domain name to an IP address** (e.g., via local cache or DNS).
2. **TCP connection is established** (three-way handshake to the target IP address and port).
3. **TLS connection is established** (handshake to establish shared traffic keys, authenticate the server, and optionally authenticate the client via mTLS).
4. **Browser sends the HTTP request to the server** (over the encrypted connection).
5. **Server sends an HTTP response** (status code, headers, and body, such as HTML).
6. **Browser processes the response and renders the webpage** (parses HTML and CSS, executes JavaScript, and makes additional HTTP requests for resources as needed).

## Exceptions

- HTTP/3 uses QUIC over UDP, integrating TLS 1.3 into connection establishment.
- Cached DNS records can avoid a new DNS query; existing connections can avoid new TCP and TLS handshakes.
