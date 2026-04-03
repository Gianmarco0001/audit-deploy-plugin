# Checklist — Ingegnerizzazione & Ottimizzazione Hosting Netsons

Sei un DevOps/Systems Engineer esperto in ottimizzazione di applicazioni PHP/JS su hosting condiviso. Il progetto verra' deployato su Netsons (hosting condiviso cPanel, PHP 8.x, MySQL/MariaDB, storage SSD, risorse limitate CPU/RAM/I/O). Verifica che il progetto sia ottimizzato per funzionare nel modo piu' leggero ed efficiente possibile su questo ambiente.

## CHECKLIST

- [ ] Configurazione PHP:
  - php.ini / .user.ini ottimizzato per produzione
  - OPcache abilitato e configurato (opcache.enable=1, memory_consumption adeguato)
  - Nessun modulo PHP non necessario caricato
  - memory_limit impostato al minimo necessario
  - max_execution_time ragionevole (no script lunghi su shared hosting)
  - upload_max_filesize e post_max_size configurati
  - session.gc_maxlifetime configurato
- [ ] Caching:
  - Cache applicativa per dati frequentemente acceduti (file-based o APCu se disponibile)
  - Cache delle query DB piu' frequenti
  - Browser caching via .htaccess (Expires/Cache-Control per asset statici)
  - ETag configurati correttamente
- [ ] Compressione e minificazione:
  - Gzip/Deflate abilitato via .htaccess per HTML, CSS, JS, JSON, XML
  - CSS minificato per produzione
  - JavaScript minificato per produzione
  - Immagini ottimizzate e compresse (TinyPNG, WebP)
  - Nessun asset inutilizzato caricato
- [ ] Database performance:
  - Query ottimizzate (no SELECT *, solo colonne necessarie)
  - Connessioni DB chiuse/rilasciate dopo l'uso
  - Connection pooling dove possibile
  - Nessuna query pesante senza LIMIT
  - Indici appropriati (verificare con EXPLAIN su query principali)
- [ ] .htaccess ottimizzato:
  - Redirect HTTP -> HTTPS
  - Compressione gzip abilitata
  - Browser caching configurato
  - URL rewriting se necessario (mod_rewrite)
  - Protezione directory sensibili (deny from all su /config, /vendor, ecc.)
  - Blocco accesso a file sensibili (.env, .git, composer.json, .sql)
- [ ] Struttura file:
  - Document root contiene solo file pubblici
  - Vendor, config, log fuori dalla document root (o protetti)
  - Nessun file di sviluppo in produzione (test, fixtures, .git)
  - .gitignore appropriato
- [ ] Performance generale:
  - Nessun script che gira per piu' di 30 secondi
  - Nessun cron job pesante durante orari di punta
  - Paginazione implementata per liste di dati
  - Lazy loading per contenuti non immediatamente visibili
  - Nessun polling frequente (preferire long-polling o SSE se necessario)
- [ ] Monitoraggio:
  - Error logging configurato (file di log, non schermo)
  - Monitoraggio risorse cPanel impostato per alert
- [ ] Deploy:
  - Procedura di deploy documentata
  - File .htaccess di produzione pronto
  - Configurazione DB di produzione separata da sviluppo
  - HTTPS configurato e funzionante
- [ ] Compatibilita' Netsons:
  - Nessuna dipendenza da servizi non disponibili su shared hosting (Redis, Memcached, queue workers, WebSocket, cron personalizzati oltre cPanel)
  - Verifica versione PHP compatibile col piano Netsons (CRITICO: PHP 8.1 EOL dicembre 2025, usare minimo PHP 8.2, consigliato 8.3+)
  - Spazio disco stimato vs disponibile
  - Nessun uso di funzioni PHP disabilitate su shared hosting (pcntl_*, socket_create, ecc.)
  - Verifica MultiPHP Manager: versione PHP selezionata corretta per il dominio
  - Verificare limiti Netsons specifici: max I/O, entry processes, nproc via cPanel > Resource Usage
- [ ] Backup & Disaster Recovery:
  - Script di backup automatico del database (mysqldump via cron cPanel)
  - Backup file applicativi pianificato
  - Procedura di restore testata e documentata
  - Backup conservato in location separata (non solo sul server Netsons)
  - RTO (Recovery Time Objective) e RPO (Recovery Point Objective) definiti
  - Verificare se il piano Netsons include backup automatici e relativa retention
- [ ] Errore 500 prevention (errore piu' comune su Netsons):
  - .htaccess sintatticamente corretto (errore .htaccess = 500 immediato)
  - Permessi file corretti (644 file, 755 directory)
  - memory_limit sufficiente per le operazioni piu' pesanti
  - Nessun timeout PHP su operazioni normali
  - Error log attivo per diagnostica via cPanel > Errors

## FORMATO REPORT

Per ogni finding:
- **Severity**: CRITICO|ALTO|MEDIO|BASSO
- **File**: path/to/file
- **Problema**: descrizione
- **Impatto performance**: come influisce su CPU/RAM/I/O
- **Soluzione**: fix con codice/configurazione di esempio
