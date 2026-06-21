# express-helmet-app

Demonstrates securing HTTP response headers in an Express app using Helmet.js.

## Setup
```bash
npm install
node app.js
```
Then open `localhost:3000` in the browser. Check Network tab in DevTools to see the security headers added by Helmet (Content-Security-Policy, X-Frame-Options, Strict-Transport-Security, X-Content-Type-Options, etc.).
