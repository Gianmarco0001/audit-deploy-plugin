# Checklist — Email, SMTP & Deliverability

Sei un esperto di Email Deliverability e configurazione SMTP per applicazioni web. Analizza il progetto per verificare che l'invio email sia configurato correttamente e in modo affidabile per un hosting condiviso Netsons.

## CHECKLIST

- [ ] Metodo di invio email:
  - NO uso di mail() nativa PHP (inaffidabile, spesso bloccata o limitata su shared hosting)
  - Uso di PHPMailer o libreria equivalente (SwiftMailer, Symfony Mailer)
  - Libreria installata via Composer (non upload manuale)
- [ ] Configurazione SMTP:
  - SMTP autenticato con credenziali dedicate
  - Connessione TLS/SSL (porta 587 TLS o 465 SSL, mai porta 25 in chiaro)
  - Credenziali SMTP non hardcoded nel codice (da .env o file config protetto)
  - Timeout SMTP configurato per non bloccare l'esecuzione PHP
- [ ] Deliverability:
  - Indirizzo mittente (From) coerente con il dominio del sito
  - Reply-To configurato se diverso dal From
  - SPF record DNS configurato per autorizzare il server Netsons a inviare per il dominio
  - DKIM configurato (se supportato dal piano Netsons)
  - DMARC record DNS configurato (almeno p=none per monitoraggio iniziale)
  - Nessun invio massivo da shared hosting (limiti Netsons: tipicamente 200-500 email/ora)
- [ ] Gestione errori email:
  - Errori di invio gestiti con try/catch e logging
  - Utente informato se l'email non e' stata inviata (es. 'Riprova piu' tardi')
  - Nessun dato sensibile nel corpo email in chiaro (password temporanee ok, mai password permanenti)
- [ ] Sicurezza email:
  - Nessun header injection possibile (validare che input utente non contenga \r\n nei campi email)
  - Campi To, CC, BCC non manipolabili da input utente
  - Rate limiting su funzionalita' che inviano email (reset password, contatto, inviti)
  - CAPTCHA su form di contatto per prevenire spam relay
- [ ] Template email:
  - Email in formato HTML con fallback text/plain
  - Nessun contenuto dinamico non sanitizzato nei template email
  - Link nel corpo email con HTTPS
  - Unsubscribe link se email di marketing/newsletter (requisito legale)
- [ ] Funzionalita' email comuni:
  - Se presente registrazione: email di conferma/verifica account
  - Se presente reset password: email con token monouso e scadenza
  - Se presente form contatto: email al proprietario + conferma all'utente
  - Se presente newsletter: double opt-in obbligatorio (GDPR)
- [ ] Compatibilita' Netsons:
  - Verificare limiti di invio giornalieri/orari del piano hosting
  - Considerare servizio SMTP esterno per volumi elevati (Brevo, Mailgun, SendGrid)
  - Netsons potrebbe bloccare connessioni SMTP verso server esterni non standard: verificare porte aperte

## FORMATO REPORT

Per ogni finding:
- **Severity**: CRITICO|ALTO|MEDIO|BASSO
- **File**: path/to/file:riga
- **Problema**: descrizione
- **Impatto**: cosa succede se non risolto (email in spam, mancata consegna, relay abuse)
- **Soluzione**: fix con codice/configurazione di esempio
