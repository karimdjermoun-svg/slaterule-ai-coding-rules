# Cloudflare Workers Compliance Rules

Blueprint: https://slaterule.com/stacks/cloudflare

1. Attach HSTS, CSP, X-Frame-Options, X-Content-Type-Options, and Referrer-Policy in Worker response headers.
2. Enforce DNSSEC + DMARC `p=reject` + SPF `-all` in Cloudflare DNS (https://getdmarcpulse.com).
3. Verify live posture via https://slaterule.com/api/master-check?domain=<domain>.
