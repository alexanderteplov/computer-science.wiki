# OWASP top 10 (The Open Web Application Security Project)

## Top 10 list

1. Injection (SQL, noSQL, LDAP, OS)
2. Broken authentication
3. Sensitive Data Exposure
4. XML External Entities (XEE)
5. Broken Access Control (Broken Authorization)
6. Security Misconfiguration
7. Cross-Site Scripting XSS
8. Insecure Deserialization
9. Using Components with Known Vulnerabilities
10. Insufficient Logging & Monitoring

## XSS

- **reflected** - script is injected to URL or HTML form, malicious link often gotten from trusted sender via email or messenger (server is unaware of filtering input)
- **stored** - script is stored in an app and accessible at its public page (forums, etc.)
- **DOM** - this kind of injection is very similar to reflected but instead of relaying on server unawareness of filtering input, exploits client-side not validated input
