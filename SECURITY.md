# Security Policy

## Supported Versions

We release patches for security vulnerabilities in the following versions:

| Version | Supported          |
| ------- | ------------------ |
| 2.x.x   | :white_check_mark: |
| < 2.0   | :x:                |

## Reporting a Vulnerability

We take the security of Ipsumify seriously. If you discover a security vulnerability, please help us protect our users by following responsible disclosure practices.

### How to Report

**Please DO NOT report security vulnerabilities through public GitHub issues.**

Instead, please report them by:

1. **Private advisory**: Open one at https://github.com/ICJIA/ipsumify-next-2026/security/advisories
2. **Title**: Include "SECURITY" in the title
3. **Details**: Provide as much information as possible:
   - Type of vulnerability
   - Steps to reproduce
   - Potential impact
   - Suggested fix (if you have one)

### What to Expect

- **Acknowledgment**: We'll acknowledge receipt of your vulnerability report within 48 hours
- **Assessment**: We'll investigate and assess the severity within 5 business days
- **Updates**: We'll keep you informed about our progress
- **Resolution**: We'll work to address confirmed vulnerabilities promptly
- **Credit**: We'll credit you in the release notes (unless you prefer to remain anonymous)

### Response Timeline

| Severity | Initial Response | Fix Target |
|----------|-----------------|------------|
| Critical | 24 hours        | 7 days     |
| High     | 48 hours        | 14 days    |
| Medium   | 5 days          | 30 days    |
| Low      | 7 days          | 60 days    |

## Security Best Practices

### For Users

- Always use the latest version of Ipsumify
- Review the release notes for security fixes
- Report suspicious behavior or potential vulnerabilities

### For Contributors

- Never commit sensitive data (API keys, passwords, tokens). Push protection will reject a push that contains a recognized secret; if that happens, remove the secret from the commit and rotate it rather than bypassing the block
- Use `.env.local` for local secrets (never committed)
- Follow OWASP guidelines for web security
- Run security audits with `yarn audit`
- Keep dependencies up to date

## Security Features

Ipsumify implements several security measures:

### HTTP Security Headers

- **Content-Security-Policy**: Restricts resource loading
- **X-Frame-Options**: Prevents clickjacking
- **X-Content-Type-Options**: Prevents MIME sniffing
- **Strict-Transport-Security**: Forces HTTPS
- **Referrer-Policy**: Controls referrer information

### Client-Side Security

- No third-party requests: scripts, styles, fonts, and icons are all served from the site's own origin
- Inline scripts are allowed by hash only; the Content-Security-Policy is generated from each build (`scripts/write-csp.mjs`)
- Preferences read from localStorage are validated before use
- localStorage only (no cookies)
- No user authentication required
- No server-side data storage
- The page is prerendered and static. The server code is one stateless Netlify Function: it runs `GET /api/generate`, which parses its query string strictly and reads no user data; serves `robots.txt` and `sitemap.xml`; and answers every other URL with a 404. It sets security headers on everything it returns

### Repository Security

These GitHub settings are enabled on the repository:

- **Secret scanning**: GitHub scans the full history and every new push for known secret formats (API keys, tokens, private keys) and raises an alert for any it finds
- **Push protection**: a push that contains a recognized secret is rejected before it reaches GitHub, with the file and line named. A false positive can be bypassed with a stated reason
- **Dependabot alerts and security updates**: known vulnerabilities in dependencies are flagged, and pull requests open to fix them

Secret validity checks, which test whether a found secret is still live, are not enabled. They need GitHub Secret Protection, which is not on this organization's plan; treat any secret alert as live and revoke the secret.

Every audit, with each finding and its fix, is in the [README](README.md#security-and-logic-audits), newest first.

## Known Limitations

- **LocalStorage**: User preferences stored in browser (can be cleared)
- **Share URLs**: Settings encoded in URL (visible in browser history)
- **Public API**: No authentication or rate limiting. Successful responses are CDN-cached for an hour, keyed on the documented parameters; errors are never cached
- **Inline styles**: `style-src` allows `'unsafe-inline'`, which the UI library needs

## Vulnerability Disclosure Policy

- We follow a 90-day disclosure policy
- Security fixes are released as soon as possible
- We coordinate disclosure with affected parties
- Public disclosure happens after fix is released

## Third-Party Dependencies

We regularly monitor and update dependencies for security vulnerabilities:

- Automated alerts and updates via Dependabot
- `yarn audit` must report no vulnerabilities before a release
- Where a fix exists only in a newer major version than a dependency asks for, a scoped entry in `package.json` `resolutions` pins the fixed version; remove it once the dependency catches up
- Manual security audits quarterly
- Zero-tolerance for high-severity vulnerabilities

## Contact

For security concerns, contact:
- Private advisory: https://github.com/ICJIA/ipsumify-next-2026/security/advisories
- GitHub: @ICJIA (for general inquiries only, not vulnerabilities)

---

**Thank you for helping keep Ipsumify and our users safe!**
