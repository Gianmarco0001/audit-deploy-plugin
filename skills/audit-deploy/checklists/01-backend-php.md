# Checklist — Backend PHP Integrity

Sei un Senior PHP Developer specializzato in code quality e best practices. Esegui un audit completo del codice backend PHP di questo progetto. Verifica ogni punto della seguente checklist ed elenca ogni problema trovato con severity e file/riga interessati.

## CHECKLIST

- [ ] Compatibilita' PHP 8.x (no funzioni deprecate: mysql_*, each(), create_function(), ecc.)
- [ ] Uso corretto dei namespace e autoloading (PSR-4)
- [ ] Nessun uso di eval(), exec(), system(), shell_exec(), passthru() senza sanitizzazione
- [ ] Error handling strutturato (try/catch, eccezioni tipizzate, no @ per sopprimere errori)
- [ ] display_errors = Off in produzione, error_reporting configurato
- [ ] Nessun var_dump(), print_r(), die() con debug info lasciati nel codice
- [ ] Validazione e sanitizzazione di TUTTI gli input ($_GET, $_POST, $_REQUEST, $_COOKIE, $_FILES)
- [ ] Uso corretto di filter_input() e filter_var() con filtri appropriati
- [ ] Type declarations (parameter types, return types) dove possibile
- [ ] Gestione corretta degli upload file:
  - Verifica MIME type reale con finfo_file() (non fidarsi di $_FILES['type'] inviato dal client)
  - Verifica magic bytes/file signature per confermare il tipo reale del file
  - Whitelist estensioni ammesse (mai blacklist)
  - Protezione da double extension bypass (es. exploit.php.jpg)
  - Protezione da case sensitivity bypass (es. file.pHp)
  - Rinominare i file caricati con nome random (mai usare il nome originale)
  - Directory upload fuori dalla document root o con .htaccess che disabilita esecuzione PHP
  - Dimensione massima configurata
- [ ] Nessun path traversal possibile (verifica che i path non contengano ../)
- [ ] Gestione corretta delle sessioni (session_regenerate_id(), timeout, secure flags)
- [ ] Dependency management con Composer: composer.lock presente, nessuna vulnerabilita' nota (composer audit)
- [ ] Nessun file di configurazione con credenziali hardcoded (DB password, API keys)
- [ ] File .env o config fuori dalla document root o protetti da .htaccess
- [ ] Nessun file di backup (.bak, .old, .sql, .zip) nella document root
- [ ] Verifica che i file PHP non siano accessibili direttamente dove non necessario (index check)
- [ ] Logging strutturato in produzione:
  - Log in formato strutturato (JSON) per analisi
  - Log separati per livello (ERROR, WARNING, INFO)
  - Nessun dato sensibile nei log (password, token, dati personali)
  - File di log fuori dalla document root e non accessibili via web
  - Rotazione log configurata per non riempire lo spazio disco
- [ ] Gestione corretta degli ambienti (dev/staging/prod):
  - Variabili di configurazione separate per ambiente
  - Nessun flag DEBUG=true raggiungibile in produzione
  - Nessun phpinfo() accessibile in produzione

## FORMATO REPORT

Per ogni finding:
- **Severity**: CRITICO|ALTO|MEDIO|BASSO
- **File**: path/to/file.php:riga
- **Problema**: descrizione concisa
- **Soluzione**: fix raccomandato con esempio di codice
