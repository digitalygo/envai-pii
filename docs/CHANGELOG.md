# Changelog / note di modifica

Registro delle modifiche significative alla pipeline di training, con motivazione.
Le voci più recenti in alto. (Codice: `src/training/train_pii.py` salvo diverso.)

---

## 2026-12-31 - Correzioni di sicurezza del container GPU

Il gate Trivy ha bloccato l'immagine candidata Alpha.2 per 19 finding HIGH. La ricetta installa esplicitamente le versioni corrette dei 18 pacchetti Bookworm già presenti (APT, util-linux, PAM, libzstd, shadow e zlib), disabilitando i retry APT durante il download; nessun broad upgrade o bypass di firma. Transformers 5.25.0 corregge CVE-2026-145808 e richiede tokenizers 0.23.3 e huggingface-hub 2.4.0. Modello, contratto PII e gate invariati.

## 2026-12-31 - Compatibilità GPU Blackwell

La ricetta GPU usa PyTorch 2.13.0 `cu129` (CUDA 12.9) invece di `cu126`, mantenendo invariati modello v1.5.0, API e configurazione del servizio. La build verifica i kernel compilati per Blackwell `sm_120`, Hopper `sm_90` e Ampere/Ada (compatibilità binaria della famiglia `sm_8x`) senza interrogare una GPU del builder. Inferenza e cold start su hardware Verda restano da verificare sulla release pubblicata.

## 2026-11-02 - Servizio Verda N8 e B8 abilitato con scale-to-zero

Il tentativo 5 sulla stessa L40S e immagine `v1.0.0-dev.8` supera l'accettazione live: otto worker CUDA/float32 a B8, cold HTTP 200 canonico in circa 39 s, salute/auth e 72/72 risposte valide a CC8/CC16. Osservati evento nativo di scale-to-zero e due letture a zero distanti oltre 5 s. Servizio healthy, non in pausa, min 0/max 1/CC16/TTL600; una sola resume, nessuna pausa finale o nuova release. Root 1246 test e client 62 PASS, delta privato coperto al 100%. Dettagli nel [report della messa online](../substrate/traces/reports/2026-11-02-verda-n8-b8-online.md).

---

## 2026-11-02 - Tentativo precedente bloccato per posizionamento del provider

La messa online di `envai-pii-test` non e' stata raggiunta: il provider non ha posizionato la replica (indicazione di nodi non disponibili, classificazione locale `no_nodes_available`) e l'accettazione live finale e' `FAIL`. Il deployment e' in stato failure-safe: `paused`, `min=0`, `0` repliche. Sorgente, immagine `v1.0.0-dev.8` e oracolo sono invariati; nessuna release.

Nel client privato, `62` test passano (`5/5` linee modificate nel recupero) e la suite root passa con `1246` test. Non c'e' prova di GPU a freddo, stock globale o allocazione fisica in questo giro.

Dettagli: [report del 2026-11-02](../substrate/traces/reports/2026-11-02-verda-online-capacity-blocker.md).

---

## 2026-11-01 - Immagine ordinaria `v1.0.0-dev.8` (`N8 / B8`) pubblicata e rollout su Verda parziale/bloccato

L'immagine GPU legge `PII_GUNICORN_WORKERS` all'avvio (valori canonici da `1` a `8`, default `1`) senza un override CLI fisso (`--workers 1` rimosso solo da `Dockerfile.gpu`, mantenuto nel `Dockerfile` CPU). Il detector v1 supporta `PII_MODEL_BATCH_SIZE=1/4/8/16`, mantenendo `1` come default e separando richieste, file e tratti protetti con validazione fail-closed (`normalize_batch_results`). Pesi v1.5.0, precisione `float32`, indice `cu126`, autenticazione e contratto API restano invariati. Con `PII_VERIFY_MODEL_STARTUP=1`, ogni worker verifica `cuda:0` e `float32` (`parameter_bytes=1230259380`, `buffer_bytes=512`) ed esegue un warmup sintetico reale (`6252` parole `"neutral"`, `63` chunk) prima di servire richieste (`8` chiamate a `B8` con coda di `7`), emettendo solo metadati numerici su `PII_WORKER_READY` (`/health` non costituisce una barriera globale degli `8` processi).

- **Sorgente e pubblicazione CI (`v1.0.0-dev.8`):** commit `8773c86895577c6040c2cbc6fd2438bfea7d7ef8` su `dev` (albero `c17d0aa5864a652edfad56fffc27c98d2b6cdcbb`, pacchetto sorgente di `12` file `7dc956b761e4b27100249be3bf9e10053d96286d5809b5b9127167a67a6162eb`, `950` test del rilascio superati senza skip in `43,816 s` su Python 3.11 e su Python 3.11/3.13/3.14 in CI, `1246` test superati nel worktree completo in `72,839 s`, copertura delta produzione `217/235` pari al `92,34%` e test `680/691` pari al `98,41%`, `quality-gate-b` (primario DeepSeek noto offline) e `security-review-specialist-a` PASS). [Release 41342246921](https://github.com/digitalygo/envai-pii/actions/runs/41342246921) e [docker-publish 41342296083](https://github.com/digitalygo/envai-pii/actions/runs/41342296083) hanno pubblicato `ghcr.io/digitalygo/envai-pii@sha256:9d7a579b45513a0ae6de01298e7312e3f849fdef98c84ccc6238541a345c6f53` (configurazione `sha256:9d7ffed2d5008d745321f7740feb6476a16e9261f0340f9620744e908a37aab4`, tag `1.0.0-dev.8`, `dev`, `1.0.0-dev.8-8773c8689557`, scansione Trivy `0 blocker(s), 239 unfixed ignored`, residuo non zero). `main` (`30d6f9c...`) resta invariato.
- **Configurazione di `envai-pii-test`:** rimossi l'overlay diagnostico `N16 / B8` e tutte le `97` variabili carrier `ENVAIPI_VERDA_*_ARCHIVE_*` (snapshot di rollback `0600` privo di segreti salvato privatamente); applicati l'immagine `1.0.0-dev.8`, `entrypoint_overrides.enabled=false`, le `11` variabili ordinarie in chiaro (`PII_AUTH_MODE=upstream`, `PII_ANALYSIS_TIMEOUT_SECONDS=60`, `PII_GUNICORN_WORKERS=8`, `PII_MODEL_BATCH_SIZE=8`, `PII_VERIFY_MODEL_STARTUP=1`, `PII_MAX_CONCURRENT_ANALYSES=16`, `PII_MAX_QUEUED_ANALYSES=32`, `PII_QUEUE_TIMEOUT_SECONDS=30`, `OMP_NUM_THREADS=1`, `MKL_NUM_THREADS=1`, `TOKENIZERS_PARALLELISM=false`) e lo scaling `min=0`, `max=1`, `concurrent_requests_per_replica=16`, `queue_message_ttl_seconds=600` (in `9` mutazioni complessive a deployment `paused`).
- **Esito parziale e bloccato della validazione live:** nella seconda e ultima attivazione GPU autorizzata (`22:54:02.648537Z`, pod `envai-pii-test-5c77d7d87d-fc5n6`, dopo una prima attivazione `21:27:16Z` fermata da un bug del primo client che confrontava lo SHA-256 wire `b9b5b91f...` con l'hash JSON canonico `ddda56ee...` e dopo la correzione offline del client `85cc88f8...` con `34` test offline passati, `95,91%` di copertura delta e `quality-gate-b` primo FAIL poi PASS; la diagnosi intermedia su `cu130` vs `cu126` e' falsa e ritirata), tutti gli `8` worker (`PID 202..209`) hanno emesso `PII_WORKER_READY` (`11,128448 s` da `Listening at`, `34,837916 s` dal resume accettato) e il `POST /api/v1/analyses` a freddo (`35,746288 s`) ha restituito `HTTP 200` (`45746` byte wire) con SHA-256 JSON canonico esatto `ddda56ee9282f89ecc09aac2e33ae632e97a93e45105bb6da3a294b9d9755f40`. Alle `22:54:45.239459Z` il client si e' fermato a `auth_pre_positive` (`pod_zero_unknown_or_churn`) prima delle sonde `/health`/auth post-cold (`0` eseguite), del benchmark `CC8`/`CC16` (`0/72`, `N/A`) e dello scale-to-zero naturale: la guardia `running_replica_cohort` del client richiedeva `entry["name"]` su `/replicas`, mentre lo schema OpenAPI ufficiale di Verda (`ReplicaInfo`) definisce `id`, `status` e `started_at` senza `name` (payload grezzo di `/replicas` all'errore non persistito). La chiusura failure-safe ha confermato `status: "paused"`, `min_replica_count=0` e `0` repliche attive alle `22:55:17.079104Z` e alle `23:06:00.268201+00:00` (solo pausa forzata verificata, non scale-to-zero naturale).

Dettagli: [report sul rollout dell'immagine ordinaria N8 e B8](../substrate/traces/reports/2026-11-01-verda-n8-b8-ordinary-image-rollout.md), [worker GPU e batching all'avvio](gpu-worker-startup.md), [guida Verda](verda-service.md) e [automazione CI e GHCR](ci-release.md).

---

## 2026-10-30 - Confronto di 8, 12 e 16 copie del modello a B8 e tempi di avvio

Completata la nuova serie 3x6 a batch fisso `PII_MODEL_BATCH_SIZE=8` (`B8`) con `8`, `12` e `16` copie del modello su singola L40S (`envai-pii-test`, `float32`, immagine `1.0.0-dev.7`): `402/402` richieste HTTP `200` validate per conteggio (`1206/1206` totali su `81` raffiche e `27` gruppi per matrice, un warmup escluso per matrice e zero replay), con un controllo `N8` fresco (`copy-20261029-n8`) senza riutilizzare la riga `B8` della serie precedente. A concorrenza `32`, il throughput e' `3,861909 req/s` (`N8`, media `5,971478 s`, p95 `8,015375 s`), `4,001195 req/s` (`N12`, `+3,60665%` vs `N8`, media `5,793653 s`, p95 `7,899093 s`) e `3,818058 req/s` (`N16`, `-1,13547%` vs `N8`, media `5,637245 s`, p95 `8,197978 s`), senza guadagno materiale netto; a `CC16` guida leggermente `N16` (`3,726926 req/s` contro `3,675123` di `N8` e `3,602240` di `N12`). L'avvio same-pod Gunicorn (`Listening -> all ready`, una osservazione per conteggio) cresce da `15,450720 s` (`N8`) a `17,542707 s` (`N12`) e `19,874904 s` (`N16`, `+4,424184 s` / `+28,63416%`), mentre la VRAM massima sale da `14,106934 GiB` (`70,224%` libera su `47,376160 GiB`) a `21,160950 GiB` (`55,334%` libera) e `28,213013 GiB` (`40,449%` libera). **`8` copie con `B8` (`N8 / B8`) sono raccomandate come miglior compromesso candidato tra risorse, avvio e throughput fino a `32` client**, senza cambiare il default `1` nel sorgente ne' promuovere automaticamente il profilo.

Esteso il pacchetto diagnostico di 21 file (`46d02491337709447e475ebaca92e61f444bf0ae9871f638a04ffce585047a0e`, archivio XZ `17216` byte `015dd46695c207a36af412bafde7e96031ccce1c5b81ae5a34726f9bbe13dcdb`, `56` argomenti comando e `56` env carrier) mantenendo invariato il core applicativo (`app.py`, `model_batching.py`): **1233 test superati senza skip** (`74,308 s`), copertura delta produzione `412/443` (`93,0023%`) e test `946/949` (`99,6839%`), `quality-gate-a` PASS su codice ed esecuzioni live e `security-review-specialist-a` PASS sul pacchetto di preparazione `2979376b44178d5a6568c421d8a529ec86372d9282010621901e9c07fc822acf` (seguito solo dalla disambiguazione numerica offline in `startup.py`). Conservati il primo tentativo `N8` rifiutato con HTTP `400` prima dell'attivazione (`n8-b8/`) e lo startup `partial_only` di `N8` recuperato in sola lettura (`leader-n8-startup.json`). Stato finale verificato alle `2026-10-30T00:44:20.956746+00:00`: `paused`, minimo `0`/massimo `1`/concorrenza `32`, zero repliche, profilo diagnostico `N16 / B8` inattivo. Nessun commit, push, release o altra risorsa.

Dettagli nel [report su 8, 12 e 16 copie e startup](../substrate/traces/reports/2026-10-30-copy-count-startup.md), nella [guida Verda](verda-service.md) e nella [guida del batching](chunk-batching.md).

---

## 2026-10-29 - Confronto batching completato e GPU spenta

Completate le matrici B4/B8/B16: 402/402 richieste corrette per variante, stesso oracolo del B1 preservato senza ripeterlo. A concorrenza32, B8 raggiunge 4,027 richieste/s contro 2,254 di B1 (+78,68%), con media5,975s e p958,248s; B16 ha media5,598s e p958,063s ma throughput3,920 richieste/s. B8 e' il candidato per una futura validazione di produzione, non una modifica automatica del default1 o un'immagine pubblicata.

Aggiunti collector riutilizzabile e test del trasporto: 1187 test superati senza skip, copertura linee866/934 (92,72%), quality e security PASS sul nuovo pacchetto. Il core precedentemente verificato resta invariato. Il timeout di raccolta finale B16 e i tentativi intermedi sono conservati; l'audit storico indipendente chiude la raccolta senza rieseguire richieste. Finale verificato: paused, minimo0/massimo1/concorrenza32, zero repliche. Nessun commit, push, release o altra risorsa.

Dettagli, guardie di memoria e limiti del singolo fixture nel [report completo del confronto batching](../substrate/traces/reports/2026-10-28-chunk-batching.md).

---

## 2026-10-29 - B1 verificato, B4 fermo per credito e spegnimento finale richiesto (storico)

La replica tornata disponibile ha completato402/402misure B1 valide; il parent ha auditato279campioni GPU attivi. B4 e' ora configurato ma la ripresa e' stata rifiutata con `insufficient_funds`; nessun warmup o benchmark B4, B8/B16 mai applicati. Stato verificato: paused con zero repliche, minimo desiderato ancora1.

L'utente richiede **minimo0, pausa e zero repliche verificate dopo tutti i test**: sostituisce il precedente mantenimento caldo. Il cambio finale e' ancora pendente, il compute e' gia' fermo nella pausa attuale. Nessuna nuova macchina, ricarica automatica, immagine pubblicata o guadagno di batching dichiarato. [Stato e risultati parziali](../substrate/traces/reports/2026-10-28-chunk-batching.md).

---

## 2026-10-28 - Batching dei chunk implementato, confronto L40S bloccato

Aggiunto `PII_MODEL_BATCH_SIZE=1/4/8/16` per raggruppare i chunk della stessa analisi v1, con default `1`. Restano separati richieste, file e tratti protetti; risultati multi-chunk malformati falliscono senza output parziale. Deadline cooperativa per gruppo, nessuna modifica a pesi, precisione, legacy o schema wire.

- verifiche indipendenti: 1119 test senza skip su Python 3.11 e 3.14, copertura eseguibile del delta 550/551 (99,82%), qualita' e sicurezza mirata superate;
- nessuna nuova immagine pubblicata: l'immagine `dev.7` da sola non riconosce il parametro. Il confronto diagnostico e' stato fermato prima di qualsiasi inferenza, sia per le env unite dal PATCH del provider sia per `SchedulingFailed` con L40S non disponibile;
- stato Verda verificato alle 14:40:37Z: `unhealthy`, non in pausa, minimo 1/massimo 1/concorrenza 32, replica in `error`, nessuna GPU running. Nessun batch maggiore di 1 attivato e nessun guadagno misurato.

Dettagli: [guida del batching](chunk-batching.md) e [report con stato e limiti](../substrate/traces/reports/2026-10-28-chunk-batching.md).

---

## 2026-10-26 - Verda CUDA 12.6 verificata su GPU e scale-to-zero

L'immagine `1.0.0-dev.7` (`cu126`, sorgente `4c4db76ee1712283ba8f5778da70871b2b43e169`, [pubblicazione 40402660173](https://github.com/digitalygo/envai-pii/actions/runs/40402660173)) e' stata distribuita sul deployment Verda `envai-pii-test` e provata su GPU reale con dati sintetici.

- riferimento distribuito: `ghcr.io/digitalygo/envai-pii@sha256:c1d9d9c089047f7c1e4b7b0815e91a12cd810c963ddb58ba1f0da1233e961714`; un solo PATCH `200` ha cambiato solo l'immagine, tutti gli altri parametri invariati (una L40S, min 0, max 1, concorrenza 1, porta 5005, `/health`, comando predefinito, solo `PII_AUTH_MODE=upstream` e timeout 60, nessuna chiave provider, token locale o mount);
- verifiche: salute GPU reale, JSON con email, riuso del seed, TXT, guardrail testo/PDF mascherati, route legacy `analyze` e `preview/pdf` tutti `200`; maschera JSON reale, delta esatto e `no-store` verificati in modo indipendente; 30 sonde negative su 15 route con `404` testuale del provider di 19 byte, route applicative note `200` con chiave valida; percorsi sconosciuti con `404` applicativi distinti dal rifiuto del provider e `healthz` `200`;
- il `404` e' il rifiuto osservato del provider, non piu' un difetto di routing. La prima esecuzione si era fermata perche' il client classificava come errore un `404` atteso; chiusura limitata con attese per route corrette;
- scale-down naturale: ultimo traffico `22:17:08.419Z`, `ReplicaDeleted`/`ScaledToZero` alle `22:19:14Z` (circa 125,6 s; scale-down configurato 60 s, non garantito); stato finale `HEALTHY`, non in pausa, 0 repliche. Il prossimo invio puo' avviare a freddo una GPU (osservato: prontezza al primo avvio con download 237,8 s, con immagine in cache 37,7 s, non SLA);
- endpoint [Verda](https://containers.datacrunch.io/envai-pii-test/) con Bearer di inferenza dedicata, non il client secret cloud; nessuna chiave pubblicata;
- CI: 901 test su Python 3.11, 3.13 e 3.14; scansione 0 bloccanti e 287 non corretti ignorati (non zero). Copertura di produzione N/A (solo configurazione). Revisioni di sorgente e configurazione e giudizio di sicurezza mirato sulle evidenze live superati per il perimetro verificato. Nessuna certificazione di accuratezza, GDPR, anonimizzazione completa dei PDF o capacita'. Le voci `dev.6`/`CUDA 13`/`12080` restano storiche.

Dettagli: [guida Verda](verda-service.md), [CI e release](ci-release.md).

---

## 2026-10-26 - Immagine CUDA 12.6 pubblicata, aggiornamento Verda ancora in sospeso

La [pipeline immagine 40402660173](https://github.com/digitalygo/envai-pii/actions/runs/40402660173) ha pubblicato `1.0.0-dev.7` dal sorgente `4c4db76ee1712283ba8f5778da70871b2b43e169`. Installazione reale di `torch==2.13.0+cu126`, controllo CUDA 12.6 e `pip check` superati. Suite CI su Python 3.11, 3.13 e 3.14 riuscita; 901 test locali senza skip. Modello e release PyTorch invariati.

- manifest verificato: `sha256:c1d9d9c089047f7c1e4b7b0815e91a12cd810c963ddb58ba1f0da1233e961714`; configurazione `sha256:feb376bc156db28f44f81a3864fcb3c98a9391daa33f1908e34c85061b5f5de0`, label del sorgente coerente, utente non root e healthcheck conservati, nessun opt-out di autenticazione incorporato;
- scansione con policy invariata: zero rilievi bloccanti e 287 vulnerabilita' non corrette ignorate. Non e' un risultato di zero vulnerabilita';
- deployment Verda ancora su `dev.6`, in pausa con zero repliche. PATCH della nuova immagine, inferenza CUDA e verifica esterna dell'autenticazione non ancora completati;
- copertura di produzione non applicabile per il cambio di packaging e configurazione. Nessun nuovo codice applicativo o modello, nessuna operazione RunPod.

Dettagli: [stato e limiti Verda](verda-service.md#risultati-e-limiti-verificati).

---

## 2026-10-26 - Immagine GPU CUDA 12.6 con PyTorch invariato

Dopo che l'host Verda ha esposto l'API CUDA 12.8 (`12080`) e ha rifiutato l'immagine `cu130`, l'utente ha approvato (`ok, procedi`) il passaggio del packaging a `cu126` mantenendo PyTorch 2.13.0 e il modello v1.5.0. Il sorgente (`Dockerfile.gpu`, `src/app/requirements-gpu.txt`, test) e' gia' aggiornato; questa voce aggiorna la documentazione corrente.

- motivazione: ridurre il requisito del driver host da CUDA 13 a CUDA 12.6; pin accoppiato `torch==2.13.0+cu126` dall'[indice ufficiale cu126](https://download.pytorch.org/whl/cu126/torch/);
- verifica: suite locale con 901 test superati, senza skip. Configurazione e packaging: copertura di produzione N/A, nessun codice applicativo modificato;
- invariati: tutti gli altri pin, il modello v1.5.0 e il comportamento dell'API;
- stato storico prima della pubblicazione: giudizio di qualita' e revisione di sicurezza mirata del sorgente superati; pubblicazione dell'immagine e prova dal vivo su GPU erano ancora in sospeso (la pubblicazione e' ora completata, vedi voce successiva sopra). Le immagini pubblicate `dev.3`, `dev.4` e `dev.6` e le misure storiche, inclusi i 6,14 GiB, restano `cu130` e richiedono CUDA 13. Nessuna azione RunPod o Verda e' stata eseguita; il deployment Verda resta su `dev.6`, in pausa.

Dettagli: [guida Verda](verda-service.md#risultati-e-limiti-verificati), [requisiti host RunPod](runpod-service.md#immagine-gpu-e-requisiti-host).

---

## 2026-10-26 - Chiave Verda fornita, avvio bloccato dal driver CUDA

La chiave di inferenza e' disponibile. Una sola riattivazione controllata di `envai-pii-test`, con configurazione e immagine `1.0.0-dev.6` invariate, ha scaricato correttamente l'immagine ma il worker non e' riuscito ad avviare CUDA.

- log verificati: `The NVIDIA driver on your system is too old (found version 12080)`, poi `RuntimeError: CUDA is unavailable.`; l'host espone l'API CUDA 12.8, incompatibile con la wheel `cu130` dell'immagine;
- nessun caricamento del modello o test di inferenza/PDF completato; due health call con chiave sono scadute lato client. Non e' piu' un blocco per chiave mancante;
- dopo un resume e una pausa condizionale il deployment e' **in pausa, zero repliche**; nessun cambio a immagine, pin, configurazione, modello o RunPod;
- una build CUDA 12.6 con la stessa versione PyTorch 2.13.0 e' un'opzione da approvare e validare, non una correzione gia' applicata. Test e copertura del nuovo delta di repository non applicabili: solo operativita' e documentazione, sorgente invariato.

Dettagli e limiti: [diagnosi del servizio Verda](verda-service.md#risultati-e-limiti-verificati).

---

## 2026-10-26 - Deployment Verda creato, collaudo bloccato e servizio in pausa

Pubblicata e verificata l'immagine `1.0.0-dev.6` dal sorgente `8d8b4d583e550fd832f0d361a6702bb52552a0a4`, digest `sha256:7acfb87640edb9f81c6635c593cd8544ca92b7219b780a83f4f93b8974ef2cce`. La scansione passa con zero rilievi bloccanti e 258 vulnerabilita' non corrette ignorate, non zero vulnerabilita'. Le librerie OpenSSL sono aggiornate a `3.0.22-1~deb12u2`; `dev.5`, bloccata dal gate, non e' stata distribuita.

- creato esattamente un deployment `envai-pii-test`, L40S x1, minimo 0 e massimo 1 replica, concorrenza 1, porta e probe `5005` con `/health`, comando dell'immagine, `PII_AUTH_MODE=upstream`, nessun token locale o chiave del provider nel container;
- configurazione riletta e coerente; l'endpoint dichiarato dal provider restituisce `404` testuale alle chiamate senza chiave o con chiave non valida, non una risposta dell'app. Non e' prova di bypass, ma non soddisfa il collaudo atteso `401` o `403`;
- manca la chiave di inferenza separata: nessuna inferenza o prova positiva GPU su Verda e nessuna accettazione completa. Stato finale indipendentemente verificato: **in pausa, zero repliche**;
- sorgente: 899 test locali superati senza skip, test CI su tre versioni Python superati, copertura del delta di autenticazione 24/26 (92.31%). Configurazione Docker e deployment: copertura di produzione non applicabile. Revisioni di sorgente e proposta di configurazione superate, verifica del confine esterno ancora bloccata. RunPod e `main` invariati.

Dettagli: [guida Verda con risultati e limiti](verda-service.md#risultati-e-limiti-verificati).

---

## 2026-10-26 - Aggiornamento OpenSSL richiesto dal gate dell'immagine GPU

La pubblicazione `v1.0.0-dev.5` ha costruito il container ma il gate Trivy ha bloccato due rilevamenti `HIGH` correggibili di `CVE-2026-84782`. I pacchetti `openssl` e `libssl3` ereditati dalla base non venivano aggiornati dalla sola installazione delle dipendenze applicative.

- `Dockerfile.gpu` richiede ora esplicitamente entrambi i pacchetti nello stesso blocco `apt-get update`, installazione e pulizia, per ottenere la correzione Debian bookworm `3.0.22-1~deb12u2` o successiva;
- nessun aggiornamento esteso del sistema, modifica ai pin CUDA o ML, al modello, alla base fissata per digest o alla policy della scansione;
- test statici verificano pacchetti, ordine delle operazioni e assenza di opzioni apt non sicure. Copertura del delta di produzione non applicabile: configurazione Docker, non nuove righe Python eseguibili;
- la prima immagine bloccata non e' stata distribuita. La pubblicazione sostitutiva e la verifica su Verda restano da completare.

Fonte: [registro di sicurezza Debian per OpenSSL](https://security-tracker.debian.org/tracker/source-package/openssl).

---

## 2026-10-26 - Autenticazione a monte opzionale (`PII_AUTH_MODE=upstream`)

Modifica del sorgente per provider che autenticano i chiamanti prima del container. Solo il valore esatto `PII_AUTH_MODE=upstream` nell'ambiente del server salta il token locale nella factory, nel probe di salute, nel wrapper globale e nel guscio guardrail; qualsiasi altro valore (assente, vuoto o diverso) mantiene il Bearer locale `PII_API_TOKEN`. Le impostazioni predefinite dell'immagine non cambiano.

- invariati: CUDA obbligatoria, prontezza del modello, limiti, ammissione, `Cache-Control: no-store` e campi wire (nessun cambio di schema);
- rischio: in modalita' upstream il servizio non autentica da solo, quindi e' sicuro solo se il provider protegge ogni route e nessun chiamante non fidato raggiunge il container; non usarla sul proxy pubblico di RunPod;
- verifiche del leader: suite completa di 898 test senza skip, copertura del delta 24/26 (92.31%); giudizio di qualita' e revisione di sicurezza mirata del sorgente superati;
- nessuna distribuzione verificata: l'utente ha approvato dev e deploy su Verda, ma tag pubblicato e URL non sono ancora pronti e nulla e' stato applicato o provato.

Dettagli: [guida di test Verda](verda-service.md), [guida del servizio RunPod](runpod-service.md) e [contratto API](GUARDRAIL_API.md#authentication).

---

## 2026-10-26 - Esperimento con coda a 4 modelli fissi (solo documentazione)

Cattura parziale: round 0..6 completi (224 richieste), round 7 incompleto (escluso), round 8 assente; nessun `ERROR` registrato ma ultime 40 richieste non verificabili per timeout dei log nativi. Confronto bilanciato su 64 richieste per livello (CC4, CC8, CC16, 4 modelli, B16, una A40): QPS `3.394969`, `3.342771`, `3.351383`; a CC16 circa il 71% della media e' attesa nel gate nativo. Aumentare le richieste non ha aumentato il QPS; la latenza e' cresciuta quasi interamente per l'attesa.

- non e' una release ne' un'ottimizzazione abilitata: nessuna modifica a sorgente, API, pin, dtype o precisione; il candidato (4 attive in totale con coda limitata a monte) richiede implementazione e validazione;
- Pod `38bhifvthu51px` spento su richiesta dell'utente alle 23:31:46 UTC e `EXITED` verificato alle 23:31:48 UTC; configurazione baseline ripristinata, nessuna eliminazione;
- verifiche sorgente: 856 test del repository superati, copertura del delta 667/802 (83.167%).

Dettagli: [capacita' di una singola GPU](runpod-single-gpu-capacity.md) e [guida del servizio RunPod](runpod-service.md).

---

## 2026-10-25 - Report sulla capacita' di una singola GPU (solo documentazione)

Esperimento diagnostico autorizzato di 15 minuti sul Pod `38bhifvthu51px` (una A40): 22 casi, 240 richieste misurate tutte `200` e valide, 0 skip, 0 errori. Il budget di 2 client era il budget seriale di allora, non un limite della GPU. Su una copia il batch di 16 chunk e' il migliore tra quelli provati (`1.877386x` rispetto a batch 1); 4 copie del modello sulla stessa GPU danno `3.013062` QPS aggregati contro `1.403390` di una copia a 16 client (`2.146990x`), con contesa GPU osservata e VRAM globale usata `6971129856` byte.

- non e' una release ne' una funzione distribuita: il servizio pubblico resta con un worker, batch 1 e ammissione 4 attive, 4 in coda, 5 s; il candidato richiede implementazione e validazione con carico HTTP e accuratezza. Il Serverless minimo 0 e massimo 1 e' solo una proposta;
- limiti: chiamate dirette al core senza HTTP, due ondate brevi, campioni piccoli, utilizzo GPU ad alta frequenza non disponibile;
- sorgente invariato: 93 test temporanei e 856 test del repository superati senza skip, copertura `89.18%`; Pod ripristinato alla configurazione baseline, acceso a `0.59` USD/h.

Dettagli: [capacita' di una singola GPU](runpod-single-gpu-capacity.md), [benchmark di carico e prezzi](runpod-load-pricing.md) e [guida del servizio RunPod](runpod-service.md).

---

## 2026-10-25 - Benchmark autorizzato di costo e carico sul Pod `38bhifvthu51px`

Con l'autorizzazione dell'utente e' stato eseguito un benchmark personalizzato in Python (k6 non installato), con dati sintetici, sul Pod `38bhifvthu51px` (A40 x1, `0.59` USD/h, immagine `v1.0.0-dev.4`). Traffico dalle `18:15:42.609Z` alle `18:23:54.253Z` (491,644 s), 1075 chiamate (6 di preflight), 1044 risposte `200` validate e 25 `429` attese, nessun errore di rete, `5xx` o di validazione.

- costo del solo Pod caldo e occupato su JSON lungo: circa `0.0056` USD per 1M di caratteri; Pod acceso 24x7: `424.80` USD per 30 giorni, `42.48` USD per 1M di caratteri a 10M di caratteri al mese. Non e' un prezzo di vendita;
- carico con 45000 caratteri: throughput `+5.99%` con 4 client e `+8.53%` con 8 rispetto a 2, con media e coda peggiori e `429` a 6 e 8 client. Raccomandazione: tetto di 2 client per documenti lunghi; abbassare il limite del server da 4 a 2 richiede approvazione e un riavvio di configurazione separati e non e' stato applicato;
- telemetria del provider (34 campioni, CPU fino al 14%, GPU fino al 36%) a granularita' grossolana: nessuna prova di margine per alzare la concorrenza. Nessun segnale di crash o esaurimento;
- limiti: singola esecuzione calda, nessuna prova di accuratezza, GDPR o capacita' massima; stress di 15 minuti e k6 non eseguiti. Nessun Pod, immagine, chiave, limite o configurazione modificati; sorgente invariato, test e copertura del repository N/A per questa documentazione (driver: 40 test superati, 856 test del repository superati senza skip).

Dettagli: [benchmark di carico e prezzi](runpod-load-pricing.md), [guida del servizio RunPod](runpod-service.md) e [automazione CI e GHCR](ci-release.md).

---

## 2026-10-25 - Nuovo Pod `38bhifvthu51px` con `v1.0.0-dev.4` e concorrenza reale provata

Con il consenso esplicito dell'utente e' stato creato esattamente un nuovo Pod (A40 Secure Cloud EU-SE-1, `0.59` USD/h) perche' il vecchio host non aveva GPU libere. Il Pod `38bhifvthu51px` e' `RUNNING` con il digest `sha256:c71a392411ab14aed2d4b28bb8e84e5e727f32df6e24e5238b11715d3fbaf9ef` (tag `1.0.0-dev.4`, sorgente `0f16102`), host compatibile con CUDA 13.2, A40 x1 (48 GB di VRAM da catalogo; 50 GB di memoria di sistema e 9 vCPU sono dell'host), disco 20 GB, solo `5005/http`, SSH e Jupyter spenti, stesse variabili d'ambiente del vecchio Pod per riferimento al segreto. La creazione non ha letto il valore del segreto; i test hanno letto la chiave in memoria dalla collezione privata, senza stamparla o ruotarla. Modello su GPU pronto alle 15:16:51Z. URL base di test: `https://38bhifvthu51px-5005.proxy.runpod.net`.

- smoke canonico: 6 su 6 superati in 3,18 s (misura, non benchmark);
- concorrenza: quattro client HTTP con barriera, ciascuno con 45034 caratteri Unicode sintetici, tutte `200`, nessun `429` o `500`, intervalli sovrapposti, nessuna email altrui nei risultati o nei delta; durate 4,74, 4,51, 4,29 e 2,50 s, gruppo 4,79 s. Secondo gruppo misto (2 JSON e 2 PDF sintetici, categorie predefinite) tutte `200` in 0,23 a 0,32 s; `POST /pdf` legacy `200` con PDF valido;
- limiti: le quattro sono richieste HTTP accettate e avanzate, non quattro forward GPU paralleli (il forward del modello resta serializzato di proposito; due thread proprietari nativi separati per modello e PDF). Nessuna prova di capacita' massima, throughput quadruplicato, accuratezza o GDPR; stress di 15 minuti e k6 non eseguiti. Controlli del server invariati (4 attive, 4 in coda, 5 s). Gate Trivy `0 blocker(s), 247 unfixed ignored`: non e' zero vulnerabilita';
- Pod vecchio `2glj7taobhnhvg`: resta `EXITED`, configurazione invariata, non eliminato ne' avviato; il suo URL e' solo storico. Il rifiuto d'avvio per mancanza di GPU libere nelle voci sotto resta storico;
- il nuovo Pod resta acceso per i test dell'utente (`0.59` USD/h) finche' l'utente non lo ferma; lo stop rilascia l'host GPU e un riavvio puo' fallire di nuovo. Nessun sorgente modificato, copertura del delta non applicabile (operativo e documentazione); suite locale Python 3.11 di 856 test superata senza skip. Il Markdown privato dei parametri e' aggiornato; nell'export Postman il vecchio `baseUrl` va sostituito localmente con il nuovo indirizzo.

Dettagli: [guida del servizio RunPod](runpod-service.md) e [automazione CI e GHCR](ci-release.md).

---

## 2026-10-25 - Artefatto `v1.0.0-dev.4` pubblicato, distribuzione e concorrenza reale in sospeso

Controllo post-pubblicazione del sorgente `0f161021b03b630ecf03556b6bf3cfe2f074cf75`: [Release 40194500271](https://github.com/digitalygo/envai-pii/actions/runs/40194500271) riuscita (test 3.11, 3.13, 3.14) con [release `v1.0.0-dev.4`](https://github.com/digitalygo/envai-pii/releases/tag/v1.0.0-dev.4); [docker-publish 40194544097](https://github.com/digitalygo/envai-pii/actions/runs/40194544097) riuscito in tutti i job.

- artefatto: digest `sha256:c71a392411ab14aed2d4b28bb8e84e5e727f32df6e24e5238b11715d3fbaf9ef`, tag `1.0.0-dev.4`, `dev`, `1.0.0-dev.4-0f161021b03b`, versione GitHub Packages `1443057951`, configurazione `sha256:5bc8d0974a646e01ad9358813a79acf02c7be52cc8e454b0612dfb309ac1bb2b`;
- gate: `0 blocker(s), 247 unfixed ignored`, residuo non zero, policy invariata, nessun segreto ne' `HIGH`/`CRITICAL` correggibile; `main` invariato;
- verifiche del leader: tre tag con lo stesso digest remoto, manifest e blob di configurazione coerenti, `HEALTHCHECK` Docker conservato, label corrette, utente non root `app`, nessuna chiave API incorporata. Suite locale completa 856 test senza skip, delta 236/236 al 100%; QA e sicurezza del sorgente superate;
- comportamento: 4 analisi attive, 4 posti in coda FIFO con attesa massima di 5 s, due thread proprietari separati per modello e PDF, 10 thread HTTP predefiniti; i forward del modello restano serializzati, senza promessa di quattro forward GPU paralleli o quattro volte il throughput. Contratto API 0.4.0, campi wire invariati;
- **non in produzione**: l'artefatto e' **pubblicato** ma non distribuito. Nessuna lettura, aggiornamento o riavvio del Pod in questa fase; `v1.0.0-dev.4` non e' applicata al Pod di test e la nuova concorrenza su GPU non e' stata provata; l'utente ne ha riferito lo spegnimento, senza una nuova verifica dello stato. I test funzionali su GPU reale (6 e PDF) restano di `v1.0.0-dev.3`, storici. Nessun nuovo benchmark di carico.

Dettagli: [automazione CI e GHCR](ci-release.md) e [guida del servizio RunPod](runpod-service.md).

---

## 2026-10-25 - Concorrenza limitata con coda FIFO (sorgente; artefatto poi pubblicato)

Approvato dall'utente come comportamento, senza nuovi campi nel payload. Il sorgente sostituisce il lock "una sola analisi per processo" di `POST /api/v1/analyses` con un'ammissione per processo: fino a 4 analisi attive, coda FIFO di 4 richieste e attesa massima di 5 s. Il contratto passa alla versione schema `0.4.0` (nessun campo nuovo; le categorie `0.3` restano un fatto storico).

- impostazioni all'avvio: `PII_MAX_CONCURRENT_ANALYSES` (predefinito 4, da 1 a 16), `PII_MAX_QUEUED_ANALYSES` (predefinito 4, da 0 a 32, 0 disabilita la coda), `PII_QUEUE_TIMEOUT_SECONDS` (predefinito 5, positivo e finito, massimo 30). Valori non validi tornano al predefinito, quelli sopra il massimo sono ridotti, nessun override dal client;
- ordine: autenticazione, configurazione e prontezza del modello prima dell'ammissione, e questa prima del body. Una richiesta in coda non legge il body finche' attende; una volta ammessa lo legge e viene elaborata normalmente (`200` o i soliti errori). Coda piena o disabilitata e attesa scaduta rispondono `429 busy` senza leggere il body, con il messaggio `Another analysis is in progress.` invariato, e forme e codici d'errore invariati. Il lease copre body ed elaborazione e viene rilasciato in ogni esito;
- tempi: l'attesa in coda (5 s) e' separata e non riduce il budget di analisi da 60 s, che parte dopo la lettura del body; anche l'upload resta escluso. L'attesa del proprietario nativo durante l'elaborazione consuma il budget e puo' interrompere l'attesa, non una chiamata PDF o GPU gia' in corso. Il limite di circa 100 s del proxy HTTPS di RunPod e' fisso: non lo alzano il timeout del client ne' l'heartbeat 600 del worker, contano coda, upload, budget e margine nativo;
- sicurezza nativa: due thread dedicati con un solo proprietario (PDF e modello), con gate di sottomissione tenuto fino al completamento del future per non accumulare backlog interno; chiamate PDF ricorsive inline, nessun oggetto nativo restituito. Cache del modello unica per processo; i forward del modello restano serializzati di proposito, quindi non sono 4 forward GPU paralleli ne' 4 volte il throughput, mentre le fasi CPU delle richieste sono concorrenti. Le operazioni PDF native restano su un solo proprietario anche nelle funzioni legacy;
- Gunicorn: un solo worker, nessun `--preload`, thread = attive + coda + 2 (predefinito 10), tramite `src/app/gunicorn_config.py` caricato dai comandi di `Dockerfile` e `Dockerfile.gpu`. Nessuna nuova dipendenza, nessun pin ML, nessuna modifica a training o payload JSON;
- stato alla data della voce (superato dalla voce `v1.0.0-dev.4` sopra: l'artefatto ora e' pubblicato, la distribuzione resta in sospeso): **solo sorgente**. L'immagine pubblicata e il Pod `v1.0.0-dev.3` hanno ancora il comportamento a una richiesta per volta; l'utente ha fermato il Pod durante la notte e non e' stato riavviato. La gestione di quattro richieste contemporanee sulla GPU reale resta da verificare; all'epoca non era ancora stato pubblicato un nuovo artefatto. Verifica del leader sul sorgente corrente: suite completa 856 test superati senza skip; produzione modificata 236/236 righe al 100%; helper nativo 61 istruzioni al 100% di ramo; ammissione 110 righe tutte coperte, 99% di ramo; Gunicorn 9 righe al 100%; i nuovi test di cancellazione sono inclusi. La QA del sorgente ha richiesto solo correzioni alla documentazione; il controllo di sicurezza mirato di follow-up e' superato, senza rilievi bloccanti, e il rilievo consultivo sull'invio orfano e' chiuso dal codice. La successiva revisione di qualita' e il controllo di sicurezza mirato sono superati. Restano **in sospeso** distribuzione e concorrenza reale su GPU (nuova immagine e build ora pubblicate): lo smoke test v3 esistente prova solo il funzionamento, non la nuova concorrenza. La voce sotto sul test su GPU reale con `v1.0.0-dev.3` resta valida per quell'artefatto;
- documentazione: `docs/GUARDRAIL_API.md`, `README.md`, `docs/runpod-service.md`. Gli esempi pubblici sul wire restano validi (autenticazione, immagine e configurazione legacy; casi base dell'app v2 invariati).

---

## 2026-10-25 - Verifica su GPU reale: Pod aggiornato a `v1.0.0-dev.3`, `500` risolto per i casi sintetici

Con il consenso esplicito dell'utente, il Pod esistente `2glj7taobhnhvg` e' stato aggiornato sul posto al digest `sha256:2b0324fe6e154eadc270b1accf157519abb5cac1663453579d5f76e1cf2f2f13` con un solo `PATCH` nativo dell'immagine e un solo riavvio del container, mantenendo la GPU A40 (EU-SE-1, `0.59` USD/h da lettura fresca). Il confronto completo di variabili, argomenti, cloud, costo, data center, disco, mount, registry, rete, nome, porte e template non ha rilevato differenze; nessuna credenziale ruotata. I log mostrano avvio alle 23:46:23Z e modello pronto su GPU alle 23:46:30Z.

- test: `src/app/smoke_cloud.py` completo via proxy RunPod, 6 su 6 superati in 2,52 s (misura, non benchmark); inoltre JSON con email e IBAN (`200`, entrambi mascherati), PDF sintetico su `/api/v1/analyses` (`200`) e `POST /pdf` legacy (`200`, PDF valido, email e IBAN originali assenti). Tutti i dati sono sintetici;
- limiti: il `500` precedente (compilatore C mancante in `v1.0.0-dev.2`) e' risolto solo per questi casi verificati, senza garanzia di accuratezza o di copertura GDPR. Nessun fallback su CPU, pin ML invariati, nessun file sorgente o test modificato. Suite unitaria completa: 823 test superati senza skip. Il residuo Trivy noto (247, non zero) resta invariato e non va letto come assenza di vulnerabilita'. `main` resta `30d6f9c...`;
- stato: al momento di quella verifica il Pod era acceso per i test remoti dell'utente (storico: l'utente ha poi riferito di averlo fermato, stato attuale non interrogato). La voce precedente descrive lo stato in sospeso di quel momento ed e' storica;
- documentazione: `docs/runpod-service.md`, `docs/ci-release.md`. I parametri di test senza segreti sono in un file privato fuori dal repository.

---

## 2026-10-25 - Compilatore C nell'immagine GPU: artefatto `v1.0.0-dev.3` pubblicato, forward reale su GPU da verificare

La traccia su GPU reale mostra che Torch 2.13 esegue `bmm_outer_product` nel matmul rotary di ModernBERT tramite Triton, il cui driver C (`compile_module_from_src`, `_build`) fallisce con `RuntimeError: Failed to find C compiler`. L'immagine `v1.0.0-dev.2` carica il modello su CUDA e `/health` risponde `200`, ma la prima inferenza autenticata risponde `500`. Non sono token, JSON o hardware.

- `Dockerfile.gpu`: installa `gcc` e `libc6-dev` e, prima dei download pip, compila ed esegue una prova C con `Python.h` e `stdlib.h`, poi la rimuove. La base Python ufficiale ha gia' gli header, quindi non serve `python3-dev`; `CC` non sostituisce il compilatore;
- `tests/test_gpu_image.py`: test sui pacchetti apt e sull'ordine e il contenuto della prova;
- `docs/runpod-service.md`, `docs/runpod-diagnostic-command.md`: avviso sullo stato corrente, voce di troubleshooting e comando diagnostico di sola lettura;
- stato e limiti: la prova indipendente sulla base effettiva, il container `python:3.11.17-slim-bookworm` fissato per digest, e' superata. La prova originale falliva per `gcc` mancante. Il nuovo APT con la prova ha avuto successo come root e poi come UID 10001, con `Python.h` e gli header di libc presenti e pulizia verificata; GCC 12.2.0 deb12u1. Suite completa del leader: 823 test senza skip e 99% di copertura del modulo di test, superati. Build e pubblicazione CI superate con la release `v1.0.0-dev.3` (commit `4d6037bfc0c5`, Release 40140407527, docker-publish 40140446020, 823 test su Python 3.11, 3.13 e 3.14, prova C reale completata, gate Trivy `0 blocker(s), 247 unfixed ignored` con residuo non zero e policy invariata, tag verificati sullo stesso digest `sha256:2b0324fe6e15...`; dettagli in `docs/ci-release.md`). Il forward reale su GPU resta **in sospeso**: il Pod creato dall'utente usa ancora la vecchia immagine `v1.0.0-dev.2` e risponde `500`, nessun Pod e' stato modificato o riavviato e l'approvazione dell'utente e' in attesa. Non si dichiara corretto il `500` ne' superata l'inferenza live. Nessuna modifica a pin ML, base, CPU, training, API, log o sicurezza.

---

## 2026-10-23 - Remediation CVE delle dipendenze vendorizzate nell'immagine GPU

Aggiornato `setuptools` nell'immagine GPU per correggere CVE-2026-23949 e CVE-2026-24049, presenti nelle dipendenze vendorizzate dalla versione precedente. Le modifiche restano limitate all'immagine GPU: CPU, training, pin ML, policy di scansione e ramo `main` sono invariati.

- `src/app/requirements-gpu.txt`: `setuptools==80.10.2` sostituisce `setuptools==79.0.1`. Questa versione vendorizza `jaraco.context` 6.1.0 e `wheel` 0.46.3, che contengono le correzioni; non servono quindi dipendenze autonome aggiuntive;
- `Dockerfile.gpu`: prima di `pip check`, la build verifica i metadati vendorizzati rispetto alle versioni minime richieste e fallisce in modo fail-closed se risultano mancanti o piu' vecchi. Il controllo avviene a build time e non richiede alcuna GPU;
- `tests/test_gpu_image.py`: aggiunti test di regressione per i casi vecchio, parziale, corrente, corretto, mancante e versione futura;
- verifiche: suite completa di 821 test superata dal leader, controllo di packaging offline sulla base effettiva superato. La build ospitata e la scansione sono riuscite con la release `v1.0.0-dev.2` (commit `6c9e4aeef964`, 821 test su Python 3.11, 3.13 e 3.14, `setuptools` 79.0.1 sostituito da 80.10.2, gate Trivy con 0 blocchi e 63 vulnerabilita' non corrette ignorate, tag verificati sullo stesso digest). Nessun test su GPU reale ne' creazione di Pod RunPod: l'immagine e' utilizzabile per un test sintetico, ma inferenza CUDA e proxy non sono verificati. Dettagli e riferimento all'immagine in `docs/ci-release.md`.

---

## 2026-10-22 - Automazione CI, release semantiche e pubblicazione GHCR dell'immagine GPU

Aggiunto il bundle CI/CD completo secondo la specifica `digitalygo-ci-templates` per automatizzare test, release da Conventional Commits, build e pubblicazione su GHCR dell'immagine GPU `Dockerfile.gpu` con scansione remota Trivy sul digest, trigger manuale e aggiornamenti Renovate, senza modificare `Dockerfile.gpu`, `Dockerfile` o il codice applicativo.

- `.github/workflows/tests.yml`: reso riutilizzabile via `workflow_call` su Python `3.11`, `3.13` e `3.14`, con installazione dei soli wheel pinnati `flask` e `pymupdf` letti da `src/app/requirements-gpu.txt` (modello mockato in CI, nessun download di PyTorch o pesi del modello);
- `.github/workflows/release.yml` e `.github/scripts/release.py`: rilascio automatico sui rami `dev`, `alpha`, `beta` e `main` guidato da Conventional Commits (`feat` minor; `fix`, `chore`, `refactor`, `build` patch; `feat`/`fix` breaking major; `ci`, `docs`, `test`, `style`, `perf` e `[skip ci]` nessun rilascio), implementato con la sola libreria standard Python per non introdurre dipendenze Node nel repository. Numerazione di servizio a partire da `1.0.0` (o `1.0.0-<canale>.1`), avanzamento automatico in caso di collisione di versione, idempotenza sullo stesso SHA e recupero tag-only che dichiara `released=true` solo quando la release GitHub risulta effettivamente osservata. Richiede `RELEASE_TOKEN` senza fallback su `GITHUB_TOKEN`;
- `.github/workflows/docker-publish.yml`, `.github/scripts/registry_publish.py` e `.github/scripts/scan_gate.py`: attivazione su `release: [published]`, pulizia controllata degli SDK preinstallati sul runner `github-hosted` (`ubuntu-24.04`) con guardia fail-closed di 30 GiB liberi, build `linux/amd64` di `Dockerfile.gpu` e push iniziale solo per digest su `ghcr.io/digitalygo/envai-pii` (`oci-mediatypes=false` per preservare `HEALTHCHECK`, `provenance: false`, `sbom: false`). Scansione remota con `ghcr.io/aquasecurity/trivy:0.76.1` (`vuln,secret`) sull'esatto digest pubblicato: vulnerabilita' `HIGH`/`CRITICAL` con fix disponibile, segreti rilevati o report mancanti/incompleti bloccano la corsa prima di creare o spostare qualunque tag. Promozione dei tag (`X.Y.Z`, `X.Y`, `X`, `latest`, `X.Y.Z-<short-sha12>` su `main`; `X.Y.Z-<canale>.N`, `<canale>`, `X.Y.Z-<canale>.N-<short-sha12>` sui canali di pre-release) tramite `imagetools create` senza rebuild, con verifica finale del digest, dispatch opzionale `renovate-run` verso Swarm e notifica opzionale kChat (`✅`/`❌`);
- `.github/workflows/trigger-build.yml`, `.github/renovate.json`, `.github/CODEOWNERS` e `AGENTS.md`: workflow manuale `workflow_dispatch` che crea un singolo commit vuoto `chore: trigger image build` via `RELEASE_TOKEN` (`force: false`), configurazione Renovate settimanale (mercoledi' 11:00-13:00 `Europe/Rome`, patch raggruppate per manager, `torch` in `src/app/requirements-gpu.txt` disabilitato perche' accoppiato all'indice manuale `cu130` e a `Dockerfile.gpu`), mappa `CODEOWNERS` (`@lorenzocamporesi`, `@lucanori`) e baseline di qualita' in `AGENTS.md`;
- `docs/ci-release.md`, `docs/runpod-service.md` e `README.md`: guida operativa in italiano per la configurazione di `RELEASE_TOKEN`, permessi e visibilita' GHCR, bootstrap del primo commit con `[skip ci]` su ramo di rilascio e verifica della catena live. I workflow sono presenti nel branch locale non ancora pushato; l'esecuzione live su GitHub Actions, la creazione della prima release, il push su GHCR e il pull da RunPod restano da eseguire dopo la configurazione dei segreti e l'approvazione del push.

---

## 2026-10-22 - Verifica della build container GPU con Podman e preservazione di HEALTHCHECK

Con spazio disco liberato (~56 GB disponibili prima della build, rispetto ai ~19 GB della prova del 2026-10-21), la build locale con Podman di `Dockerfile.gpu` (`linux/amd64`, Python 3.11.17, `torch==2.13.0+cu130`, `Flask==3.1.3`, `PyMuPDF==1.28.2`, modello reale `v1.5.0`) ha completato tutte le 18 istruzioni incluso il commit finale dell'immagine (~6,14 GiB non compressi in locale, `6592638364` byte, distinti dalla dimensione compressa su registro).

- `docs/runpod-service.md`: aggiornata la nota di verifica della build e aggiunto `--format docker` al comando `podman build` documentato. Podman 5.4.2 usa per default il formato OCI e scarta `HEALTHCHECK` con un avviso; la seconda build completa con `podman build --format docker --platform linux/amd64 -f Dockerfile.gpu ... .` mantiene il `HEALTHCHECK` Docker v2 nei metadati top-level dell'immagine ispezionata. Documentato che il fallback `docker build` non accetta `--format docker` e va invocato senza quell'opzione;
- verifiche eseguite dentro l'immagine costruita in isolamento (`--network none`, `--read-only`, `--cap-drop ALL`, `--memory 6g`, `--cpus 2`): 575 test passati senza skip, hash SHA-256 dei 15 file `src/app/*.py` identici al worktree, `uid=10001` e pesi del modello `root` in sola lettura, import di tutte le dipendenze ML/web/PDF e `AutoTokenizer` offline, capability nativa di privacy PDF di MuPDF `True` con round-trip verificato, rifiuto fail-closed della factory `cloud_service:create_app()` e uscita con codice `3` del `CMD` Gunicorn predefinito quando manca `PII_API_TOKEN` o quando CUDA non e' disponibile (senza token sintetico nei log), e caricamento del modello reale con un'analisi sintetica JSON v1 (`EMAIL`) su CPU tramite override esplicito dell'entrypoint su `app.py` (non tramite `cloud_service`, che non ha fallback CPU);
- perimetro invariato: nessun file di codice eseguibile, `Dockerfile.gpu` o test e' stato modificato (le verifiche di qualita' e sicurezza della sessione precedente restano invariate). In assenza di hardware NVIDIA locale, l'inferenza reale su GPU `cuda` e la rete RunPod restano non verificate; non sono stati eseguiti push su GHCR ne' configurate GitHub Actions, e l'immagine locale viene rimossa a fine verifica come artefatto effimero di test.

---

## 2026-10-21 - Servizio API su GPU e deployment RunPod

Aggiunto il percorso di containerizzazione GPU per eseguire il servizio HTTP API su RunPod (e host NVIDIA compatibili con CUDA 13), mantenendo invariati gli entry point CPU (`app.py`, `serve.py`, `Dockerfile`).

- `Dockerfile.gpu` e `src/app/requirements-gpu.txt`: base `python:3.11.17-slim-bookworm` fissata per digest, `torch==2.13.0+cu130` (con dipendenze CUDA userspace incluse nel wheel e nessun driver host nel container), `transformers==5.14.1` e modello `v1.5.0` integrato a build time con flag offline per Hugging Face (`HF_HUB_OFFLINE=1`, `TRANSFORMERS_OFFLINE=1`);
- `src/app/cloud_service.py`: factory Gunicorn `cloud_service:create_app()` con avvio fail-closed su `PII_API_TOKEN` e kernel CUDA, header `Cache-Control: no-store` su tutte le risposte, autenticazione Bearer obbligatoria su tutte le route (incluse le route legacy) con la sola esenzione di `GET`/`HEAD` su `/health` e `/healthz`, e sanificazione dei log di errore;
- `src/app/smoke_cloud.py` e `docs/runpod-service.md`: client stdlib per lo smoke test remoto sintetico (6 controlli senza retry ne' esposizione di segreti) e guida operativa per build, push manuale su GHCR e configurazione del Pod RunPod. La build dell'immagine non richiede una GPU locale: la prova Podman ha completato tutte le 18 istruzioni di `Dockerfile.gpu` (inclusi `torch==2.13.0+cu130`, `pip check`, download del modello e asserzione CUDA) e si e' fermata solo al commit finale per spazio disco insufficiente durante l'esportazione di `model.safetensors` (~19 GB liberi prima della build), mentre il test di inferenza reale su GPU resta da eseguire sul Pod per assenza di hardware NVIDIA locale.

---

## 2026-10-17 - Guardrail API: limiti bounded e identità globale del dizionario

La capacità del dizionario seed e del body JSON è ora configurabile lato server, con default
maggiori di 256 voci e hard ceiling per ogni dimensione. L'HTTP boundary verifica anche lo stato
completo seed più delta prima di restituire risultati.

- default: 10000 voci, 4096 code point per originale, 1048576 code point aggregati e 8388608
  byte per il body JSON; hard ceiling: 20000, 65536, 2097152 e 16777216;
- variabili server-side `PII_MAX_SEED_ENTRIES`, `PII_MAX_ORIGINAL_CHARS`,
  `PII_MAX_AGGREGATE_CHARS` e `PII_MAX_JSON_BODY_BYTES`, risolte una volta per richiesta;
  valori invalidi o non positivi usano il default e valori oltre il tetto vengono clampati;
- il body multipart resta 20 MiB con massimo framework 50 MiB, i file restano limitati a 5 MiB
  ciascuno e la parte form `dictionary` usa lo stesso cap JSON; i campi `text` e `categories`
  restano limitati a 1 MiB. Il budget aggregato dei testi resta 100000 code point;
- i limiti configurati valgono anche sul dizionario effettivo dopo aver unito seed e delta. Un
  overflow risponde `413 payload_too_large` senza risultati, delta o originali nella risposta;
- l'identità è il valore normalizzato globalmente, non la coppia categoria-valore: prevale il
  primo placeholder, anche se una rilevazione successiva assegna un'altra categoria. I seed
  duplicati normalizzati restano conflitti; un seed inattivo non fa match letterale, ma un
  rilevamento attivo dello stesso valore riusa il binding esistente. Entità che normalizzano a
  vuoto non emettono placeholder o delta.

La tassonomia e il formato `[LABEL_N]` non cambiano. I test usano valori sintetici e non chiamano
modelli.

---

## 2026-10-08 - Guardrail API: selezione delle categorie per richiesta (schema 0.3.0)

Su richiesta esplicita, la guardrail API v1 non maschera piu' sempre tutte le 24 categorie: il
chiamante puo' restringere l'anonimizzazione a un sottoinsieme di etichette canoniche con il
nuovo campo **solo-richiesta `categories`**. La modifica sostituisce il comportamento "tutte le
categorie, nessun opt-out" della v1 descritto nelle voci precedenti, che restano come traccia
storica.

- campo opzionale in entrambi i rami: nello JSON e' un array di nomi canonici di `TAG_NAMES`
  (per esempio `["FULLNAME","EMAIL"]`); assente, `null`, `[]`, stringa vuota o di soli spazi
  selezionano **tutte le 24 categorie** (default storico);
- validazione severa: una stringa non vuota, un oggetto, un booleano, un numero, una voce non
  stringa, una voce vuota o un nome sconosciuto, in minuscolo o con spazi ai bordi rispondono
  `400 invalid_request`; massimo 24 voci grezze, duplicati ammessi e deduplicati, e oltre il
  tetto risponde `400 invalid_request`;
- nel multipart `categories` e' un singolo campo valore (mai un file) con JSON severo: assente
  o vuoto seleziona tutte, `null` e `[]` decodificati valgono come vuoto, altrimenti vale la
  stessa policy dello JSON; JSON malformato, UTF-8 non valido, parte duplicata o `categories`
  inviato come file rispondono `400 invalid_request`. In Postman va inserito come campo Text con
  valore `["FULLNAME","EMAIL"]`, non come File e non come CSV (`FULLNAME,EMAIL` non e' JSON
  valido);
- il contratto multipart passa a quattro campi ammessi (`files`, `text`, `dictionary`,
  `categories`) e a **13 parti** (10 file piu' i tre campi valore); tutti gli altri tetti restano
  invariati (file 5 MiB, body 20 MiB, 100000 caratteri aggregati, 200 pagine per PDF, 1 MiB per
  campo valore) e la regola almeno un input non cambia: una richiesta di sola selezione o di
  solo dizionario, senza file ne' `text` non vuoto, resta `400 invalid_request`;
- la selezione filtra modello e rete regex **prima del merge** delle sovrapposizioni e vale su
  ogni file e sul `text` opzionale; le categorie non selezionate restano **in chiaro per scelta
  esplicita del chiamante**, quindi un sottoinsieme non e' una garanzia di anonimizzazione
  completa. La richiesta puo' solo restringere il default, non allargarlo ne' riattivare le
  esclusioni legacy, e non e' un override di policy server: `prefs.json`, le variabili
  d'ambiente e i controlli CLI restano fuori dal contratto v1, e `include_tags`/`exclude_tags`
  non esistono come alias di `categories` (`exclude_tags` resta un campo sconosciuto);
- il seed resta validato, copiato e immutabile su **tutte le 24 categorie**, anche quando la
  categoria e' inattiva, con gli stessi conflitti e tetti; le voci di seed inattive non fanno
  match, non sostituiscono e non entrano nel delta, ma i loro ID restano riservati, la
  protezione dei placeholder canonici e la prenotazione degli ID coprono tutti gli input e
  tutte le categorie, e i token gia' presenti restano preservati e contati;
- `dictionary_delta` contiene solo le coppie nuove delle categorie selezionate;
  `statistics.placeholder_count` continua a contare **tutti** i token placeholder canonici
  dell'output, inclusi quelli di categorie inattive, non solo i nuovi. Nessun campo di risposta
  nuovo e nessun seed riecheggiato;
- resto invariato: autenticazione, readiness, capability PDF nativa e relativi 503, cache
  `Cache-Control: no-store`, lock, deadline cooperativa da `PII_ANALYSIS_TIMEOUT_SECONDS`
  (default 60) con l'avvertenza sul timeout hard di worker/proxy, limiti fissi, ownership del
  ripristino e nessuna modifica ad AAAS, UI o training;
- lo schema OpenAPI passa a **0.3.0**: il campo opzionale `categories` e' l'unica aggiunta al
  contratto; con il campo assente restano il default storico, la forma della risposta di
  successo e tutti i tetti fissi, tranne il numero di parti. `docs/GUARDRAIL_API.md` e
  `docs/guardrail-openapi.yaml` sono allineati;
- nuova copertura dedicata in `tests/test_guardrail_categories.py`: validazione della whitelist
  su entrambi i rami, filtro prima del merge, interazione con seed, delta, placeholder e tetti.
  Le verifiche di qualita' e la security review finale non sono dichiarate qui, e nessuna
  chiusura ENVAS-23 o AAAS e' rivendicata.

Documentazione aggiornata: `README.md`, `CLAUDE.md`, `docs/GUARDRAIL_API.md`,
`docs/guardrail-openapi.yaml`, `docs/TASSONOMIA_TAG.md` e questo changelog. Gli esempi nuovi
usano solo valori sintetici.

---

## 2026-10-08 - Guardrail API: budget di analisi configurabile, default da 30 a 60 secondi

Su richiesta esplicita, il budget di elaborazione cooperativo della guardrail API v1 non e' piu'
una costante fissa di 30 secondi.

- nuova variabile d'ambiente server-side **non segreta** `PII_ANALYSIS_TIMEOUT_SECONDS`: float
  positivo e finito in secondi, letto una volta per richiesta prima dello snapshot della deadline,
  non e' un campo della richiesta e il client non puo' imporlo; default 60 secondi con variabile
  assente o vuota, fallback sicuro a 60 per testo non numerico, zero, negativo, NaN, infinito o
  overflow;
- budget cooperativo interno, globale su entrambi i rami JSON e multipart, avviato dopo la
  lettura bounded del body: copre parsing, estrazione, tutti gli input e l'allocazione; non
  interrompe un'operazione PDF nativa o una model call in corso;
- i timeout di worker o proxy esterni vanno tenuti **piu' lunghi** del budget configurato piu' il
  margine per upload e lavoro nativo; aumentare il timeout del client (per esempio in Postman)
  non cambia il budget server;
- nessun campo API nuovo e nessun bump dello schema: i wire type restano alla versione 0.2.0,
  mentre schema JSON 0.1, forma della risposta di successo e tetti di dimensione restano
  compatibili; autenticazione, readiness, lock non bloccante, tetti del body, privacy nativa,
  divieti di log, restrizioni del seed, limiti, stato, envelope e perimetro AAAS restano
  invariati;
- lato multipart `files`, `text` e `dictionary` sono facoltativi singolarmente, ma serve almeno
  un file o un `text` non vuoto: `dictionary` da solo, body vuoto e `text` blank senza file
  rispondono 400 `invalid_request`; un upload presente ma vuoto o malformato fallisce comunque
  all-or-nothing. Il campo si chiama `files`, mai `files[]`, e una richiesta solo-testo senza
  file e' valida; le chiavi del seed sono placeholder canonici come `[ORG_6]`, mai arbitrarie, e
  i valori degli esempi restano sintetici;
- configurazione documentata: `PII_ANALYSIS_TIMEOUT_SECONDS=120` nell'ambiente del server di
  sviluppo (non segreto) e `-e PII_ANALYSIS_TIMEOUT_SECONDS=120` nel container, con la stessa
  opzione per Docker; il valore e' indipendente dal segreto `PII_API_TOKEN`;
- copertura di regressione in `tests/test_guardrail_timeout.py`: default e fallback a 60
  secondi con variabile assente, vuota, non numerica, zero, negativa, NaN, infinito o overflow,
  e valori positivi interi e decimali accettati; budget congelato una volta per richiesta, con
  variabile e resolver letti prima dello snapshot, modifiche a meta' richiesta che non lo
  estendono, avvio dopo la lettura bounded del body e tempo di lettura non addebitato; confini
  sugli arm JSON e multipart, con 60 esatto al confine che passa, 61 con il default che produce
  504, env 5 e 120 usate come tali con i rispettivi confini, budget condiviso tra input multipli
  incluso il tempo di estrazione, risposta 504 sanificata senza output parziali o segreti e lock
  rilasciato; regressione dei file opzionali, con richiesta solo-testo con o senza seed senza
  extractor, dizionario da solo e `text` blank che restano 400, e un file presente vuoto o
  malformato che resta 422.

Motivazione (utente): 30 secondi sono troppo pochi per i documenti reali; il nuovo default e' un
minuto e il valore resta configurabile senza ricompilare. Il cambio di default e' intenzionale e
approvato. I documenti `README.md`, `CLAUDE.md`, `docs/GUARDRAIL_API.md` e
`docs/guardrail-openapi.yaml` sono aggiornati di conseguenza. Le verifiche di qualita' e la
security review finale non sono dichiarate qui, e nessuna chiusura ENVAS-23 o AAAS e' rivendicata.

---

## 2026-10-07 - Guardrail API: estensione multifile (schema 0.2.0) implementata

L'estensione multifile della guardrail API v1 e' ora **implementata** e coperta da test dedicati.
La variante a un solo testo JSON resta invariata: stesso oggetto, stessi limiti, stessa risposta a
un solo risultato `input_id: "text"`, stessi codici e messaggi. Il ramo `multipart/form-data`
arriva sulla stessa route `POST /api/v1/analyses` e serve a ridurre le chiamate quando il
chiamante ha piu' documenti che condividono seed e placeholder: una sola richiesta, un solo delta
aggregato, la stessa allocazione condivisa.

- intake con il `MultipartDecoder` nativo di Werkzeug alimentato in RAM (mai `request.files`,
  niente spool su disco o file temporanei); estensioni accettate `.pdf`/`.txt`/`.text`/`.md`/
  `.markdown` (case-insensitive) con whitelist applicata prima del contenuto, quindi un `.jpg` con
  magic `%PDF-` resta 415 e un `%PDF-` su nome `.txt`/`.md` segue il percorso PDF strict e
  bounded;
- mappa di lavoro **richiesta-locale** condivisa: ID di seed e placeholder di TUTTI gli input
  riservati prima di allocare, riuso della coppia (categoria, originale normalizzato) tra input
  successivi anche quando il modello non rivede l'occorrenza, delta aggregato con la prima forma
  superficiale osservata; il seed in ingresso resta immutabile e i limiti 256/4096/65536 valgono
  solo per il seed, non per le nuove coppie;
- limiti fissi del contratto: body multipart 20 MiB, singolo file 5 MiB, massimo 10 file, massimo
  12 parti, campo valore 1 MiB, aggregato dei testi estratti 100000 caratteri, 200 pagine per PDF;
  superamenti 413 `payload_too_large`, errori file `unsupported_file_type` (415), `empty_file`,
  `unreadable_file`, `no_extractable_text` (422), sempre con corpo `{error, code}` e senza
  filename, contenuti o valori del seed;
- abort coerente: stessa deadline cooperativa di 30 s, avviata dopo la lettura bounded del body;
  parsing, validazione del seed ed estrazione di tutti i file precedono qualunque inferenza, quindi
  una richiesta respinta non produce risultati parziali ne' chiamate al modello; l'errore
  originale (413/504/422) resta quello del caso che lo ha prodotto;
- **diagnostiche native sicure (B1)**: all'avvio, una volta per processo, errori e warning di
  MuPDF vengono spenti con verifica delle flag e reset del buffer; il buffer nativo viene svuotato
  dopo ogni tentativo di estrazione PDF della guardrail che arriva al parser nativo, su successo e
  su errore. Se i controlli nativi
  mancano, sollevano o non lasciano le flag spente, solo il ramo PDF della guardrail risponde 503
  prima di aprire il documento; JSON, `.txt` e `.md` continuano a funzionare e `/health` resta
  invariato. Un reset fallito disabilita i PDF della guardrail fino al riavvio del processo.
  Nessuna nuova dipendenza (restano stdlib, Werkzeug e PyMuPDF gia' presenti) e nessun toggle
  per-richiesta o redirect di `sys.stderr`. Non e' una promessa di zeroizzazione: ferma la stampa
  e la ritenzione delle stringhe diagnostiche native;
- compatibilita' JSON invariata: schema, formato di successo, limiti e messaggi del ramo a testo
  singolo restano quelli della 0.1.0; cambia solo la precedenza pre-body (token, credenziali,
  readiness e lock prima della lettura, poi media type/charset e tetto del body scelti prima della
  lettura bounded), quindi una richiesta con piu' problemi invalid puo' ricevere un esito diverso
  dal passato;
- nuovi test dedicati: `tests/test_guardrail_multifiles.py` (parser nativo, endpoint, cablaggio
  Flask e cablaggio `app.py` con PyMuPDF vero e modello finto), `tests/test_guardrail_pdf_privacy.py`
  (privacy delle diagnostiche native, con prova a livello di file descriptor in processo figlio),
  `tests/test_pdf_text_limits.py` (collector strict/bounded); il ramo JSON resta coperto da
  `tests/test_guardrail_api.py` e `tests/test_pii_dictionary.py`.

Documentazione aggiornata: `docs/GUARDRAIL_API.md`, `docs/guardrail-openapi.yaml`, `README.md`,
`CLAUDE.md` e questo changelog, senza modifiche di requisiti rispetto al contratto 0.2.0 gia'
scritto. Le verifiche di qualita' e la security review finale non sono dichiarate qui, e nessuna
chiusura ENVAS-23 o AAAS e' rivendicata.

---

## 2026-10-06 - Ritiro della web UI: il servizio resta solo API

Su richiesta esplicita ("la UI web non ci serve, usiamo solo gli endpoint"), il fork ritira la
UI browser. La pagina Flask unica (`PAGE` in `src/app/app.py`, con CSS e JS incorporati) non
esiste piu': `app.py` serve solo endpoint HTTP. La rimozione riguarda la pagina e i suoi asset;
training, pipeline dati, contratti HTTP e redazione PDF restano come prima, e il dizionario
(`mapping`) resta un campo delle risposte API, non viene tolto.

- rimossi `PAGE`, le route `GET /`, `/assets/<path>` e `/favicon.ico` e la cartella
  `src/app/assets/`. Prima `GET /` serviva la pagina HTML (200) e gli errori framework uscivano
  in HTML; ora `/` e i percorsi sconosciuti rispondono `404` JSON, e anche gli errori framework
  (`404`/`405`/`413`/`500`) escono come JSON generico, con status e header invariati
  (`405` conserva `Allow`, corpo generico senza URL ne' dettagli dell'eccezione);
- endpoint legacy invariati nel contratto HTTP: `POST /analyze`, `/pdf`, `/pdf/preview`,
  `/preview`, `GET /health`, `/settings` (alias `/tags`), `/config`, `/port-check`,
  `/doc/<id>/page/<n>.png`, `/doc/<id>/file.pdf`. Le risposte binarie (PDF, PNG) restano
  binarie e `GET /health` resta la sonda di readiness per l'avvio;
- il ripristino non e' mai stato lato backend e continua a non esserlo: il dizionario restituito
  da `/analyze` va conservato dal chiamante (stile AAAS), e con `mapping` disattivato la
  risposta resta `mapping: {}` senza `source_text`. Nessun campo del dizionario e' stato rimosso
  e nessun endpoint di restore e' stato aggiunto;
- rimosso il test manuale `tests/test_ripristino_placeholder.py`: richiedeva `node` e provava la
  `reverse()` JS incorporata nella pagina, che con la pagina fuori non ha piu' un bersaglio.

Esplicitamente fuori da questa modifica: training e pipeline dati (nessuna riga toccata),
autenticazione (i route legacy restano senza auth; il Bearer `PII_API_TOKEN` resta solo su
`POST /api/v1/analyses`), i contratti wire della guardrail API v1 (seed, delta, limiti, deadline,
categorie e campi invariati) e container/compose (comportamento invariato, etichette API). Le
verifiche delle gate di qualita' e sicurezza seguono questa voce e non sono dichiarate qui.

---

## 2026-10-06 - Pulizia fork envai-pii: fuori il packaging desktop, dentro il runtime servizio

Il fork digitalygo `envai-pii` di `rizzo-pii` mantiene training, pipeline dati, utility di
ispezione, test, app Flask (UI + PDF) e API guardrail v1. Il comportamento dell'app, dell'API, del training e dei
test resta invariato, così come modello, dataset e dipendenze. Sono stati rimossi il packaging
desktop non più mantenuto e il launcher `src/app/desktop_app.py`, insieme ai relativi file di
build e workflow di release.

File rimossi (non sono piu' comandi o istruzioni attive):

- app desktop Tauri (`tauri/`) e il suo packaging;
- spec e script di build desktop (`build.spec`, `build_sidecar.spec`, `build_linux.sh`,
  `build_macos.sh`, `build_mac.sh`, `installer.iss`, `Dockerfile.linux`);
- launcher desktop `src/app/desktop_app.py` (resta `serve.py` come entry headless);
- workflow di release desktop (`.github/workflows/build-windows.yml`, `release.yml`);
- landing e asset collegati (`docs/index.html`, `docs/assets/`, `docs/.nojekyll`,
  `docs/star_history_*.png`, `scripts/plot_star_history.py`) e `docs/BUILD.md`;
- `.env.notarize.example` e `create_mock_model.py`.

Mantenuto e invariato: training (`src/training/`), pipeline dati (`src/data_pipeline/`),
ispezione (`src/inspect/`), test, dipendenze (`requirements.txt` include intenzionalmente
l'intero stack di training), app Flask con UI, dizionario reversibile e redazione PDF,
endpoint versionato `POST /api/v1/analyses`, contratti API (`docs/GUARDRAIL_API.md`,
`docs/guardrail-openapi.yaml`) e documenti DATASET/TRAINING/FORMATO/TASSONOMIA/TARGA. Il
report scientifico con PDF, sorgente Typst e grafici resta come artefatto storico upstream.

Documentazione aggiornata: README riscritto per il fork (attribuzione a Simone Rizzo /
Rizzo AI Academy, setup e deployment attuali, niente installer desktop), CLAUDE.md allineato
al runtime servizio (via Tauri e gli entry desktop), THIRD_PARTY_LICENSES.md focalizzato su
servizio e container (le obbligazioni PyMuPDF AGPL/Artifex restano), note di release v2.0.0
marcate come storiche upstream. Le voci sotto restano come traccia storica: citano percorsi
oggi rimossi e non descrivono lo stato attuale del fork.

---

## 2026-10-06 - API guardrail ENVAS-23: import del dizionario e delta su testo singolo

Prima slice dello endpoint guardrail `POST /api/v1/analyses` per l'integrazione Envai
AaaS (ENVAS-23), ora implementata. La ragione d'essere e' l'import/delta: il chiamante
passa le coppie `placeholder -> originale` che conosce gia' e riceve indietro solo le
coppie nuove, cosi' gli ID restano coerenti col registro AAAS, i valori noti non vengono
ricopiati e il merge non sovrascrive nulla. La slice resta di un solo testo (`text`) piu'
un `dictionary` opzionale: niente file, multipart, array o batch.

- risposta `{results: [{input_id, anonymized_text, statistics}], dictionary_delta}` con
  il solo delta delle coppie nuove; mai il seed completo, `source_text`, `segments` o i
  campi con i valori delle entita' note;
- placeholder canonici `[LABEL_N]` sulle categorie di `TAG_NAMES` (incluse `URL` e
  `IPADDR`), ID del seed immutabili e riutilizzati, originali noti localizzati anche
  quando il modello non li rileva, ID nuovi oltre il massimo occupato per categoria,
  conflitti sul valore normalizzato rifiutati;
- autenticazione Bearer con segreto server-side `PII_API_TOKEN` (nessun valore nei
  documenti), limiti fissi per corpo/testo/dizionario, deadline cooperativa di 30
  secondi sul processing dopo la lettura del corpo, una analisi in volo per processo,
  errori sanificati con codice stabile e `Cache-Control: no-store` su ogni esito del
  path;
- route e UI legacy (`/analyze`, `/pdf`, `/pdf/preview`, `/preview`) e preferenze
  invariate: l'endpoint e' additivo sotto `/api/v1` e non riusa la `mapping`
  request-local di `/analyze` ne' `prefs.json`.

Implementazione: motore in `src/app/pii_dictionary.py` (solo standard library, nessun
import di Flask/torch, rilevatore e deadline iniettati), guscio HTTP in
`src/app/guardrail_api.py` (`process_request()` indipendente da Flask piu' blueprint
sottile) e adapter in `src/app/app.py` che riusa la pipeline esistente senza riscriverla.
Copertura dedicata in `tests/test_pii_dictionary.py` (normalizzazione, seed,
localizzazione, allocazione, delta) e `tests/test_guardrail_api.py` (envelope JSON
severo, auth, limiti, lock, deadline, errori sanificati, no-store, cablaggio con l'app
legacy); i test usano un modello finto e non importano torch/transformers/fitz.

Fuori ambito di questa slice, senza impegno su tempi o forme: batch e intake multipart,
OCR e redazione raster, e ogni modifica al monorepo AAAS (registro, merge validato,
ripristino). Il contratto implementato e' in [docs/GUARDRAIL_API.md](GUARDRAIL_API.md) e
nello schema OpenAPI 3.1 versione 0.1.0 [docs/guardrail-openapi.yaml](guardrail-openapi.yaml).

---

## 2026-09-01 — PDF fillable: i campi modulo entrano in `/analyze` (`pdf_text.py`)

`_text_from_bytes` leggeva solo `page.get_text()`. Nei PDF con AcroForm (moduli
pagoPA, dichiarazioni compilabili) il valore sta nel widget, non nel content
stream: l'estrazione tornava vuota e `POST /analyze` rispondeva 400
"Nessun testo da analizzare" (issue #85, secondo punto).

`pdf_export._readable_text` gia' raccoglieva widget, annotazioni e segnalibri,
ma solo *dopo* l'analisi, per i residui. La stessa raccolta e' ora in
`src/app/pdf_text.py` (niente fitz/torch: testabile in CI) e la usano sia
l'estrazione per `/analyze`/`/preview` sia la verifica residui.

Non risolve il primo punto della issue (FULLNAME spezzato su campi Nome/Cognome):
quello e' un limite del modello, non dell'estrazione.
## 2026-09-10 — `reverse()`: confine di parola ASCII, asterischi condivisi, sostituzione di secondo ordine (`app.py`)

Review indipendente della riga toccata il 2026-08-04, con cinque difetti concreti trovati e
riprodotti prima di toccare il codice:

- **`\b` di JS è ASCII-only**: su un placeholder senza parentesi incollato a una lettera
  accentata (`CF_1è`) il confine di parola non scattava, e il valore tornava incollato al
  testo — esattamente il difetto già chiuso ad agosto, riaperto in modo asimmetrico sulle
  parole italiane. Il caso ASCII (`ilCF_1`) restava correttamente intatto: la guardia era
  asimmetrica.
- **asterischi di grassetto condivisi fra due placeholder adiacenti** (`**CF_1****CF_2**`)
  davano un esito diverso a seconda di quale chiave veniva elaborata prima nel ciclo:
  un placeholder finiva corrotto o non risolto.
- lo stesso `\**` avido mangiava grassetto markdown **non correlato** al placeholder quando
  lo toccava senza separatore.
- una chiave vuota o non testuale in un file dizionario caricato (nessuna validazione)
  degenerava il pattern in un match quasi universale e corrompeva l'intero documento, non
  solo un placeholder.
- il ciclo sostituiva le chiavi una alla volta su un `out` che si riaccumulava: se il valore
  di una chiave conteneva per coincidenza il nome di una chiave successiva (es. una ragione
  sociale con dentro `CF_2`), il replace seguente lo ri-sostituiva — un falso positivo di
  secondo ordine che nessuna delle due chiavi, presa da sola, produce.

Il fix sostituisce il ciclo per-chiave con **una sola passata** sul testo originale: un
pattern con alternanza su tutte le chiavi, confine di parola Unicode-aware (specchia
`_is_word()` lato Python, che tratta le lettere accentate come interne alla parola), e
asterischi assorbiti in coppie **simmetriche** (stesso numero prima e dopo, via
backreference) invece che avidamente. Una singola passata sul testo originale chiude anche
la sostituzione di secondo ordine per costruzione: il valore sostituito non viene mai
ri-scandito. Il caricamento del dizionario ora rifiuta un file le cui chiavi non siano tutte
`[NOME]` con valore stringa.

Un placeholder incollato a una lettera accentata resta ora **non risolto e visibile**,
simmetrico al caso ASCII già corretto — coerente col principio tutto-o-niente di questa
funzione ("un segnaposto rimasto si vede, un valore sbagliato no"). Il caso della parentesi
orfana (`CF_1]`, e ora anche `[[CF_1]]`) resta **invariato**: il valore torna, la parentesi
in più resta visibile invece di essere assorbita — stesso trade-off già accettato ad agosto.

Verificato con la `reverse()` vera estratta dal file (`tests/test_ripristino_placeholder.py`,
nuovo — prima non esisteva nessun test per questa funzione) più un confronto diretto
vecchio-vs-nuovo su 20.000 documenti generati con le sole forme legittime: **zero
differenze**.
## 2026-08-20 — `/tags`: gli esempi CF e PIVA ora passano il proprio checksum

Gli esempi mostrati da `/tags`/`/settings` per `CF` (`RSSMRA85H12F205Z`) e `PIVA`
(`12345678901`) erano etichettati "checksum verificato" ma non passavano `cf_ok()`/`piva_ok()`
in `src/app/detectors.py`. Chi li usava per un primo test di `/analyze` (come in [issue #89](
https://github.com/Rizzo-AI-Academy/rizzo-pii/issues/89)) vedeva sempre `validated: false` e
concludeva che la validazione fosse rotta — non lo era, era solo l'esempio a essere sbagliato
(`IBAN`, il cui esempio *è* valido, tornava `validated: true` sulla stessa richiesta).
Sostituiti con `RSSMRA85H12F205Y` (CF) e `12345678903` (PIVA), gli stessi valori usati dalla
PR #36 per i corrispondenti esempi in `README.md`/`docs/`, così l'esempio nell'API live e
quello nella documentazione restano lo stesso codice fiscale.

---

## 2026-08-07 — `Dockerfile`: l'app come webapp in un container

Finora l'unico modo di far girare l'app era l'installer desktop o `python src/app/app.py` con
il venv giusto; chi la voleva su una macchina condivisa (workstation dello studio, server
interno) doveva ricostruirsi l'ambiente a mano. Ora c'è un `Dockerfile` alla root:

```bash
docker build -t rizzo-pii .
docker run --rm -p 127.0.0.1:5005:5005 rizzo-pii
```

Scelte che contano:

- **modello dentro l'immagine** (`snapshot_download` da `rizzoaiacademy/rizzo-pii-0.3B` in
  build) e `HF_HUB_OFFLINE=1`/`TRANSFORMERS_OFFLINE=1` a runtime: il container non ha bisogno
  della rete per lavorare, che è l'intero punto del progetto;
- **torch e transformers pinnati** (`torch==2.13.0+cpu`, `transformers==5.14.1`, le versioni con
  cui l'immagine è stata verificata) e presi **dall'indice CPU**: la wheel di default di torch si
  porta dietro ~2,5 GB di CUDA inutili qui;
- **gunicorn, 1 worker e 4 thread**: ogni worker sarebbe una copia del modello (~1,2 GB), e il
  server di sviluppo di Flask non ha timeout; `--timeout 600` perché un PDF lungo su CPU sono
  minuti, non secondi;
- **bind `0.0.0.0` dentro, `127.0.0.1:5005:5005` fuori**: il confine di rete lo mette docker,
  documentato nel README perché un `-p 5005:5005` distratto esporrebbe l'anonimizzatore alla LAN;
- `HEALTHCHECK` su `/health`, che è readiness senza inferenza (503 finche' il modello carica).

`Dockerfile.linux` resta quello che era: l'ambiente di **build** dei bundle .deb/AppImage, non
un modo di far girare l'app. Il `.dockerignore` ora riammette `src/app/` (era `*`, pensato per
il contesto vuoto di `Dockerfile.linux`, che infatti non fa nessun `COPY`).
## 2026-08-04 — Un file di testo veniva letto con la codifica sbagliata (`app.py`)

`_text_from_bytes()` provava le codifiche in ordine `utf-8-sig`, `utf-16`, `latin-1`. Ma il
codec `utf-16` **senza BOM accetta qualunque sequenza di lunghezza pari**: un `.txt` o un `.md`
in latin-1 con un numero pari di byte non arrivava mai al terzo tentativo.

    vero   : "Nicolò: Con atto di citazione l'avvocato Susanna Grassi, nell'interesse..."
    letto  : "楎潣›潃⁮瑡潴搠⁩楣慴楺湯⁥❬癡潶慣潴匠獵湡慮䜠慲獳Ⱪ渠汥❬湩整敲獳..."

Non è un difetto cosmetico: su un file letto così i rilevatori trovano **zero** entità. Il
documento non viene anonimizzato, viene reso illeggibile.

Ma anche `utf-8` accetta troppo: il **byte nullo** è un carattere legittimo, quindi in testa
alla catena si prende gli `utf-16` di testo ASCII e li rende mojibake allo stesso modo. Nessuno
dei due codec può fare da guardia all'altro.

Il rimedio non è indovinare la codifica: è **togliere i byte nulli dal testo restituito**.
In un utf-16 latino il byte alto è proprio quello nullo, quindi un file finito su una
codifica a 8 bit esce `M\0a\0r\0i\0o` — e tolti i nulli il testo torna **esatto**, con le
PII di nuovo trovabili. Vale anche per i file misti: la parte cinese o greca resta sporca,
ma il corpo italiano con le PII no.

Riconoscere l'utf-16 contando i byte nulli, invece, sbaglia in entrambe le direzioni, e le
due versioni che ci ho provato erano **peggio di `main`**: un utf-16 con dentro del cinese
ne ha pochi e resta mojibake, un file con la testa azzerata ne ha tanti e viene distrutto,
e una tabella disegnata a cornice (`─`, U+2500) ne ha abbastanza su entrambe le parità da
mandare in stallo qualunque soglia.

Resta il resto della catena: `utf-16` solo col BOM, e `cp1252` prima di `latin-1` — è quello
che scrivono Word e il Blocco note italiani, e i due differiscono su euro e virgolette
tipografiche.

Su 300 atti sintetici, metà con accenti italiani (`letto male` = il round-trip fallisce):

| codifica del file caricato | prima | dopo |
|---|---:|---:|
| utf-8, utf-8 col BOM, utf-16 col BOM | 0 | **0** |
| cp1252 (Windows italiano) | 30,7% | **0** |
| latin-1 | 30,7% | **0** |
| **utf-16-le senza BOM** | 50,0% | **0** |
| **utf-16-be senza BOM** | 100% | **0** |

Su questo corpus `latin-1` e `cp1252` coincidono, perché gli accenti italiani hanno gli stessi
byte nelle due codifiche: a distinguerle sono l'euro e le virgolette tipografiche, e lì `main`
sbaglia dove ora si legge bene.

Il metro giusto però non è il round-trip, è **se le PII restano trovabili**. Su 36 file
costruiti apposta (utf-16 LE e BE di varie lunghezze, bilingui con intestazione cinese, thai
e a cornice, file a 8 bit con NUL vaganti, teste azzerate, export a record NUL-terminati,
blob binari, degeneri), contando i casi in cui il testo resta leggibile a schermo ma i
rilevatori non trovano più nulla — cioè il documento esce in chiaro e l'utente non se ne
accorge:

| | casi "falso pulito" | PII trovata |
|---|---:|---:|
| main | 8 | 17 |
| dopo | **0** | **30** |

`tests/test_codifiche.py` ritaglia la funzione vera dal sorgente con `ast` — `app.py` non è
importabile senza torch — e misura la **trovabilità della PII**, non solo il round-trip: utf-16
senza BOM, contorni non latini, NUL vaganti, teste azzerate, degeneri. Sul codice di `main`
**4 dei 6 falliscono**.
## 2026-08-04 — La carta con la scadenza attaccata restava in chiaro (`detectors.py`)

Il modo normale di scrivere una carta è numero **e scadenza di seguito**. Il detector
`CREDITCARDNUMBER` è avido e ingloba il mese, il Luhn fallisce sulla sequenza allungata, e
`strict=True` scarta tutto: il numero resta **in chiaro** nel documento anonimizzato.

    'Carta 4111 1111 1111 1111 12/26'  ->  nessun match
    'PAN 4111-1111-1111-1111 12/26'    ->  nessun match
    'Carta 4111 1111 1111 1111 scadenza 12/26'  ->  trovata (basta una parola in mezzo)

Quando il Luhn fallisce si riprova tagliando la coda, con tre vincoli che la tengono stretta:
il taglio deve cadere su un **separatore già presente**, quel che resta fuori dev'essere fra
**due e quattro cifre**, e deve **somigliare a una scadenza** (mese fra 1 e 12). Le lunghezze
provate, dalla più lunga, sono le stesse che accetta `luhn_ok` (19…13): se la lista si ferma
prima, di un PAN di 17 cifre se ne coprono 16 e l'ultima resta leggibile **accanto al
segnaposto**, che è peggio di non mascherare affatto.

Il minimo di due cifre non è un dettaglio: una cifra sola supera «mese fra 1 e 12» nove volte
su dieci, e da sola faceva quasi raddoppiare i falsi positivi sui numeri di 17 cifre.

Misure su PAN **sintetici** col Luhn calcolato apposta: 8.400 numeri, lunghezze da 13 a 19,
tre spaziature (compatta, spazi, trattini), quattro code (`12/26`, `12 26`, `1226`, `03/28`).

| | main | dopo |
|---|---:|---:|
| PAN con la scadenza attaccata, in chiaro | 65,8% (5.524/8.400) | **0** |
| PAN **senza** scadenza attaccata, in chiaro (controllo) | 0 | **0** |
| falsi positivi, 16 cifre + 1 (15.000 numeri di pratica) | 9,79% | **9,79%** |
| falsi positivi, 16 cifre + 2 | 9,70% | 10,97% |
| falsi positivi, 16 cifre + 3 | 10,27% | 11,40% |
| match su **120.911 testi reali** (Ai4Privacy) | 891 | **891, span identiche** |

Sul corpus reale non cambia niente: stesse 891 span, **zero differenze** su 120.911 testi. Il
costo si paga solo dove il Luhn ha già fallito, quindi sulla prosa è nel rumore; su un documento
fitto di numeri lunghi (estratto conto, tabulato) è dell'ordine del 20%, non zero.

`tests/test_carta_scadenza.py` copre i due modi di sbagliare del taglio; due dei cinque test
falliscono su `main`.

---

## 2026-08-04 — L'ora perdeva i minuti (`detectors.py`)

`TIME` è il tag più debole della valutazione indipendente della issue #18 (69,4%). Il modello
**taglia i minuti** e la metà che resta finisce in chiaro accanto al placeholder:

    'Ingresso ore 18:28, uscita ore 19:30.'  ->  'Ingresso ore [TIME_1], uscita ore 18[TIME_2]30.'

La forma dell'ora è chiusa (0-23, due punti o punto, 0-59, secondi opzionali) e si presta a una
regex deterministica. **Ma la regex non gira da sola sul testo**: `complete_time()` parte solo
dalle span `TIME` che il **modello** ha già trovato, e le allarga all'ora intera che le contiene
o le tocca. Il contesto ("è un'ora") lo porta il modello, la regex porta i confini esatti.

Perché ancorata e non una voce in più della rete regex (la prima stesura della PR #69):

- **niente falsi positivi senza contesto**. Da sola la regex mascherava 6 frasi su 16 senza
  alcuna ora: scale catastali (`Scala 1:25`), versetti (`Giovanni 3:16`), riferimenti
  (`normativa 4:12`), coordinate sessagesimali;
- **si può accettare il punto** (`ore 18.30`), che da sola la regex doveva rifiutare perché ha
  la stessa forma di `versione 1.30` o `euro 10.30`;
- **nessun conflitto con le date**: nel timestamp ISO (`2026-03-15T10:30:00`) il modello
  marca tutto come `DATE`, non c'è nessun `TIME` da completare e la span non viene toccata.
  Non serve più mettere `TIME` in `SOFT_REGEX_LABELS`;
- l'intervallo col trattino attaccato (`9:00-12:30`) ora si riconosce: le guardie escludono
  solo "cifra" e "cifra + separatore" ai lati, non il trattino.

Solo allargamenti: una span del modello non si restringe mai e non ne nasce una nuova. Il
prezzo, dichiarato: un'ora che il modello non vede affatto resta scoperta come prima.

`tests/test_ora.py` copre i minuti tagliati a destra e a sinistra, i secondi, il punto,
l'intervallo, le frasi senza ora (nessun match senza il modello), i pezzi di data, le ore fuori
scala, la `DATE` ISO del modello e — con `app.py` importabile — `analyze()` con un modello finto
che taglia i minuti.

---

## 2026-08-04 — Il ripristino incollava le parole fra loro (`app.py`)

`reverse()` accetta il placeholder anche **senza parentesi** — l'LLM a volte le toglie — ma la
regex era `\[?\s*NOME\s*\]?`: senza parentesi lo `\s*` si portava via anche gli spazi
**intorno**, e il testo ripristinato tornava con le parole attaccate.

    'Il FULLNAME_1 ha firmato.'  ->  'IlMario Rossiha firmato.'
    'col1	FULLNAME_1	col3'     ->  'col1Mario Rossicol3'   (la tabella perde le colonne)
    'riga
FULLNAME_1
riga'     ->  'rigaMario Rossiriga'   (e il testo perde le righe)

La stessa riga aveva un **secondo difetto, peggiore**, segnalato in review da @LangiuAlessio:
con ogni parentesi opzionale per conto suo, un indice che il modello **si inventa** matchava a
metà. Con `CF_1` in mappa e `[CF_12]` nella risposta, il ripristino scriveva
`RSSMRA78S03L750K2]`: non un segnaposto saltato — quello si vede — ma un **codice fiscale
sbagliato scritto con sicurezza**.

La forma finale chiude entrambi: `(?:\[\s*NOME\s*\]|\bNOME\b)`. Gli spazi si consumano **solo
dentro le parentesi**, le parentesi ci sono **entrambe o nessuna**, e la forma nuda ha i
confini di parola — così anche `CF_1a` e `ilCF_1` (suffisso o prefisso incollati) restano
com'erano invece di diventare valori.

Eseguendo la `reverse()` vera, presa dal file prima e dopo, su una matrice di casi (parentesi
presenti, assenti, grassetto markdown, spazi dentro, a-capo e tab intorno, `_1` accanto a
`_10`, indici inventati con e senza parentesi, valori con `$` e con quadre) più 20.000
documenti generati con le sole forme legittime: **le forme legittime escono identiche, gli
indici inventati restano intatti**. Unico cambio voluto: con mezza parentesi (`CF_1]`) il
valore torna ma la parentesi orfana resta **visibile** invece di essere assorbita.
## 2026-08-05 — Il riavvio cancellava il log dell'avvio fallito (`serve.py`)

Quando il backend non parte, lo splash di Tauri scrive *"Vedi il log in
`%LOCALAPPDATA%\rizzo-pii\backend.log`"* (`lib.rs`). Ma `serve.py` apriva quel file in
**troncamento** (`"w"`), e il sidecar viene rilanciato: da `retry_backend`, o dall'utente
che riapre l'app per riprodurre il problema. Il rilancio azzerava il log dell'avvio
fallito — cioè esattamente quello che il messaggio chiede di andare a leggere. Il lato
Rust (`tlog`) scrive già in append: fuori linea era solo il lato Python.

Ora il log è in **append**, con un'intestazione datata per avvio (`===== avvio … (pid …)`)
per distinguere le sessioni, e rotazione su `backend.log.1` oltre 1 MB.

Il controllo della dimensione avviene **solo all'avvio**, quindi non è un tetto sulla singola
sessione: un backend che gira a lungo scrive quanto vuole. È il ripetersi degli avvii a restare
limitato — 60 avvii da 60 KB (3,6 MB scritti) lasciano 1,56 MB su disco. Nota che `main`,
troncando ogni volta, teneva al massimo una sessione; così ne tiene due.

Dopo una rotazione il log fresco dice dove è finito il precedente. Serve: lo splash manda
l'utente su `backend.log`, e senza quella riga chi arriva subito dopo il superamento della
soglia non trova la traccia dell'avvio fallito, che la rotazione ha appena spostato in `.1`.

La rotazione è in un `try` suo: se `os.replace` non riesce si accoda al file esistente senza
perdere niente. Su Windows questo copre anche il caso di un'altra istanza che tiene il file
aperto (sharing violation); su Linux e macOS `rename` ignora i descrittori aperti, quindi lì la
rotazione riesce comunque e l'istanza già in esecuzione continua a scrivere sull'inode che ora
si chiama `.1`.

`tests/test_log_backend.py` (5 test) esegue il **preambolo vero** ritagliato da `serve.py`
in un `LOCALAPPDATA` usa e getta — il file non è importabile, a import time carica il
modello. Sul codice di `main` **3 dei 5 falliscono**.
## 2026-08-04 — Anche `hard_split()` era quadratica (`pdf_export.py`)

`text_to_pdf()` impagina il testo anonimizzato quando l'input non è un PDF (incolla, `.md`,
`.txt`). `hard_split()` spezza le "parole" più larghe della riga e a **ogni giro** misurava e
ricopiava tutta la stringa residua: O(n²) sulla lunghezza della parola. Basta una riga senza
spazi — un JSON incollato, un base64, una riga di tabella con i soli tab — perché "Scarica PDF
anonimizzato" diventi inutilizzabile.

Le due colonne sono misurate **nello stesso giro sulla stessa macchina**, mediana di 3; conta
il rapporto, non i secondi assoluti, e cresce con la lunghezza perché la vecchia è quadratica:

| caratteri di una parola | prima | dopo | |
|---:|---:|---:|---:|
| 2.000 | 0,18 s | **0,070 s** | 3x |
| 8.000 | 3,75 s | **0,434 s** | 9x |
| 16.000 | 14,36 s | **0,915 s** | 16x |
| 32.000 | 60,44 s | **1,76 s** | 34x |
| 128.000 | ~16 min (estrapolata dalla curva) | **7,25 s** | |
| 1.000.000 | — | **73 s** | |

In una riga larga `width` non entrano più di `cap` caratteri qualunque essi siano: oltre quel
punto non c'è niente da misurare. Si lavora su un prefisso lungo `cap` e si avanza con un
indice invece di ricopiare la coda. Sul testo normale si esce dopo una sola misura, come prima:
lo scarto misurato sta dentro la banda di rumore del banco, che con **lo stesso codice nei due
bracci** dà +8,4%.

`cap` si ricava dal glifo **più stretto** del repertorio, non da `"l"`. Il testo è già forzato
in latin-1 poche righe sopra, quindi il repertorio è chiuso e il minimo si misura (191 chiamate,
0,8 ms una volta per documento). Con `"l"` il conto sbagliava per difetto: in helv l'apostrofo
misura 2,0055 pt a corpo 10,5 contro i 2,331 di `"l"`, quindi `cap` valeva 209 dove in colonna
ne entrano 240 — una parola di apostrofi stava dentro la finestra, il ciclo usciva subito e
accodava tutta la coda su **una riga sola**, larga fino a 2.022 pt su una colonna di 483 in una
pagina di 595. I caratteri oltre il bordo sparivano dal PDF scaricato senza nessun errore: su
300 apostrofi se ne rileggevano 269.

Comportamento identico a prima, verificato sulla `text_to_pdf()` vera confrontando il **testo
estratto** dai due PDF (i byte non sono confrontabili, l'`/ID` è casuale): 444 casi in 11
alfabeti, compresi quelli dominati dal glifo più stretto, **0 differenze** e **0 righe fuori
pagina**. `tests/test_pdf_hard_split.py` copre il caso, e con il `cap` calibrato su `"l"`
fallisce. `smoke_pdf_export.py` 23/23 PASS.
## 2026-08-04 — Un modello lento interrompeva la generazione dei template (`llm_template_bank.py`)

Il timeout di lettura di `urllib` scade **dentro** `getresponse()` e solleva `TimeoutError`,
che deriva da `OSError` e **non** da `urllib.error.URLError`. I due `except` intercettavano
`(urllib.error.URLError, KeyError, IndexError)`: una singola generazione lenta — normale con
un modello locale su CPU o molto quantizzato — non consumava un tentativo, propagava e
fermava tutta l'esecuzione, buttando i template già scritti.

Segnalato da **@p3pp01** con Gemma servito da Ollama, sulla PR #20.

Ora si intercetta `OSError`, che è la classe base sia di `URLError` sia di `TimeoutError`, e
copre per giunta la connessione rifiutata quando il server locale non è avviato. Il messaggio
d'errore stampa anche il tipo dell'eccezione, che era l'informazione che mancava per capirlo.

Test: `tests/test_backend_llm_timeout.py` sostituisce `urlopen` con quattro errori di rete
(timeout, timeout come `OSError`, connessione rifiutata, host irraggiungibile) e verifica che
la chiamata **ritorni `None`** invece di propagare, su entrambi i backend e su `call_llm()`.
Senza la correzione i test danno 7 errori.

---

## 2026-08-03 — `_merge()` era quadratica: 100 s su un documento lungo (`app.py`)

Il controllo delle sovrapposizioni confrontava **ogni** candidato con **tutta** la lista già
tenuta, e `analyze()` chiama `_merge()` una volta sull'**intero documento**, non per chunk.
Il costo esplode dopo l'inferenza, quando l'utente crede di aver finito (issue #61):

| entità nel documento | prima | dopo |
|---:|---:|---:|
| 5.000 | 1,14 s | **0,025 s** |
| 20.000 | 21,25 s | **0,181 s** |
| 40.000 | 111,35 s | **0,398 s** |
| 100.000 | non misurata (ore) | **2,08 s** |

Le entità tenute sono per costruzione ordinate e non sovrapposte, quindi un candidato può
accavallarsi solo con i due vicini: una ricerca binaria li trova subito.

Comportamento invariato, verificato confrontando l'output della funzione intera fra vecchia e
nuova implementazione: **60.000 casi casuali** (span sovrapposti, annidati, densi, punteggi
tutti uguali per far contare la stabilità del `sorted`, 64.822 candidati di lunghezza zero) e
**48 casi costruiti** (lista vuota, lunghezza zero dentro e fuori un altro span, candidati
identici, stesso `start`, annidamento nei due ordini, adiacenti, sovrapposti di un carattere)
→ **0 output diversi**.

Non risolve da solo la issue #61: lì il grosso è l'inferenza su CPU. Questo è il pezzo che
resta lento anche dopo.
## 2026-08-02 — "Pulisci" non cancellava il dizionario PII (`src/app/app.py`)

Il bottone **Pulisci** nascondeva la card del dizionario ma lasciava i valori in `MAP` e in
`localStorage['pii_map']`: nomi, CF e IBAN in chiaro restavano sul disco, e dall'interfaccia
non c'era nessun modo di toglierli (`removeItem` non compariva da nessuna parte nel repo).

Non è solo igiene. All'avvio il dizionario della sessione precedente viene ricaricato in `MAP`,
quindi la guardia di `reverse()` — «Nessun dizionario: caricane uno .json» — non scatta mai:
chi riapre l'app e incolla la risposta dell'LLM di oggi **senza** caricare il `.json` si vede
sostituire i valori del caso precedente, con l'esito «Valori ripristinati».

    dizionario rimasto sul disco: {"[FULLNAME_1]": "Mario Rossi", "[IBAN_1]": "IT60X054…"}
    "Il ricorrente [FULLNAME_1] chiede il bonifico su [IBAN_1]."
      ->  "Il ricorrente Mario Rossi chiede il bonifico su IT60X054…"

Ora «Pulisci» azzera `MAP`, rimuove `pii_map` da `localStorage` e ripulisce l'etichetta: è
quello che l'UI già dichiara in italiano e in inglese («il dizionario **di questa sessione**…
se hai chiuso e riaperto l'app, **carica il dizionario .json**»). Nient'altro cambia.
## 2026-08-03 — La porta poteva risultare libera mentre era occupata (`src/app/server_config.py`)

`port_available()` provava a legare solo `host:porta`. Se un altro programma ascolta su
`0.0.0.0:5005`, il bind su `127.0.0.1:5005` riesce lo stesso: il controllo diceva **libera**,
l'app partiva, e da quel momento non è definito chi serve le connessioni — l'utente può
ritrovarsi sul server dell'altro programma. È il sintomo riportato nella #17: «You're speaking
plain HTTP to an SSL-enabled server port».

Ora si prova a legare anche l'indirizzo jolly, **senza** `SO_REUSEADDR`: quando ce l'ha anche
il socket dell'altro programma — Werkzeug la imposta di default, quindi vale per qualsiasi
Flask — su Windows il bind riesce lo stesso, ed è proprio il caso da rilevare. Se il jolly
risulta occupato si guarda, con una connessione, se qualcuno risponde davvero su `host:porta`:
potrebbe ascoltare su un'altra interfaccia, e allora la nostra è libera.

| chi occupa la porta | prima | dopo |
|---|---|---|
| nessuno | libera | libera |
| `127.0.0.1:5005` | occupata | occupata |
| **`0.0.0.0:5005`** | **libera** | **occupata** |
| un'altra interfaccia | libera | libera |

Costo: 0,12 ms a chiamata quando la porta è libera. Vale per i tre entry point (`app.py`,
`serve.py`, `desktop_app.py`), che escono con `EXIT_PORT_CONFLICT`, e per `/port-check`.
## 2026-08-03 — Con host `localhost` l'app desktop non partiva mai (`tauri/src-tauri/src/lib.rs`)

`is_our_backend()` costruiva `"{host}:{port}"` e lo passava a `parse::<SocketAddr>()`, che
accetta **solo IP letterali**: con `host = localhost` (valore che si può scrivere nel form
dello splash o passare in `PII_HOST`) il parse fallisce e la funzione restituisce sempre
`false`. Il backend parte e scrive nel log che è pronto, ma `poll_backend` non lo riconosce:
900 iterazioni × 200 ms → **~180 secondi** di splash, poi «il backend non si è avviato».

Ora l'indirizzo si risolve con `to_socket_addrs()` e si provano **tutti** gli indirizzi
restituiti, non il primo: su Windows `localhost` risolve prima `::1` e poi `127.0.0.1`, e il
backend può ascoltare solo sul secondo. I 500 ms restano il budget dell'**intera chiamata** e
vengono divisi fra gli indirizzi: `poll_backend` la ripete 900 volte, e senza questo l'attesa
prima dell'errore sarebbe passata da ~10 a ~18 minuti.

| host | prima | dopo |
|---|---|---|
| `127.0.0.1` | riconosciuto | riconosciuto |
| **`localhost`** | **mai riconosciuto** | riconosciuto |
| servizio estraneo sulla porta | `false` | `false` |
| nessuno in ascolto | `false` | `false` |

Il controllo che distingue il nostro Flask da un servizio estraneo (`GET /config` → il corpo
contiene `config_path`) resta invariato.
## 2026-07-31 — Span delle entità allineate ai confini di parola (`app.py`)

Il modello etichetta i **sotto-token** e a volte ne copre solo una parte: `' No'` di
`' No' + 'vara'`. Sostituendo la span così com'è, l'`anonymized_text` conservava frammenti
leggibili — `Direzione Provinciale di [CITY_2]vara` — da cui il valore originale è banalmente
ricostruibile. In un anonimizzatore è **peggio di un falso negativo pulito**: l'utente vede il
segnaposto e conclude che il dato sia stato rimosso.

`_merge` ora, dopo aver rifilato gli spazi, **estende ogni span fino a coprire per intero le
parole che tocca**, e fonde le span che l'estensione rende sovrapposte o adiacenti con la stessa
etichetta (prima `foglio 21` → `[CATASTO_1][CATASTO_2]`). L'estensione è sempre nella direzione
sicura: nel dubbio si maschera un carattere in più. Nessun impatto sul training.

Riscontrato su 5 documenti sintetici (perizia CTU, ricorso tributario, relazione dell'organo di
controllo, istanza di composizione negoziata, verbale assembleare): spariscono tutti i frammenti
osservati su `CITY`/`DATE`/`DOCID`/`CATASTO`/`ORG`/`TARGA`, le PII dirette restano mascherate
23/23. Resta fuori portata il caso del richiamo parziale su entità multi-parola
(`Guardia di Finanza` → `Guardia di [ORG_2]`), che è un problema del modello, non della
sostituzione. Rif. issue #11.
## 2026-08-03 - Rete regex: i formati con cui gli identificativi sono stampati

La rete regex+checksum copriva la **forma compatta** degli identificativi ma non quella
**stampata sui documenti**, e i due insiemi non coincidono. Un IBAN su una fattura o su una
carta intestata è scritto a gruppi di quattro (`IT60 X054 2811 …`), un codice fiscale può
essere **omocodico** (le cifre sostituite da lettere quando due contribuenti collidono), una
carta è separata anche da punti, un telefono anche da trattini. Nessuno di questi veniva
rilevato. I **validatori erano già corretti** su tutti quei valori: `iban_ok` normalizza gli
spazi come prima cosa, `cf_ok` calcola l'omocodia, `luhn_ok` scarta i non-numeri. Erano le
regex a non passargli mai un caso con i separatori, e su IBAN/PIVA/carta `strict=True`
significa che **non esiste fallback**: senza checksum il valore resta in chiaro.

Le regex ora accettano i separatori che i validatori già normalizzavano. Sull'IBAN i gruppi
dopo il primo devono contenere almeno una cifra, altrimenti il match ingloberebbe la parola
successiva e il mod-97 farebbe cadere tutto; `iban_ok` normalizza ora **gli stessi**
separatori che la regex ammette, altrimenti il resto non servirebbe a niente. Il CF omocodico
è una **voce a parte** con `strict=True`, non un allargamento della voce esistente: quella è
`strict=False` e redige sulla sola forma, e sette posizioni che accettano lettere sarebbero
troppo generiche per fidarsi. Sulla carta il match termina ora per forza su una cifra, così il
punto di fine frase non entra nel placeholder.

La rete è stata spostata in **`src/app/detectors.py`**, stesso principio già applicato a
`pdf_export.py`: nessun import di `torch`/`transformers`/`fitz`, quindi è verificabile in
isolamento. Prima non lo era, perché importare `app.py` carica il modello. `app.py` ri-esporta
i nomi, il comportamento pubblico non cambia. Aggiunti `tests/test_detector_formats.py`
(39 casi, valori sintetici) e una **CI** che esegue `python -m unittest discover tests` senza
installare nulla. Su 200.000 documenti di `generate_synthetic_pii.py` le entità già rilevate
restano identiche e le rilevazioni su span non-PII non aumentano; riformattando gli stessi
identificativi come su un documento vero si passa da 0 a 7.830 IBAN, 24.304 CF e 16.070
telefoni.

Il costo è che i due separatori aggiunti ereditano l'esposizione che gli altri avevano già,
e non di più: una sequenza di 13-19 cifre separate da punti diventa candidata carta e supera
Luhn per caso in circa un caso su dieci (misurato: 493 su 5.000, contro 488 con lo spazio e
480 col trattino, invariati); un numero amministrativo scritto `0521-123456` viene letto come
telefono, esattamente come già accadeva per `0521.123456` e `0521 123456`. Nessun impatto sul
training e nessuna modifica alla tassonomia.
## 2026-08-03 — La targa scritta col trattino restava in chiaro (`app.py`)

Il detector TARGA ammetteva come separatore **solo lo spazio** (`\s?`), quindi `AB-123-CD` —
la forma dei moduli, dei gestionali e degli export — non veniva vista dalla regex. Senza la
rete regex resta il solo modello, che su quella forma sbaglia i confini:

    HK-105-NS  ->  "...ha registrato HK-[TARGA_1]0[TARGA_2]-[TARGA_3] alle ore..."

Il documento resta insieme **leggibile** (la coppia di lettere sopravvive) e **non
ripristinabile** (il dizionario non ricompone la targa).

Su 120 documenti con targa col trattino, contesti presi dallo stress test (`analyze()`,
modello `rizzo-pii-0.3B`): **8 targhe intere in chiaro e 20 sbriciolate come sopra** — il
23% — contro **0 e 0** dopo la modifica. Le forme `AB123CD` e `AB 123 CD` erano e restano a 0.

Con `src/training/evaluate_targa_stress.py` sullo stress test (300 righe, 200 targhe,
tre varianti identiche tranne la forma), modello+regex:

| forma | prima | dopo |
|---|---:|---:|
| `AB123CD` | R 1,000 · F1 0,800 | invariata |
| `AB 123 CD` | R 1,000 · F1 0,800 | invariata |
| **`AB-123-CD`** | **R 0,280 · F1 0,165** | **R 1,000 · F1 0,800** |
| mix delle tre (come il baseline) | R 0,910 · P 0,593 · F1 0,718 | **R 1,000 · P 0,667 · F1 0,800** |

Sale anche la precisione, perché le span sbagliate del modello vengono sostituite da quella
esatta della regex.

Falsi positivi: **0 match nuovi** su 120.911 testi reali di Ai4Privacy (tutte le lingue) e su
100.000 atti legali sintetici senza targa; 0 entità di altri tag toccate su 20.000 documenti;
costo di scansione invariato. Sullo stress test i documenti con falso positivo restano
100/100 sul mix e sulle forme compatta e a gruppi; sulla variante tutta col trattino passano
da 70/100 a 100/100, perché i codici a forma di targa col trattino ora vengono redatti come
già oggi lo sono quelli compatti (`PR450AB`). La regex non distingue una targa da un codice
che ne ha la forma in nessuna delle due scritture, e per un anonimizzatore sovra-redigere è
la direzione sicura.

Limite: `\b` tratta il trattino come confine, quindi una forma di targa **dentro** un codice
più lungo col trattino (`PROT-2024-AB-123-CD-XY`) viene ritagliata. Nei 120.911 testi reali
non se ne trova nessuna.
## 2026-08-03 — Codice fiscale omocodico: riconosciuto dalla rete regex, prodotto dal sintetico

Un codice fiscale **omocodico** finiva in chiaro nel testo anonimizzato.

Quando due persone otterrebbero lo stesso codice, l'Agenzia delle Entrate ne differenzia uno
sostituendo le cifre con una lettera a partire da destra (`0=L 1=M 2=N 3=P 4=Q 5=R 6=S 7=T 8=U
9=V`) e ricalcolando il carattere di controllo. Quello che ne esce è un codice fiscale valido, e
sui documenti compare come qualsiasi altro. In Italia i casi sono circa 24.000, con circa 1.400
nuovi ogni anno, concentrati proprio negli atti anagrafici e fiscali.

Il detector `CF` pretendeva cifre in posizione fissa
(`[A-Za-z]{6}\d{2}[A-Za-z]\d{2}[A-Za-z]\d{3}[A-Za-z]`), quindi un codice omocodico non diventava
nemmeno candidato. `cf_ok()` lo avrebbe validato senza modifiche, ma non veniva mai chiamato.

**1. Detector** (`app.py`). Una seconda voce `CF` in `DETECTORS` accetta `[\dLMNPQRSTUV]` nelle
sette posizioni numeriche. È l'unica voce `CF` con `strict=True`: sulla forma ordinaria si continua
a redigere anche quando il checksum fallisce (comportamento invariato), mentre la forma allargata da
sola non basta a decidere, perché una parola di sedici lettere può combaciare. Lì si redige solo con
il checksum valido.

**2. Sintetico** (`generate_synthetic_pii.py`). `codice_fiscale()` accetta `omocodia=n`, cioè quante
cifre sostituire, e `cf_piece()` ne produce una quota (`OMOCODIA_RATE = 0.05`). La quota non imita
la frequenza reale: a quella frequenza il modello non ne incontrerebbe nessuno. Il carattere di
controllo si calcola dopo la sostituzione, come fa l'Agenzia.

Il punto cieco stava anche a monte del detector: il generatore non aveva mai prodotto un codice
omocodico, quindi il training non ne conteneva e nessun benchmark del progetto poteva accorgersene.
Il `CF` 567/567 della valutazione indipendente in #18 è misurato su una distribuzione che esclude il
caso che fallisce.

**3. Test** (`tests/test_cf_omocodia.py`). Dieci test senza dipendenze esterne, che coprono le sette
profondità di sostituzione, l'ordine da destra, la tabella di conversione e il fatto che la forma
ordinaria si comporti esattamente come prima. Il checksum è riverificato da un'implementazione
scritta nel test e non importata dal generatore, altrimenti direbbe solo che il generatore concorda
con se stesso. I detector vengono letti da `app.py` con `ast` invece che importati: `app.py`
costruisce la pipeline del modello a import-time, e importarlo vorrebbe dire scaricare i pesi per
provare una regex.
## 2026-08-03 — Augment: il secondo frammento cadeva dentro il primo (`augment_real_pii.py`)

`augment()` ricalcolava i confini di frase **dopo ogni inserimento**. Ma `sentence_boundaries()`
considera confine ogni `.` o `;` etichettato `O`, e i frammenti ne contengono: il punto di
`P.IVA`, di `prot. n.`, di `C.F.`. Così il secondo frammento veniva inserito **dentro** il
primo, spezzandolo:

    frammento: 'R . G . n . 15592 / 2018'
    risultato: '... settembre 6º , 1961 R . G . n . IBAN IT31A9653013434814655221101 15592 / 2018'

Le etichette BIO restano valide — l'entità non viene tagliata — ma il contesto sì: il modello
vede «P.» seguito da un IBAN e impara l'associazione sbagliata, proprio sui tag che l'augment
serve a insegnare.

Ora le posizioni si scelgono **una volta sola** sul testo originale e si inserisce da destra a
sinistra, così gli indici già scelti restano validi.

Misurato su 40000 righe generate dalle frasi reali italiane di Ai4Privacy, verificando che i
token di ogni frammento inserito restino contigui nella riga prodotta:

| | prima | dopo |
|---|---:|---:|
| frammenti spezzati, k=2 | 9,87% | **0** |
| frammenti spezzati, k=3 | 14,04% | **0** |
| righe con almeno un frammento spezzato (`--max-inject 2`, il default) | 9,67% | **0** |

Numero di frammenti inseriti, lunghezze e validità BIO invariati (0 anomalie). Per avere
effetto va rigenerato l'augment: `python src/data_pipeline/augment_real_pii.py -n 40000`.
## 2026-08-03 — I sintetici scrivevano il nome in un ordine solo (issue #40)

`full_name()` e `role()` producevano **sempre** `Nome Cognome`: su 20.000 chiamate, 100%.
Ma negli atti, nei moduli e nelle intestazioni il nome si scrive anche `Cognome Nome`
(«Egr. Rossi Mario»), e il modello quell'ordine non lo ha mai visto.

Effetto misurato su `rizzo-pii-0.3B` con `analyze()`, stessi nomi e stesse frasi, cambiato
solo l'ordine — «in chiaro» = almeno metà del nome ancora leggibile dopo l'anonimizzazione:

| | `Mario Rossi` | `Rossi Mario` |
|---|---:|---:|
| frasi con appellativo (`Egr.`, `Spett.le`, `Gentile`) | 2,5% (8/320) | **27,8% (89/320)** |
| frasi senza appellativo | 0,0% (0/640) | **4,2% (27/640)** |

    'Egr. Coppola Dario'   ->  'Egr. Coppola [FULLNAME_1],'
    'Brambilla Ilaria'     ->  'Brambilla [FULLNAME_1], residente in [STREET_1]...'

Ora il 30% dei nomi sintetici esce in ordine invertito (`INVERTED_NAME_P`), con le label
`SURNAME`/`GIVENNAME` scambiate di conseguenza — la tassonomia non cambia, `normalize_labels()`
li fonde in `FULLNAME` in entrambi i casi. Non 50%: nella prosa l'ordine diretto resta il più
frequente, l'inverso domina solo in intestazioni ed elenchi.

Verificato sul generatore: 70,3% / 29,7% su 20.000 nomi, 0 label scambiate su 5.000, e su
20.000 documenti 0 sequenze BIO non valide e 0 offset sbagliati. **Per avere effetto serve
rigenerare i sintetici e riaddestrare** (come per la fix `PROVINCE`):

```powershell
python src/data_pipeline/generate_synthetic_pii.py -n 200000 --out dataset/synthetic/synthetic_pii_it_200k.jsonl
python src/training/train_pii.py --type full
```
## 2026-07-31 — Detector regex DATE e DOCID nell'app (niente più frammentazione)

Il modello da solo frammentava date e numeri di registro in più span, lasciando
**caratteri in chiaro** nel testo anonimizzato (es. `12/06/2025` → `[DATE_1][DATE_2]2[DATE_3]`,
`R.G. 1234/2024` → quattro frammenti + `4` finale scoperta) e corrompendo il ripristino
(`1234/202` al posto di `1234/2024`). Aggiunti in `src/app/app.py` due detector
deterministici alla rete regex+checksum (stesso meccanismo di CF/IBAN, priorità sul modello):

- **`DATE`**: date numeriche (`12/06/2025`, `12-06-25`, `12.06.2025`) e letterali (`12 giugno 2025`)
- **`DOCID`**: `R.G.`/`RG`/`R.G.N.R.`, `Prot.`/`protocollo`, `Rep.`/`repertorio` + numero (con anno opzionale)

Nessun impatto su training e pipeline dati.
## 2026-08-03 — Fix allineamento colonne su paste Excel/TSV (issue #54)

Incollando un intervallo multi-riga/multi-colonna da Excel, il testo anonimizzato
usciva con celle "sfasate": frammenti di placeholder mescolati a pezzi del valore
originale (`VER[FULLNAME_2]`, `[DATE_1][DATE_2]26`, `13[BUILDINGNUM_1]2`).

**Causa**: non era l'ordine di sostituzione dei placeholder (`analyze()` ricostruiva
già il testo in un unico pass sugli offset). Su TSV densi il modello spezza spesso
le entità a metà token; il merge greedy teneva i frammenti non sovrapposti e la
sostituzione lasciava residui nella stessa cella.

**Fix** (`src/app/app.py`): prima del merge, `_snap_to_token_spans()` espande gli
span `source=modello` ai confini dei token `\S+` che sovrappongono. Frammenti nello
stesso token collassano e ne resta uno. La rete regex non viene snappata (span già
precisi; allargarli a `\S+` ingloberebbe punteggiatura, es. la virgola dopo un CF).
Regressione in `tests/test_tsv_anonymize.py` con l'esempio dell'issue. Nessun impatto
sul training.
## 2026-07-30 — I template si possono scrivere con un LLM **locale** (senza chiave Gemini)

Per contribuire dati serviva una chiave Google, e i prompt uscivano dalla macchina: attrito
d'ingresso per chi vuole aiutare, e una stonatura in un progetto il cui punto è **non mandare
niente a terzi**. `llm_template_bank.py` ha ora un secondo backend: se è impostata
**`LLM_BASE_URL`** (endpoint OpenAI-compatibile — llama.cpp server, Ollama, vLLM, LM Studio) i
template li scrive quel modello, in locale. Senza la variabile nulla cambia: si usa Gemini
esattamente come prima.

`call_llm()` smista tra i due backend; `backend_name()` lo stampa nei log; `have_backend()`
sostituisce il controllo della sola `GEMINI_API_KEY` in `contribute_dataset.py`, che ora spiega
entrambe le strade. Le guardie sui template (segnaposto ammessi, nomi inline) sono le stesse:
il testo di un modello locale passa gli stessi controlli.

**Dettaglio non ovvio, costato una diagnosi:** un modello *reasoning* servito in locale può
mettere **tutto** l'output in `reasoning_content` e restituire `content` **vuoto** (visto con
gemma-4-12B su llama.cpp: 175 s di pensiero, zero testo). La richiesta manda quindi
`chat_template_kwargs: {enable_thinking: false}` e, per sicurezza, accetta `reasoning_content`
come ripiego.

**Nuova guardia `non_latin_char()`** in `clean_and_validate()`: un modello locale quantizzato può
infilare un **ideogramma** in mezzo alla prosa italiana (`"oltre a槽 interessi"`), e il template
passava tutti i controlli esistenti — il carattere finiva poi in **ogni** esempio generato da quel
template (visto: 87 righe su 5.000 da un solo template). Ora un template con caratteri non latini
viene scartato. La guardia è utile anche col backend Gemini, ma è coi modelli locali che il caso
si presenta davvero.
## 2026-07-30 — `contribute_dataset.py`: scrittura incrementale invece di accumulo in RAM

`generate()` accumulava **tutte** le righe in una lista e solo alla fine `write_local()` le
scriveva. Con `MAX_N = 200_000` e template lunghi — documenti interi, non frasi: ~4-5 KB per riga —
significa ~1 GB di JSON come oggetti Python, cioè diversi GB di heap, prima che venga scritto il
primo byte. Su una macchina che stia già facendo altro (nel caso reale: server LLM locali che
occupavano 22 GB su 30) il processo va in swap o viene ucciso, e si perde tutta la generazione.

Ora le righe vengono scritte **mano a mano** su un file temporaneo, rinominato alla fine col numero
di righe valide (che si conosce solo al termine, perché il self-check può scartarne). La memoria
resta costante qualunque sia `--n`: misurato su 20.000 righe, **picco 25 MB** invece di ~1 GB, in
2,3 s. Progresso stampato ogni 25.000 righe. `write_local()` è stata rimossa: non serviva più.

Nessun cambio di formato né di interfaccia: stessi argomenti, stesso nome di file finale.
## 2026-07-30 — Una label sconosciuta in un contributo aggiunge una classe al modello, in silenzio

`train_pii.py` costruisce la tassonomia **dai dati**: `label_set` è l'unione delle label presenti
in train + validation e `num_labels = len(label_list)` (righe 315-319). `normalize_labels()` lascia
passare invariata ogni label che non sia in `TAG_MAP` (`TAG_MAP.get(l[2:], l[2:])`).

Conseguenza: un file contribuito che contenga una label non prevista — anche solo un errore di
battitura, `CREDITCARD` invece di `CREDITCARDNUMBER`, `FULLNAM` invece di `FULLNAME` — **non produce
alcun errore**. Diventa una classe nuova della testa di classificazione, con dati di training e zero
support in validation: invisibile nelle metriche, e le percentuali per-tag pubblicate non sono più
confrontabili coi run precedenti. Un cambio di tassonomia può quindi avvenire come effetto
collaterale di un upload, mentre `docs/TASSONOMIA_TAG.md` e `CONTRIBUTING.md` lo descrivono
giustamente come una decisione deliberata (si edita solo `TAG_MAP`/`DROP_TYPES`).

`contribute_dataset.py` ora rifiuta le righe con label fuori dai **22 tag finali** o dai tag grezzi
che `TAG_MAP` sa rimappare, controllando sia `entities` sia `bio_labels`. Il messaggio d'errore
rimanda a `docs/TASSONOMIA_TAG.md`. Chi vuole davvero proporre un tag nuovo apre una PR sul codice,
che è dove la decisione va discussa: cambia la dimensione della testa, impone un riaddestramento e
invalida il confronto con le metriche pubblicate.

---

## 2026-07-30 — Forme nuove sotto `DOCID`: CIG, CUP, polizza, matricola (nessun tag nuovo)

Allargando i tipi di documento oltre gli atti civili compaiono identificativi che il modello non
ha **mai** visto: il **CIG** e il **CUP** di un appalto, il numero di **polizza** in un sinistro, la
**matricola INPS** in un rapporto di lavoro.

Non servono tag nuovi, e questa è la parte importante: identificano una *procedura*, un *contratto*
o una *posizione* — non l'identità di una persona — quindi hanno la stessa politica di mascheramento
di `DOCID`, su cui `TAG_MAP` li rimappa al caricamento. Nessun cambio di `num_labels`, nessun
riaddestramento imposto, metriche pubblicate ancora confrontabili. Il numero previdenziale
**personale** resta invece su `ID_DOC` via `SOCIALNUM`: è un documento della persona, non un codice
di procedura.

Quello che cambia è la **forma**, ed è il punto: oggi `DOCID` conosce solo `NNNN/AAAA` e cifre nude.
Un CIG è alfanumerico a 10 caratteri (`9MUGDORPHV`), un CUP a 15, una polizza ha spesso lettere e
barre (`AB/1234567`), una matricola 10 cifre. Sono grafie che in produzione oggi passerebbero
inosservate. Aggiunti i quattro generatori, gli slot in `ALLOWED_SLOTS`/`SLOT_HINTS` e 5 template
built-in (procedura aperta, denuncia di sinistro, comunicazione di assunzione, reclamo su polizza,
determina a contrarre).

Questa voce dipende dalla validazione della tassonomia (voce sotto): le quattro label grezze vanno
aggiunte all'insieme ammesso, altrimenti il validatore le rifiuta — che è esattamente il
comportamento desiderato per una label non prevista.
## 2026-08-01 — Banca template offline (+60 template, senza Gemini)

Nuovi script `author_templates.py` e `author_templates2.py` (root del repo): scrivono
template legali italiani con **soli segnaposto** `{SLOT}` (nessuna PII reale), seguendo il
principio *"LLM autore, codice etichettatore"*. I template sono validati con la **guardia del
repo** (`llm_template_bank.clean_and_validate` + slot ∈ `generate_synthetic_pii.SLOTS`, niente
nomi inline) e accodati a `dataset/synthetic/legal_templates.json`.

Motivazione: consentono di **arricchire il pool offline da 25 a 85 template senza
`GEMINI_API_KEY`**, aumentando la varietà strutturale (incl. slot lista `NAMELIST`/`ORGLIST`/
`MIXEDLIST` e `PROVINCE`) per mitigare l'overfit strutturale sui tag IT-legali rari
(`CATASTO`/`DOCID`/`CF`/`TARGA`). Complementare al percorso Gemini raccomandato in
`CONTRIBUTING.md`, non sostitutivo. Nessun impatto sul training.
## 2026-07-31 — Esempi con checksum non validi + fix smoke test

Gli esempi CF/PIVA nella documentazione non superavano i validatori del progetto
(`cf_ok`/`piva_ok`), in contraddizione con il claim "checksum matematicamente validi".

- **CF `RSSMRA85H12F205Z` → `RSSMRA85H12F205Y`** e **`RSSMRA85M01H501Z` → `RSSMRA85M01H501Q`**:
  cifre di controllo ricalcolate con l'algoritmo ufficiale (le vecchie fallivano `cf_ok`).
- **PIVA `12345678901` → `12345678903`**: la vecchia falliva `piva_ok` e, essendo il detector
  PIVA `strict=True`, **non sarebbe stata anonimizzata** dalla rete regex se presentata in un
  testo (l'avrebbe presa solo il modello).
- **`smoke_app.py`**: `r["censored_text"]` → `r["anonymized_text"]` (chiave reale di `analyze()`;
  lo smoke test crashava con KeyError).
- Aggiornati README, docs/TASSONOMIA_TAG.md, docs/FORMATO_DATI.md, docs/index.html,
  report/rizzo-pii.typ. Il PDF compilato (`report/rizzo-pii-report.pdf`) va rigenerato con typst.

Nessun impatto su training e pipeline dati.

---

## 2026-06-30 — Porta del backend 5000 → 5005 (conflitto AirPlay su macOS)

Gli utenti macOS vedevano una **pagina bianca**: la porta **5000** è occupata di default
dall'**AirPlay Receiver** (ControlCenter), quindi il WebView Tauri si collegava al servizio
sbagliato. Backend spostato su **5005** (`app.py`, `serve.py`, `desktop_app.py` con default
`PII_PORT=5005`; `lib.rs` `ADDR`/`URL` aggiornati). Override sempre possibile con la env
`PII_PORT`. Nessun impatto sul training. Richiede rebuild/ri-notarizzazione del bundle macOS.

---

## 2026-06-28 — App di anonimizzazione: revisione completa + app desktop Tauri

Riscrittura dell'app locale (`src/app/`) e nuovo packaging desktop. Nessun impatto su training.

**1. Anonimizzazione reversibile** (`app.py`). Ogni PII riceve un **ID univoco** (`[FULLNAME_1]`,
`[IBAN_1]`…); valori identici condividono lo stesso ID → l'LLM resta coerente e il **reverse è 1:1**.
Si genera un **dizionario locale** `{placeholder → valore}` scaricabile in `.json`; nuovo tab
**"Ripristina"** che rimette i valori veri nella risposta dell'LLM (matching tollerante a parentesi
alterate / grassetto markdown). Tutto in locale.

**2. Rete regex + checksum** a supporto del modello (`detect_regex` + `_merge`). Detector per
EMAIL/TELEFONO/IBAN/CF/PIVA/carta/importo/targa. IBAN/PIVA/carta richiedono il **checksum valido**
(mod-97 / Luhn) per non avere falsi positivi; il CF si redige sulla sola forma (molto specifica) e
prende il ✓ solo se il checksum passa. Priorità in caso di sovrapposizione: **checksum-valido ›
regex › modello** (risolve la frammentazione di CF/IBAN del modello).

**3. UI rifatta** (tema chiaro, flusso a 2 step, highlight a colori per tag, hover col valore
originale, legenda cliccabile, drag&drop PDF). **Fix layout**: altezza fissa a finestra → lo scroll
avviene **dentro la textarea e l'anteprima**, non sulla pagina.

**4. Mascotte** (il riccio): logo header + favicon (`mascot_shield`) ed empty state (`mascot_doc`),
serviti da `/assets/` con fallback emoji. Asset in `src/app/assets/`.

**5. App desktop Tauri** (`tauri/`). Architettura **sidecar**: il backend Python/Flask
(`serve.py`, headless) è impacchettato con PyInstaller (`build_sidecar.spec`, CPU, ~1,8 GB col
modello) in `tauri/src-tauri/backend/`; la finestra nativa **Rizzo PII** (WebView2) lo lancia come
processo figlio, attende il server su `127.0.0.1:5000`, mostra l'UI e lo termina alla chiusura.
Splash con badge **UE / GDPR compliant**, **versione** (iniettata da Rust dalla config) e crediti
nell'app (Simone Rizzo · Rizzo AI Academy). `npx tauri build` → **installer NSIS per-utente**
(`Rizzo PII_1.0.0_x64-setup.exe`, ~1,3 GB, non firmato → avviso SmartScreen atteso).

**6. Pulizia repo.** Rimossi output/cache rigenerabili: vecchia build PyInstaller `dist/`, intermedi
`build/`, `__pycache__/`, `_archive/`, e log W&B stray in `src/training/`. `.gitignore` esteso agli
artefatti Tauri. README/CLAUDE/BUILD aggiornati.

---

## 2026-06-28 — Primo run grande `rizzo-pii:0.3B`: risultati e fix PROVINCE

Primo training completo (1 epoca, ~1h40, BATCH 16 ×2). Modello salvato in
`models/rizzo-pii-0.3B/`. Valutazione per-tag su `validation_real.jsonl` (nuovo
`src/training/evaluate_pii.py`, report in `experiments/full_run/eval_validation.*`):

- **F1 micro (overall) = 0,977** · precision 0,989 · recall 0,965 · token-acc 0,997. Forte.
- Quasi tutti i tag 0,95-1,00; `CATASTO`/`CF`/`PIVA`/`ID_DOC`/`DOCID`/`GENDER`/`TARGA` = 1,000.
- **`PROVINCE` = 0,000** (support 400): unico fallimento totale.

Causa-radice (diagnosticata): nei sintetici `PROVINCE` appare **quasi solo** come `Citta' (XX)`
(sigla tra parentesi dopo una città), e nell'**augment era del tutto assente** (0 occorrenze) —
l'unico tag IT-only mai mostrato in testo reale con connettori vari. La validation la testa come
`in provincia di XX` / `prov. XX` → contesto mai visto → il modello predice `O`. Overfit
strutturale puro (gli altri 8 tag iniettati stanno nell'augment → fanno ~1,0).

Fix applicato: aggiunti snippet `PROVINCE` a `INJECTION_SNIPPETS` in `augment_real_pii.py`
(`in provincia di {PROVINCE}`, `prov. {PROVINCE}`, `Prov. di {PROVINCE}`, `in provincia ({PROVINCE})`).
**Per avere effetto serve rigenerare l'augment + riaddestrare** (vedi comandi sotto).
Nota pratica: in produzione `PROVINCE` è un set chiuso (~110 sigle valide) → catturabile con
gazetteer/regex nella rete di sicurezza, quindi è il tag meno critico da sbagliare.

Inoltre: il salvataggio di `metrics.{json,txt}` ora avviene anche per il run **full** (prima
solo subset) → i prossimi run grandi scrivono le metriche in `experiments/full_run/`.

Rigenerare + riaddestrare per la fix PROVINCE:
```powershell
python src/data_pipeline/augment_real_pii.py -n 40000 --out dataset/synthetic/synthetic_pii_it_realaug.jsonl
python src/data_pipeline/build_subset.py        # opz., aggiorna i subset
python src/training/train_pii.py --type full
```

---

## 2026-06-28 — VRAM al limite durante il run grande: BATCH 16 + accumulo gradiente

Sintomo (run grande, osservato): ETA ~1h che di colpo schizza a ~23h in concomitanza col
caricamento dei batch lunghi. Diagnosi con `nvidia-smi` durante il training: **memoria GPU a
16006/16311 MiB (98%, satura)**. Causa: a `BATCH=24`/`MAX_LEN=768` i batch di documenti lunghi
(raggruppati da `group_by_length`) chiedono ~12 GB di attivazioni; con la VRAM già piena — anche
per le app desktop che usano la GPU (Chrome, WhatsApp, Claude, ecc., ~1-2 GB) — l'allocatore CUDA
va in thrashing sui cambi di batch. (RAM di sistema 51 GB: non è quello il limite.)

Fix:
- `BATCH` 24 → **16**: picco attivazioni ~8-9 GB, margine ampio anche col desktop sulla GPU.
- `gradient_accumulation_steps = 2` (`GRAD_ACCUM`): **batch effettivo 32**, a costo VRAM di 16
  (qualità del gradiente invariata/migliore, niente thrashing).
- `EVAL_EVERY` ora calcolato sugli **step ottimizzatore** (`microbatches // GRAD_ACCUM`), così
  l'eval intermedia resta a ~4 valutazioni reali.

Consiglio operativo: chiudere le app che usano la GPU (Chrome/WhatsApp/Video) per liberare 1-2 GB.

---

## 2026-06-28 — Flag `--type {full,subset}` per scegliere il run

La modalità si seleziona da riga di comando invece che con la variabile d'ambiente:
`python src/training/train_pii.py --type full` (default) o `--type subset`. Per compatibilità
`PII_SUBSET=1` continua a forzare la modalità subset. Implementato con `argparse` (parse_known_args)
in cima allo script.

---

## 2026-06-28 — Iperparametri di training: warmup, weight decay, eval intermedia

Tre fix standard al `TrainingArguments` del run grande, decisi prima del primo run completo
di `rizzo-pii:0.3B`. Applicati anche al subset (modalità `PII_SUBSET=1`).

| Modifica | Prima | Dopo | Perché |
|---|---|---|---|
| `warmup_ratio` | assente (0) | **0.05** | ~5% di step di riscaldamento (~1.300 su ~27k). La testa di classificazione è inizializzata da zero: partire a LR pieno destabilizza i primi step. È la mancanza più importante. |
| `weight_decay` | 0.0 | **0.01** | Regolarizzazione AdamW canonica per il fine-tuning di transformer. Piccolo guadagno atteso, rischio nullo. |
| `eval_strategy` | `"no"` | `"steps"`, `eval_steps = steps_per_epoch // 4` | ~4 valutazioni (solo `eval_loss`) durante l'epoca → su W&B si vede la curva **train-vs-val** e si colgono overfit/anomalie senza aspettare la fine del run (4-5h). Le metriche **P/R/F1 entity-level restano calcolate ALLA FINE** (sezione 6 dello script), come prima. |

**Costo dell'eval intermedia**: trascurabile. ~4 pass forward sulla validation (7k righe, run
grande) a `EVAL_BATCH=64` → ~minuto a valutazione, contro 4-5h di training.

**Note di implementazione**:
- `EVAL_EVERY = max(1, steps_per_epoch // 4)`: cadenza relativa, così vale sia per il run grande
  (~27k step → eval ogni ~6.700) sia per il subset (313 step → eval ogni ~78).
- `save_strategy="no"` invariato: niente checkpoint su disco, niente selezione del best model.
  L'eval intermedia serve solo a **osservare** la curva, non a fare early-stopping.
- Il plot di fine run continua a usare solo i punti di *train* loss (le voci di eval nel
  `log_history` hanno chiave `eval_loss`, non `loss`, quindi non inquinano il plot).
- `EVAL_BATCH` 64 → **32**: con l'eval ora *durante* il training (optimizer residente in VRAM),
  un batch di eval 64×768 rischiava OOM. 32 lo evita; l'eval è infrequente, costo trascurabile.

**LR lasciato a 5e-5**: scelta sicura per mmBERT/ModernBERT. Da rivedere solo guardando W&B.

### Da valutare DOPO il primo baseline (non ancora applicati)
Decisioni rimandate, da prendere guardando le metriche **per-tag** su W&B:
- `EPOCHS=2` se a fine epoca 1 la val F1 sta ancora salendo (occhio all'overfit sui sintetici).
- `gradient_accumulation_steps=2` (batch effettivo 48) per gradienti più lisci, costo ~nullo.
- `LR=8e-5` se converge lento; `3e-5` se instabile.
- Pesi di classe / focal loss se i tag rari (`TARGA`, `CREDITCARDNUMBER`) hanno recall basso
  (sbilanciamento FULLNAME ≫ CREDITCARDNUMBER ~66×).

> ⚠️ Il subset 10k **non** è il banco per tunare LR/epoche: le dinamiche (numero di step ~30×
> minore, regime di scheduler diverso) non rispecchiano 645k×1epoca. Serve solo a validare la
> pipeline. Il tuning vero si fa sul run grande osservando W&B.

---

## 2026-06-28 — Performance VRAM: fix del thrashing a MAX_LEN 768

Diagnosi (misurata con micro-benchmark): a `MAX_LEN=768` un batch denso da 32 usa **15,5 GB su
17,1** → l'allocatore CUDA, vicino al tetto, libera/ri-alloca blocchi grossi a ogni batch lungo
(padding dinamico) causando **thrashing**: primi 2 step veloci, poi 24-37 s/step (~3h per 10k).
L'attenzione era già `sdpa` (non era quello il problema).

Fix applicati:
- `PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True` (impostato in cima allo script, prima di
  importare torch) — riduce la frammentazione. Vale per tutti i run.
- `BATCH` 32 → **24** per il run grande (margine VRAM).
- `group_by_length=True` + `LengthGroupedTrainer`: raggruppa sequenze di lunghezza simile (meno
  padding sprecato, batch a memoria uniforme). Usa **lunghezze precalcolate** (conteggio parole)
  per non ri-tokenizzare il dataset lazy — il difetto del `group_by_length` standard.
- Modalità SUBSET: `MAX_LEN=256`, `BATCH=32` → smoke test da ~3 min (era ~3h).

Risultato subset: training in ~108 s, VRAM picco 9,2 GB.

---

## 2026-06-28 — Subset rappresentativi per smoke test/tuning

Nuovo `src/data_pipeline/build_subset.py`: genera `dataset/subsets/train_subset_10k.jsonl` e
`val_subset_5k.jsonl`, stratificati per `(fonte × lingua)` + floor sui tag rari (proporzionale +
floor). Attivati nel training con `PII_SUBSET=1` → artefatti in `experiments/subset_smoke/`.
Servono a validare la pipeline e fare cicli rapidi prima del run grande.

---

## 2026-06-28 — Riorganizzazione della repo

Struttura professionale: codice in `src/{data_pipeline,training,inspect,app}/`, dati in
`dataset/{raw,synthetic,processed,validation,subsets}/`, modelli in `models/<versione>/`,
artefatti dei run in `experiments/<run>/`, documentazione in `docs/`. Tutti i path negli script
sono assoluti (risolti da `__file__`): girano da qualsiasi CWD. Modello di produzione rinominato
`models/rizzo-pii-0.3B` (precedente conservato in `models/pii_model_legacy`). `build.spec`,
`app.py`, `.gitignore` e i doc aggiornati di conseguenza. Dettaglio struttura in
[../README.md](../README.md).
