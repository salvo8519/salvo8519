### Salvatore Miseo

[English](README.md) | Italiano · Portfolio: [salvo8519.github.io/it](https://salvo8519.github.io/it/)

AI developer. Porto l'AI dentro il modo in cui le aziende lavorano davvero, e
la porto in produzione: pipeline agentiche, sistemi RAG, gateway AI e
integrazioni con ERP, WMS e TMS.

Parto dal processo. Da analista funzionale ho ridisegnato in ottica digitale i
processi aziendali in oltre 20 progetti presso clienti. Prima ancora ho
lavorato dieci anni in finanza e real estate: analisi del credito per le PMI,
rischio e valutazione di un portafoglio immobiliare di circa 5 miliardi di
euro, analisi degli investimenti, business plan per sviluppi complessi. Questo
percorso guida il modo in cui costruisco software: i risultati devono essere
esatti, tracciabili e valere quello che costano.

#### Di cosa mi occupo

- **Pipeline agentiche in produzione** - una piattaforma multi-tenant che
  riconcilia fatture passive, ordini e prove di consegna con i costi dell'ERP,
  con gli LLM come motore decisionale e una persona nel ciclo di controllo.
- **Integrazioni enterprise** - API e connettori verso ERP, WMS e TMS, basati
  su contratti dati versionati, livelli e adattatori.
- **AI documentale** - estrazione agentica da documenti complessi; ricerca per
  un progetto finanziato dal programma iNEST (PNRR) sull'AI per la gestione
  documentale.

#### Come lavoro

Il processo e il modello di business vengono prima di tutto. L'AI ha
eliminato i vecchi colli di bottiglia dello sviluppo; il metodo
ingegneristico è ciò che trasforma un prototipo veloce in software di
produzione che scala. Dal problema reale alla produzione: analizzo il
problema reale insieme a chi fa il lavoro; studio processi e flussi di dati;
trasformo le esigenze in requisiti scritti; decido prima architettura,
contratti e sicurezza; costruisco un prototipo rapido su dati reali e lo
valido con gli utenti; lo porto in produzione perché scali, con
osservabilità, controllo degli accessi e audit. Sviluppo con agenti di
programmazione, partendo da specifiche e contratti, a sprint.

#### Open source

**[Fairmark](https://github.com/salvo8519/fairmark)** - Motore di valutazione
deterministico per analisti e agenti AI. Il modello legge e scrive, Fairmark
fa i calcoli: esatti, riproducibili, tracciabili. Core in Rust, SDK Python,
MCP.
[Documentazione](https://salvo8519.github.io/fairmark/) ·
[PyPI](https://pypi.org/project/fairmark/) ·
[crates.io](https://crates.io/crates/fairmark-core)

**[PLCLake](https://github.com/salvo8519/plclake)** - Connettore per i dati
industriali. Raccoglie in tempo reale i dati di PLC, macchine CNC e contatori
di energia tramite un edge gateway (Modbus TCP, OPC UA, MQTT Sparkplug B,
HTTP), cataloga le macchine e i loro segnali, valida e archivia i dati, genera
allarmi e pubblica dataset puliti per Grafana, Power BI e il machine learning.
Gira on-premise, in reti isolate o su Kubernetes. TypeScript, React,
PostgreSQL, edge in Python.
[Documentazione](https://salvo8519.github.io/plclake/)

<a href="https://salvo8519.github.io/plclake/"><img src="https://raw.githubusercontent.com/salvo8519/plclake/main/docs/assets/showcase.png" alt="Console in tempo reale di PLCLake" width="720"></a>

**[SiftLake](https://github.com/salvo8519/siftlake)** - Acquisizione dati con
contratti. I flussi da SFTP, FTP, HTTP, S3, database SQL, cartelle locali o
webhook, in otto formati di file, vengono validati da contratti sui dati; i
record non validi finiscono in quarantena e si possono rielaborare prima di
arrivare ai dataset validati, esposti tramite un'API REST versionata.
TypeScript, Go, Rust, PostgreSQL.
[Documentazione](https://salvo8519.github.io/siftlake/)

<a href="https://salvo8519.github.io/siftlake/"><img src="https://raw.githubusercontent.com/salvo8519/siftlake/main/docs/assets/showcase.png" alt="Dashboard operativa di SiftLake" width="720"></a>

**[CronForge](https://github.com/salvo8519/cronforge)** - Piattaforma
self-hosted per governare job pianificati e workflow aziendali: pianificazioni
che rispettano i calendari delle festività, workflow a più passaggi, log in
tempo reale, coda dei fallimenti con riesecuzione, vault cifrato, matrice dei
ruoli e audit a prova di manomissione. Gli agenti remoti raggiungono le reti
private senza aprire porte in ingresso. TypeScript, React, PostgreSQL, NATS,
runner in Rust.
[Documentazione](https://salvo8519.github.io/cronforge/)

<a href="https://salvo8519.github.io/cronforge/"><img src="https://raw.githubusercontent.com/salvo8519/cronforge/main/docs/assets/showcase.png" alt="CronForge dashboard" width="720"></a>

**[Keelstone](https://github.com/salvo8519/keelstone)** - Template FastAPI
enterprise, pronto dal primo giorno: tenant separati dal database, single
sign-on, contratto API versionato e un livello per gli agenti, ognuno
garantito da test. Copier, Docker, Kubernetes. Pre-release.
[Documentazione](https://salvo8519.github.io/keelstone/)

<a href="https://salvo8519.github.io/keelstone/"><img src="https://raw.githubusercontent.com/salvo8519/keelstone/main/docs/assets/showcase.png" alt="Keelstone: chiavi API di un progetto generato" width="720"></a>

**[Wayloop](https://github.com/salvo8519/wayloop)** - Ciclo agentico
spec-driven per interi progetti software: dall'idea al codice integrato, nelle
tue issue, con le persone ai punti di controllo. Core in Rust. Pre-alpha.
[Documentazione](https://salvo8519.github.io/wayloop/)

#### Progetti privati

**Piattaforma di orchestrazione di workflow AI** - in sviluppo, verso la
maturità. Workflow di automazione serviti come API di livello enterprise: un
workflow entra in un registro e diventa un endpoint autenticato, con permessi,
quote su più livelli, esecuzioni durevoli e tentativi automatici. Contratti su
input, output e ciclo di vita; consumi misurati in unità di lavoro per la
fatturazione; audit e pseudonimizzazione GDPR; white-label per azienda. Il
motore di automazione è una scelta di configurazione, collegato tramite
adattatori. Prossimi passi: parsing strutturato dei documenti e
anonimizzazione dei dati personali, che intendo rilasciare come servizio open
source separato scritto in Rust.

**Help desk aziendale con RAG** - piattaforma di conoscenza multi-tenant per
aziende e reparti, con accesso basato sui ruoli, un hub della base di
conoscenza e un agente AI di help desk. FastAPI, React. MVP funzionante; il
prossimo passo è portare il database vettoriale su Qdrant.

**Servizio di autenticazione enterprise** - progettato insieme alle analisi di
sicurezza, di architettura e GDPR, compreso il registro dei trattamenti.
FastAPI.

#### Stack

Python (FastAPI, asyncio) · Rust · TypeScript / React · PostgreSQL · Redis ·
Celery / RabbitMQ · NATS · Docker · Kubernetes · LangGraph · LangChain · LiteLLM ·
Langfuse · Qdrant / pgvector · MCP

#### Formazione

Master in Real Estate Finance, SDA Bocconi – MIP Politecnico di Milano ·
Laurea in Scienze dell'Economia e Amministrazione d'Azienda, Università di
Salerno

#### Contatti

[Portfolio](https://salvo8519.github.io/it/) ·
[LinkedIn](https://www.linkedin.com/in/salvatore-miseo-72881a134) ·
Salerno · Italiano, inglese
