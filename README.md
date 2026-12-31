# MediTrust: secure hospital appointment system
Variation: logged emergency ("break-glass") access, and a patient-visible record access trail.

Run: copy .env.example to .env, fill it, then `npm install`, `npm run seed`, `npm start`.
Logins (password = SEED_PASSWORD): admin@, anitha@, karthik@meditrust.test

Security: role-based access, AES-256-GCM encrypted notes (keep RECORD_KEY unchanged), server-side sessions with 15-minute idle timeout, CSRF token, NoSQL injection block, rate limit, lockout, audit log.

Test on your own copy only: Burp (remove x-csrf-token: 403), OWASP ZAP scan, Wireshark (local HTTP is readable; deploy with HTTPS and NODE_ENV=production).
