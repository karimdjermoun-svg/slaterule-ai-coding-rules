# Next.js + Stripe Compliance Rules

Blueprint: https://slaterule.com/stacks/stripe-nextjs

1. Set security headers in `next.config.js` (`headers()`) including HSTS, X-Content-Type-Options, Referrer-Policy, and a Stripe-compatible CSP (`js.stripe.com`, `hooks.stripe.com`).
2. Audit all third-party scripts on `/checkout` and `/billing` for PCI DSS 4.0.1 Requirement 6.4.3 using https://scriptvouch.com.
3. Verify production domain with `https://slaterule.com/api/master-check?domain=<your-domain>`.
