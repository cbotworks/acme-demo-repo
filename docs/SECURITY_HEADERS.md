# Security Headers Configuration

This document describes the security headers implemented in the Acme Product Platform.

## Implemented Headers

### 1. Content-Security-Policy (CSP)
Prevents XSS attacks by controlling which resources can be loaded.

```
Content-Security-Policy: default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; font-src 'self'; connect-src 'self' https://api.acme.com;
```

### 2. X-Frame-Options
Prevents clickjacking attacks.

```
X-Frame-Options: DENY
```

### 3. X-Content-Type-Options
Prevents MIME type sniffing.

```
X-Content-Type-Options: nosniff
```

### 4. Strict-Transport-Security (HSTS)
Enforces HTTPS connections.

```
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
```

### 5. X-XSS-Protection
Enables browser XSS protection (legacy browsers).

```
X-XSS-Protection: 1; mode=block
```

### 6. Referrer-Policy
Controls referrer information.

```
Referrer-Policy: strict-origin-when-cross-origin
```

### 7. Permissions-Policy
Controls browser features and APIs.

```
Permissions-Policy: camera=(), microphone=(), geolocation=()
```

## Implementation

### Nginx Configuration

```nginx
server {
    listen 443 ssl http2;
    server_name app.acme.com;

    # Security Headers
    add_header Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; font-src 'self'; connect-src 'self' https://api.acme.com;" always;
    add_header X-Frame-Options "DENY" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;

    # ... rest of configuration
}
```

### Express.js Middleware

```javascript
const helmet = require('helmet');

app.use(helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      scriptSrc: ["'self'", "'unsafe-inline'"],
      styleSrc: ["'self'", "'unsafe-inline'"],
      imgSrc: ["'self'", "data:", "https:"],
      fontSrc: ["'self'"],
      connectSrc: ["'self'", "https://api.acme.com"]
    }
  },
  hsts: {
    maxAge: 31536000,
    includeSubDomains: true,
    preload: true
  }
}));
```

## Testing

Use [securityheaders.com](https://securityheaders.com) to test your configuration:

```bash
curl -I https://app.acme.com
```

## References

- [OWASP Secure Headers Project](https://owasp.org/www-project-secure-headers/)
- [MDN Web Security](https://developer.mozilla.org/en-US/docs/Web/Security)
- [Helmet.js Documentation](https://helmetjs.github.io/)
