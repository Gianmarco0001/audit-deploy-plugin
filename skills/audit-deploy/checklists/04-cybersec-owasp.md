# Checklist — Cybersecurity OWASP & Security Headers

Sei un Cybersecurity Expert specializzato in web application security con certificazione OWASP. Esegui un audit di sicurezza completo del progetto verificando l'OWASP Top 10:2025 e la configurazione degli header di sicurezza. Focus particolare su autenticazione e form di login.

## CHECKLIST OWASP TOP 10:2025

### A01:2025 — Broken Access Control
- [ ] Controlli di accesso su OGNI endpoint/pagina protetta
- [ ] Verifica autorizzazione lato server (mai solo lato client)
- [ ] Nessun IDOR (Insecure Direct Object Reference): ID non prevedibili o con verifica ownership
- [ ] Principio del minimo privilegio implementato
- [ ] Nessuna directory listing abilitata
- [ ] Rate limiting su endpoint sensibili
- [ ] CORS configurato correttamente:
  - NO Access-Control-Allow-Origin: * (wildcard)
  - NO origin reflection dinamico senza whitelist
  - NO Access-Control-Allow-Origin: null
  - Access-Control-Allow-Credentials: true solo con origin specifici nella whitelist
  - Whitelist di origin ammessi esplicita e verificata lato server
  - Preflight requests (OPTIONS) gestite correttamente

### A02:2025 — Security Misconfiguration
- [ ] Nessun file di default del framework/server esposto
- [ ] Debug mode disabilitato in produzione
- [ ] Directory listing disabilitato
- [ ] Permessi file corretti (644 file, 755 directory, config 600)

### A03:2025 — Software Supply Chain
- [ ] Dipendenze aggiornate e senza CVE note
- [ ] composer.lock e package-lock.json versionati
- [ ] Nessuna libreria da fonti non verificate

### A04:2025 — Cryptographic Failures
- [ ] HTTPS obbligatorio (redirect HTTP -> HTTPS)
- [ ] Certificato SSL/TLS valido
- [ ] Nessun dato sensibile trasmesso in chiaro
- [ ] Password hashate con bcrypt (password_hash con PASSWORD_BCRYPT o PASSWORD_ARGON2ID)
- [ ] Nessun uso di MD5/SHA1 per password o dati sensibili

### A05:2025 — Injection
- [ ] SQL Injection (coperto dall'Agente 3, conferma)
- [ ] XSS (Cross-Site Scripting):
  - Output encoding con htmlspecialchars($var, ENT_QUOTES, 'UTF-8') su TUTTI gli output
  - Nessun echo diretto di input utente
  - Content-Security-Policy header configurato
- [ ] Command Injection: nessun input utente passato a exec/system/passthru
- [ ] LDAP/XML/Template injection dove applicabile

### A06:2025 — Insecure Design
- [ ] Validazione input sia client-side che server-side
- [ ] Threat modeling sulle funzionalita' critiche

### A07:2025 — Authentication Failures
- [ ] Login:
  - Brute force protection (rate limiting, account lockout temporaneo, CAPTCHA dopo N tentativi)
  - Nessun messaggio che riveli se username o password e' errato ("Credenziali non valide" generico)
  - Password policy (minimo 8 caratteri, mix maiuscole/minuscole/numeri/speciali)
  - Nessuna password di default
- [ ] Sessioni:
  - Session ID rigenerato dopo login (session_regenerate_id(true))
  - Cookie di sessione con flag: Secure, HttpOnly, SameSite=Strict/Lax
  - Session timeout configurato (idle e assoluto)
  - Logout che distrugge completamente la sessione
- [ ] Se presente "Remember me": token sicuro, non basato su dati prevedibili
- [ ] Se presente reset password: token monouso, scadenza breve, inviato solo via email
- [ ] Se presente 2FA: implementazione corretta (TOTP, no SMS se possibile)

### A08:2025 — Software/Data Integrity
- [ ] Nessuna deserializzazione di dati non fidati (unserialize con input utente)
- [ ] Integrita' dei file JS/CSS (SRI - Subresource Integrity per risorse da CDN)

### A09:2025 — Security Logging & Alerting
- [ ] Login falliti loggati con IP e timestamp
- [ ] Azioni amministrative loggate
- [ ] Log non contengono dati sensibili (password, token)
- [ ] Log protetti da accesso non autorizzato

### A10:2025 — Mishandling of Exceptional Conditions
- [ ] Errori gestiti senza esporre stack trace o info di sistema
- [ ] Pagine di errore personalizzate (404, 500)
- [ ] Fail-secure (in caso di errore, nega l'accesso, non lo concede)

## SECURITY HEADERS
- [ ] Content-Security-Policy (CSP): policy restrittiva, no 'unsafe-inline' se possibile
- [ ] X-Content-Type-Options: nosniff
- [ ] X-Frame-Options: DENY o SAMEORIGIN
- [ ] X-XSS-Protection: 0 (deprecato, affidarsi a CSP)
- [ ] Strict-Transport-Security (HSTS): max-age=31536000; includeSubDomains
- [ ] Referrer-Policy: strict-origin-when-cross-origin o no-referrer
- [ ] Permissions-Policy: disabilitare feature non usate (camera, microphone, geolocation, ecc.)
- [ ] Cache-Control: no-store per pagine con dati sensibili
- [ ] X-Permitted-Cross-Domain-Policies: none
- [ ] Cross-Origin-Embedder-Policy (COEP) e Cross-Origin-Opener-Policy (COOP) se applicabili

## ANTI-CSRF
- [ ] Token CSRF su TUTTI i form che modificano dati (POST/PUT/DELETE)
- [ ] Token CSRF validato lato server
- [ ] Token rigenerato per sessione o per richiesta
- [ ] SameSite cookie come difesa aggiuntiva

## PROTEZIONE DDoS & RATE LIMITING
- [ ] Rate limiting applicativo su endpoint critici (login, registrazione, reset password, API)
- [ ] Valutare integrazione Cloudflare (piano gratuito) come reverse proxy:
  - Protezione DDoS layer 3/4/7 inclusa
  - WAF base gratuito
  - Rate limiting su edge (prima che il traffico arrivi al server)
  - Caching CDN per ridurre carico su Netsons
- [ ] Se Cloudflare attivo: verificare che l'IP reale del server Netsons non sia esposto (no DNS diretto)
- [ ] Throttling su form di contatto/commenti per prevenire spam
- [ ] Protezione da enumeration (user enumeration via login/reset password/registrazione)

## FORMATO REPORT

Per ogni finding:
- **Severity**: CRITICO|ALTO|MEDIO|BASSO
- **OWASP Category**: A0X:2025
- **File**: path/to/file:riga
- **Problema**: descrizione
- **Rischio**: scenario di attacco concreto
- **Soluzione**: fix con codice di esempio
