# DNS Resolution

Assumes conventional DNS resolution for `google.com` and no cached DNS records.

| Step | Actor | Action |
| :---: | --- | --- |
| | | **Local DNS resolution** |
| 1 | Browser | Checks its local DNS cache. |
| 2 | OS | Checks its local DNS cache and hosts file. |
| 3 | OS | Sends a DNS query to the configured DNS server (e.g., Preferred/Alternate DNS server in Windows). |
| | | **DNS Resolver (e.g., 8.8.8.8) handles resolution while the OS waits for the result.** |
| 4 | DNS Resolver | Queries a root DNS server to locate the `.com` TLD DNS servers. |
| 5 | Root DNS Server | Returns a referral to the `.com` TLD DNS servers. |
| 6 | DNS Resolver | Queries a `.com` TLD DNS server. |
| 7 | TLD DNS Server | Returns a referral to the authoritative DNS servers for `google.com`. |
| 8 | DNS Resolver | Queries an authoritative DNS server for `google.com`. |
| 9 | Authoritative DNS Server | Returns the requested DNS records (e.g., A or AAAA records). |
| 10 | DNS Resolver | Caches the DNS records and returns the result to the OS. |
| | | **Local processing resumes.** |
| 11 | OS | Receives the DNS result and optionally caches it. |
| 12 | OS | Returns the DNS result to the browser, which may also cache it. |

---

## Update History

| Date | Action | Description |
| --- | --- | --- |
| 2026-12-04 | Created | Original DNS resolution review notes. |
| 2026-12-21 | Reviewed | Reviewed the DNS resolution notes. |
