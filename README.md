# Audit Deploy Netsons — Plugin Claude Code

Plugin per Claude Code che esegue un audit completo pre-deploy di progetti PHP/JS destinati a hosting condiviso Netsons.

## Cosa fa

Lancia **10 agenti specializzati in parallelo** che verificano:

| # | Agente | Cosa controlla |
|---|--------|----------------|
| 1 | Backend PHP | Code quality, PHP 8.x, sanitizzazione, logging, upload sicuri |
| 2 | Frontend UI/UX | HTML semantico, WCAG 2.1, responsive, performance, cross-browser |
| 3 | Mobile UX | Touch interface, thumb zone, form mobile, tipografia, viewport |
| 4 | Database & SQLi | Prepared statements, schema, prevenzione injection |
| 5 | Cybersecurity OWASP | OWASP Top 10:2025, security headers, CSRF, DDoS, login sicuro |
| 6 | Algoritmica | Logica, edge cases, race conditions, N+1 queries, ReDoS |
| 7 | SEO | Meta tags, structured data, sitemap, robots.txt, Core Web Vitals |
| 8 | GDPR & Cookie | Garante italiano, cookie banner, privacy policy art.13, consensi |
| 9 | Ingegnerizzazione | OPcache, gzip, caching, .htaccess, backup, limiti Netsons |
| 10 | Email & SMTP | PHPMailer, SPF/DKIM/DMARC, deliverability, limiti hosting |

## Pipeline intelligente (risparmio token)

| Fase | Modello | Scopo |
|------|---------|-------|
| Pre-check | Haiku | Scansione struttura, detect tecnologie, skip agenti non rilevanti |
| Audit | Sonnet | 10 agenti paralleli di review |
| Scoring | Haiku | Confidenza 0-100, filtra falsi positivi, genera report |

Opus resta libero per il lavoro principale.

## Installazione

### Da GitHub (consigliato)

```bash
# In Claude Code:
/plugin marketplace add TUOUSERNAME/audit-deploy-netsons
/plugin install audit-deploy-netsons@TUOUSERNAME
```

### Manuale (copia locale)

```bash
# Copia la directory del plugin nella cartella plugins di Claude Code
cp -r audit-deploy-plugin ~/.claude/plugins/audit-deploy-netsons
```

## Uso

```
/audit-deploy
```

Oppure con percorso specifico:

```
/audit-deploy /percorso/al/progetto
```

## Ciclo iterativo

Dopo il primo audit, il plugin:
1. Risolve automaticamente tutti i finding (da CRITICI a BASSI)
2. Rilancia gli agenti per verificare i fix
3. Ripete fino a 0 finding (max 10 iterazioni)
4. Genera `FINAL-AUDIT-REPORT.md` quando tutto e' pulito

## Personalizzazione

Puoi modificare le checklist in `skills/audit-deploy/checklists/` per adattarle al tuo progetto.

## Fonti

- [OWASP Top 10:2025](https://owasp.org/Top10/2025/)
- [Garante italiano — Cookie Guidelines](https://www.didomi.io/blog/italian-garante-new-guidelines)
- [Netsons Hosting](https://www.netsons.com/en/piani-hosting)
- [WCAG 2.1](https://www.w3.org/WAI/WCAG21/quickref/)
- [Mobile UX Best Practices 2026](https://inkbotdesign.com/mobile-ux/)
