# WordPress & WooCommerce Compliance Rules

Blueprint: https://slaterule.com/stacks/woocommerce

1. Audit checkout plugins and injected third-party JS for PCI 6.4.3 (https://scriptvouch.com).
2. Fix theme WCAG 2.1 AA form labels, focus outlines, and image alt tags for EU EAA (https://eaapulse.com).
3. Add CSP, HSTS, and X-Frame-Options at Cloudflare or server level (https://breachrate.com) and lock down DMARC (https://getdmarcpulse.com).
