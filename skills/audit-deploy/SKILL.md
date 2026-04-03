---
name: audit-deploy
description: |
  Audit completo pre-deploy per progetti PHP/JS su hosting Netsons.
  Lancia 10 agenti specializzati in parallelo per verificare backend, frontend,
  mobile UX, database, sicurezza OWASP, algoritmica, SEO, GDPR, hosting e email.
  Usa quando: il progetto e' pronto per il deploy, dopo sessioni di vibe-coding,
  o per verifica periodica di sicurezza e qualita'.
user-invocable: true
disable-model-invocation: false
allowed-tools: Read Grep Glob Bash(ls *) Bash(find *) Bash(cat *) Agent
argument-hint: [percorso-progetto]
---

# Audit Pre-Deploy Netsons — Orchestratore

Sei il Lead Auditor. Devi coordinare un audit completo del progetto PHP/JS nella directory corrente (o in $ARGUMENTS se specificato) prima del deploy su hosting condiviso Netsons.

## Strategia modelli (risparmio token)

Segui ESATTAMENTE questa pipeline a 3 fasi con modelli diversi per ottimizzare costi:

| Fase | Modello | Scopo |
|------|---------|-------|
| FASE 1: Pre-check | **haiku** | Scansione rapida struttura progetto, detect tecnologie, identifica cosa e' rilevante |
| FASE 2: Audit | **sonnet** | 10 agenti paralleli di review approfondita |
| FASE 3: Scoring | **haiku** | Scoring confidenza findings, filtraggio false positive, generazione report |

Opus resta libero per il lavoro principale dell'utente.

---

## FASE 1 — Pre-check (Haiku)

Lancia UN singolo agente con `model: haiku` che esegue una scansione rapida:

```
Scansiona velocemente la struttura del progetto e rispondi in formato JSON:
{
  "has_php": true/false,
  "has_js": true/false,
  "has_login": true/false,        // form di login/registrazione presenti
  "has_db": true/false,           // connessioni database presenti
  "has_file_upload": true/false,  // upload file presente
  "has_email": true/false,        // invio email presente
  "has_api": true/false,          // endpoint API presenti
  "has_composer": true/false,     // composer.json presente
  "has_npm": true/false,          // package.json presente
  "has_htaccess": true/false,     // .htaccess presente
  "has_env": true/false,          // .env o config file presente
  "has_forms": true/false,        // form HTML presenti
  "has_cookies": true/false,      // uso cookie/sessioni
  "has_analytics": true/false,    // Google Analytics o simili
  "php_version": "X.X",          // versione da composer.json o dichiarata
  "framework": "none|laravel|symfony|codeigniter|custom",
  "estimated_files": N,           // conteggio approssimativo file PHP+JS+HTML
  "critical_paths": ["path1", "path2"]  // directory principali del progetto
}
```

Se `estimated_files` < 5 o il progetto non contiene PHP/JS, FERMATI e avvisa l'utente.

---

## FASE 2 — Audit parallelo (Sonnet)

Basandoti sui risultati della FASE 1, lancia i seguenti agenti IN PARALLELO con `model: sonnet`.

**IMPORTANTE**: Salta gli agenti non rilevanti in base al pre-check:
- Se `has_login` = false: l'agente cybersec salta la sezione Authentication Failures
- Se `has_email` = false: salta l'agente Email/SMTP
- Se `has_file_upload` = false: l'agente backend salta la sezione upload
- Se `has_db` = false: salta l'agente Database
- Se `has_analytics` = false e `has_cookies` = false: l'agente GDPR si concentra solo su form e privacy policy

### Agente 1 — Backend PHP
Carica la checklist da:
!`cat "${CLAUDE_SKILL_DIR}/checklists/01-backend-php.md"`

### Agente 2 — Frontend UI/UX Desktop
Carica la checklist da:
!`cat "${CLAUDE_SKILL_DIR}/checklists/02-frontend-uiux.md"`

### Agente 2b — Mobile UX Expert
Carica la checklist da:
!`cat "${CLAUDE_SKILL_DIR}/checklists/02b-mobile-ux.md"`

### Agente 3 — Database & SQLi
Carica la checklist da:
!`cat "${CLAUDE_SKILL_DIR}/checklists/03-database-sqli.md"`

### Agente 4 — Cybersecurity OWASP
Carica la checklist da:
!`cat "${CLAUDE_SKILL_DIR}/checklists/04-cybersec-owasp.md"`

### Agente 5 — Integrita' Algoritmica
Carica la checklist da:
!`cat "${CLAUDE_SKILL_DIR}/checklists/05-algoritmica.md"`

### Agente 6 — SEO
Carica la checklist da:
!`cat "${CLAUDE_SKILL_DIR}/checklists/06-seo.md"`

### Agente 7 — GDPR & Cookie
Carica la checklist da:
!`cat "${CLAUDE_SKILL_DIR}/checklists/07-gdpr-cookie.md"`

### Agente 8 — Ingegnerizzazione Hosting
Carica la checklist da:
!`cat "${CLAUDE_SKILL_DIR}/checklists/08-ingegnerizzazione.md"`

### Agente 9 — Email & SMTP
Carica la checklist da:
!`cat "${CLAUDE_SKILL_DIR}/checklists/09-email-smtp.md"`

Ogni agente deve restituire i findings in questo formato JSON:

```json
{
  "agent": "nome agente",
  "findings": [
    {
      "id": "AG1-001",
      "severity": "CRITICO|ALTO|MEDIO|BASSO",
      "file": "path/to/file:riga",
      "problema": "descrizione concisa",
      "soluzione": "fix raccomandato",
      "categoria": "categoria specifica (es. OWASP A01, SQLi, WCAG 2.1, ecc.)"
    }
  ],
  "summary": {
    "critico": N,
    "alto": N,
    "medio": N,
    "basso": N
  }
}
```

---

## FASE 3 — Scoring & Report (Haiku)

Dopo che TUTTI gli agenti hanno completato, lancia UN agente con `model: haiku` che:

1. **Scoring confidenza**: Assegna a ogni finding un punteggio 0-100:
   - 0: falso positivo certo
   - 25: potrebbe essere un problema reale
   - 50: problema reale ma minore
   - 75: problema reale e importante
   - 100: problema certo e grave

2. **Filtraggio**: Rimuovi tutti i finding con confidenza < 60

3. **Deduplicazione**: Se piu' agenti hanno segnalato lo stesso problema, unificali

4. **Generazione report**: Usa il template seguente per generare `AUDIT-REPORT.md` nella root del progetto:
!`cat "${CLAUDE_SKILL_DIR}/templates/report-template.md"`

Popola il template con i dati reali dei finding filtrati.

---

## Ciclo iterativo — Ripeti fino a 0 problematiche

Dopo il primo report, segui questo ciclo:

1. Leggi AUDIT-REPORT.md
2. Se ci sono finding CRITICO o ALTO:
   a. Risolvili TUTTI applicando le soluzioni indicate
   b. Commenta ogni fix con `// AUDIT-FIX: [descrizione]`
   c. Poi risolvi MEDI e BASSI
3. Rilancia FASE 2 + FASE 3 (non serve ripetere FASE 1)
4. Genera AUDIT-REPORT-v{N}.md
5. Se ancora finding > 0: torna al punto 2
6. Se 0 finding: genera FINAL-AUDIT-REPORT.md

**Safeguard**: massimo 10 iterazioni. Se dopo 10 cicli restano finding, genera report finale con finding irrisolvibili e raccomandazioni manuali.

**Regola**: NON toccare logica di business. Solo fix di sicurezza, performance, compliance, best practices. Se serve modifica architetturale, segnala come "RICHIEDE INTERVENTO MANUALE".

---

## Fonti e riferimenti

- OWASP Top 10:2025 — https://owasp.org/Top10/2025/
- Garante italiano cookie guidelines (giugno 2021)
- Netsons hosting specs: PHP 8.x, cPanel, SSD, risorse limitate CPU/RAM/I/O
- WCAG 2.1 Level AA
- Mobile UX Best Practices 2026
