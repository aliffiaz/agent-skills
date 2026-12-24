# Frontend security
- Inspect localStorage, sessionStorage, IndexedDB, cookies, persisted state, service worker caches and browser caches for tokens, PII, financial data and confidential API responses. Assess lifetime, access, logout cleanup and XSS exposure; localStorage tokens alone are not proof of exploitability.
- Review cookie HttpOnly, Secure, SameSite, domain, path and expiry; consider CSRF when using cookies.
- Trace untrusted input into dangerouslySetInnerHTML, innerHTML, outerHTML, document.write, markdown/rich text renderers, SVG, dynamic URLs, WebViews and script execution. Check stored, reflected and DOM XSS, context-aware encoding and sanitization. Verify sanitizer configuration and bypass paths without harmful payloads.
- Check frontend-only role checks, route guards, client-controlled prices, hidden admin controls, sensitive API responses, debug panels, source maps and public configuration. Server must enforce trust decisions.
- Review CSP, frame protection, third-party scripts, unsafe redirects and cross-origin messaging origin validation. For runtime verification use isolated browser sessions and synthetic data; do not copy real tokens into reports.
