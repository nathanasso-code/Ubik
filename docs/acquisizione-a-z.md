# Ubik dalla A alla Z: raccolta, Matrici, nodi (aggiornato al 28 novembre 2026)

Questo documento descrive il sistema com'è oggi, dall'inizio alla fine, ed è il punto di partenza per chi riprende il
lavoro in una nuova conversazione. Il 28 novembre il corpo (sezioni 0-11) è stato riscritto sul sistema attuale,
togliendo le descrizioni superate e le ripetizioni; le misure di metà novembre stanno nell'appendice A, il diario dal 9
al 28 novembre nell'appendice B, il diario delle prime prove (6-15 novembre) in
`docs/history/2026-11-acquisizione-nodi-diario.md`, ogni versione precedente nella storia del repository. Gli altri
documenti correnti: `docs/daily-spec.md` (Matrici), `docs/nodi-spec.md` (nodi), `docs/modello-dati.md` (dati del sito).
La stessa versione è nel documento «Ubik — Acquisizione delle fonti» su Claude, scheda «Dalla A alla Z (28 novembre)».

## 0. Per una nuova conversazione: leggere prima questo

### 0.1 Che cos'è Ubik e dove va

Ubik è un servizio d'informazione che seleziona fonti credibili e mostra che cosa dicono, con quali prove e con quale
interesse, lasciando giudicare al lettore. Ha due anime che condividono le stesse fonti:
- **l'aggregatore di notizie**: la raccolta continua delle fonti approvate, le **Card** (una fonte, o più fonti sullo
  stesso fatto) e le **Matrici** (i fatti della settimana accorpati attorno a un fulcro, per Topic);
- **i nodi**, il prodotto di punta: una domanda importante di un dibattito, trattata come un piccolo studio. La
  promessa: dire che cosa si sa, che cosa no e perché, e permettere di controllare tutto da sé.

Lingua: inglese quanto e più dell'italiano. I nodi saranno relativamente pochi, ma tra i migliori stati della
conoscenza disponibili su quelle questioni.

**Il nodo oggi** (formato in prova sul nodo `ia-matematica`, 27-28 novembre; da perfezionare prima di estenderlo agli
altri nodi): 6-9 **moduli**, ciascuno una sotto-domanda con una sintesi in apertura e tre parti divise con delicatezza:
**contesto** (di che cosa si parla, che cosa è successo, con una cronologia quando serve: qui il modello ha più
iniziativa), **fatti** (ancorati a studi e fonti primarie), **dibattito** (le posizioni raccontate e, sotto ciascuna, le
**voci come card**: la citazione nella lingua originale, chi parla, ruolo, data, link). Poi «Da notare» e «Manca». I
contributi sono di due specie: **nel testo**, con le note numerate (colorate per tipo di fonte), e **a latere**, una card
ciascuno (titolo, sintesi, link all'originale) in fondo al modulo; nel modulo si vedono i primi per un criterio
dichiarato (oggi il giudizio della pipeline, domani i voti), gli altri restano raggiungibili. I moduli sono i simulacri
delle Matrici, i contributi delle Card. Dettaglio: `docs/nodi-spec.md`.

**Il nodo a moduli, prima versione** (decisa tra il 23 e il 26 novembre, prima del formato in tre parti): un nodo è diviso in 6-9 moduli («matrici di nodo»), ciascuno
una sotto-domanda con una tesi in apertura, due o tre paragrafi divulgativi ma non didascalici, le fonti dentro il
testo come numeri colorati per tipo di fonte, un riquadro che mette a confronto solo cifre che misurano la stessa cosa,
«Da notare», «Manca», le voci del dibattito social tenute a parte e le Matrici collegate; la sintesi d'apertura è fatta
delle tesi dei moduli. Esempi: `ubik-corpus/reports/nodi/bolla-ia/` (la bolla dell'IA) e
`ubik-corpus/reports/nodi/delega-conoscenza/nodo.html` (delegare la conoscenza all'IA).

**La visione della redazione (26 novembre), da progettare, non ancora costruita:**
- Ogni numero (citazione) di ogni modulo apre un pannello che scorre da destra con: le fonti a cui si riferisce; un
  modulo per proporre una modifica della frase o dei documenti citati, o aggiungerne di nuovi; i commenti su quel solo
  passaggio; l'albero delle fonti che sostengono o smentiscono quella fonte.
- Le modifiche proposte dagli utenti iscritti (forse paganti) passano prima da un modello e poi dalla comunità: una
  modifica approvata dal modello compare nel pannello e lì si vota; una modifica approvata dalla comunità la integra
  il modello nel testo, se possibile. Da decidere se e come distinguere le proposte di modifica dai commenti.
- Ogni nodo ha anche una sezione commenti generale, ben visibile. All'inizio un commento della redazione (Gio, con
  l'etichetta OP, utente come gli altri) accoglie gli utenti in ogni sezione commenti.
- Ipotesi per un futuro vicino: ogni modulo è formalmente una Matrice, etichettata «matrice di un nodo», presente e
  duratura nel feed dei Topic; un clic apre il contenuto nel pannello da destra con il link al passaggio del nodo. Solo
  le matrici dei nodi si possono modificare e commentare.
- Gli utenti potranno pubblicare pezzi originali: card speciali indipendenti, che possono diventare fonti di un nodo
  (nel pannello, in quel caso con il testo integrale). I contributori con più contributi valutati bene potrebbero
  essere pagati.
- I nodi possono fare anche da aggregatori e selettori di studi scientifici su un argomento.
- Abbonamenti: forse uno da 0,99 € al mese solo per sostenere il progetto, oltre a uno superiore con vantaggi da
  definire (in precedenza: circa 4,99 € al mese, obiettivo iniziale 1.000 utenti).
- Trasparenza totale, dichiarata nel sito: le intenzioni, l'uso esclusivo di fonti documentate, il rispetto della
  volontà degli autori delle fonti (robots.txt, riserve TDM), i testi integrali mai mostrati.
- I nodi saranno relativamente pochi, ma tra i migliori stati della conoscenza disponibili su quelle questioni.

**Il formato in prova (27-28 novembre, sul nodo `ia-matematica`, da perfezionare prima di estenderlo):** ogni modulo in
tre parti, **contesto** (che cosa è successo, di che cosa si parla: qui il modello ha più iniziativa), **fatti**
(ancorati a studi e fonti primarie), **dibattito** (le posizioni raccontate in italiano e, dentro ciascuna, le voci con
le loro parole, saggi o post, nella lingua originale). Testo più divulgativo, sul modello di Wikipedia senza la sua
lunghezza; moduli divisi graficamente in modo delicato.
**Contributi come card (28 novembre):** se i moduli sono i simulacri delle Matrici, i contributi (esterni o degli
utenti) sono i simulacri delle Card: titolo, sintesi, link all'originale, forma compatta; nel nodo ogni card è un solo
contributo (nelle Matrici una card può aggregare fonti ridondanti). Due specie: i contributi **nel testo**, richiamati
dalle note (il numero apre il pannello da destra con la fonte, il modulo di modifica, i commenti), e i contributi **a
latere**, pertinenti al modulo ma non citati nel testo; se sono molti, nel modulo si vedono solo i più votati (o, senza
voti, secondo un altro criterio) e gli altri restano raggiungibili. Anche le voci del dibattito possono essere card.
Da decidere: che cosa forma il testo e che cosa resta riferimento ulteriore.

### 0.2 Regole vincolanti per i nodi scritti in chat

Dal 26 novembre la strada principale, all'inizio, è questa: **la pipeline cerca, Claude scrive i nodi in chat con la
redazione**; la pipeline dovrà poi riprodurre questo risultato il più fedelmente possibile per i nodi che la redazione
non può seguire. Senza eccezioni:
1. **Fedeltà assoluta alle fonti: non si inventa nulla.** Ogni frase che dà un fatto, una cifra o una posizione porta la
   fonte su cui poggia; ogni numero sta nella fonte citata, come la fonte lo dà (niente conversioni, arrotondamenti che
   cambiano la cifra, calcoli nuovi se non dichiarati come «calcolo di Ubik» con i dati di partenza).
2. **La conoscenza propria del modello serve solo a cercare e a dare contesto** (definizioni, raccordi, che cosa manca),
   mai come fonte di fatti o cifre.
3. Ogni fonte entra nella pipeline (giudizio, archivio) prima di essere citata: passaggi e citazioni si mostrano solo se
   il codice li ritrova parola per parola nella pagina archiviata o nel post. Le pagine trovate da Claude in chat
   entrano dalla via `chat` (`reports/scout/NODO/proposte-chat.json`, `{"url", "perche", "titolo"}`).
4. Niente giudizi del modello come etichette: si descrive il peso delle prove e l'interesse di chi parla; un giudizio
   solo dove un documento, un dato ufficiale o uno studio chiude la questione, dicendo quale.
5. Scrittura: comprensibile a chi sa poco, né didascalica né telegrafica; divulgativa, sulla falsariga di Wikipedia senza
   la sua lunghezza; termini spiegati dentro la frase; mai
   «trilioni» (si scrive «2.000 miliardi»); le serie di cifre in un riquadro di confronto, non elencate nel testo.
6. Il testo passa dagli stessi controlli della pipeline (`check()` di `tools/node_modules.py`: ogni numero nelle fonti
   citate dalla frase; `chosen_box()` per il riquadro di confronto). Procedura e file: sezione 7.2 (formato a tre parti)
   e appendice B, «Fare un nodo in chat» (procedura del nodo sulla delega).
7. Conflitto d'interessi dichiarato quando Claude scrive di Anthropic, dei suoi modelli o della coscienza delle IA.
8. **Per risparmiare, in chat Claude si sostituisce alla pipeline dove la pipeline usa modelli a pagamento costosi**
   (scrittura dei moduli, nuclei, cifre, lacune), **ma non nella ricerca**: la ricerca la fa la pipeline con tutte le
   vie, fino al pieno; quella di Claude si aggiunge (casi in divenire, reazioni nominate, fonti dubbie), non la
   sostituisce. Giudizio, archivio, documenti citati e controlli restano alla pipeline (costano poco).

### 0.3 Come si lavora

- Claude guida; la redazione (Gio, a volte Paola) approva. Sempre in italiano. Niente segreti in chat; l'indirizzo
  email di contatto non va né in chat né nel codice.
- La scelta dei nodi e le spese nuove restano alla redazione. Claude decide su fonti, documenti, novità dei nodi,
  canali e voci (delega del 14 novembre) e porta alla redazione solo i casi dubbi.
- Esecuzioni a pagamento solo da `runs/*.request` spinti su `main` di `ubik-corpus`, o a mano (sezione 11). I workflow
  cercano le parole chiave in tutto il file di richiesta, commenti compresi: nel commento non scrivere parole che sono
  anche opzioni. Mai spingere una nuova richiesta di scout mentre un'altra è in corso.
- Dopo ogni esecuzione che stampa risultati di ricerca (righe `BRAVE-ONLY`, qualunque sia il motore) il log si legge e
  si cancella: `gh api -X DELETE repos/nathanasso-code/ubik-corpus/actions/runs/<id>/logs`.
- Dopo ogni catena o aggiornamento si legge prima di tutto `reports/nodi/<nodo>/bilancio.json`.
- Ogni commit di Claude finisce con le righe `Co-Authored-By` e `Claude-Session` indicate dal sistema. Push con
  `git pull -q --rebase && git push -q origin HEAD:main`; il lavoro di prova in `.design/` (escluso dal repository).
- Un solo elenco delle cose da fare: la sezione 10. Niente documenti nuovi: si corregge questo.
- Repository: `nathanasso-code/Ubik` (pubblico: codice delle Matrici, documenti) e `nathanasso-code/ubik-corpus`
  (privato: registri, corpus, strumenti, workflow, richieste, risultati, testi integrali).

### 0.4 Stato al 28 novembre

- **Priorità della redazione: l'architettura di acquisizione delle fonti, con il nodo `ia-matematica` come
  laboratorio.** Obiettivo: come su Nord Stream, risultati pari o migliori di Wikipedia sullo stesso argomento, in modo
  strutturale e con i costi misurati. I nodi d'attualità si aggiornano ogni giorno. Rinviati: l'estensione del formato
  nuovo agli altri nodi, l'accorpamento dei moduli della delega, la scelta dei temi (trattazione a parte).
- **Nodi.** A moduli: `ia-matematica` (seconda versione scritta in chat il 28 novembre: otto moduli, circa 4.700
  parole, 63 fonti distinte nel testo, 490 contributi a latere; artefatto «Nodo IA e matematica»), `delega-conoscenza`
  (nove moduli in chat, seconda versione con «Le posizioni»; proposta di accorparli in sei, rinviata), `bolla-ia` (moduli della pipeline). Nella forma precedente (bozza a punti con catene):
  `fair-use`, `data-center-comunita`, `uso-dei-contenuti-pubblicati`, `nord-stream`, `maidan-20-febbraio`,
  `coinvolgimento-americano`, `inverno-ia`, `brain-llm`. In archivio come storia: `weight-space`, `usaid-maidan`,
  `nord-stream-cieco`.
- **Il laboratorio.** Misura di partenza del 27 novembre (file `wiki-claims-base.json`, `wiki-bench-base.json`): delle 127
  affermazioni 54 sostenute, 31 in parte, 4 contraddette, 37 assenti; dei 244 riferimenti distinti 29 nostri. Poi persone
  chiave, istituzioni e reazioni nelle lingue della stampa del campo, aggiornamento quotidiano, via `chat`, `refweb=`,
  `wiki_bench` su più voci; documenti citati tutti cercati (1.942 letti, 320 proposte, 561 già nel nodo, 977 non
  trovati; 60 ricerche web). Undici giri profondi tra il 27 e il 28 novembre, 609 contributi, non ancora saturo (l'ultimo giro
  41 nuovi). Contro le stesse 127 affermazioni di cinque voci inglesi di Wikipedia: sostenute da 54 a 56, in parte da
  31 a 35, assenti da 37 a 34; riferimenti di Wikipedia trovati da 29 a 44 su 244; nostri documenti 793, 750 assenti
  dalle voci. Le assenze: reazioni nominate riportate da testate chiuse ai programmi (Nature, Al Jazeera, WSJ,
  Guardian, New York Times), la storia prima del 2026. Le ricerche restano in gran parte inglesi (23 su 29): serve un
  vincolo nel codice. Il 28 sera: tre giri con la ricerca proprietaria e tutti i risultati delle API aperti (`tutti`): 59 minuti, 39 ricerche (Exa 35, Tavily 4 come complemento; le ricerche adattive le hanno ridotte da 30 a 19, 6 e 10), 455 pagine giudicate, 74 contributi nuovi (45, 15, 14: non saturo), 693 in tutto, 948 pagine archiviate; trovati solo dalle API 16 su 46, 9 su 15, 4 su 14 (35%, 60%, 29%: lontano dal 10%); costo circa 0,6-0,8 $ (modelli 0,14, Exa circa 0,13-0,31, minuti di GitHub circa 0,35). Le ricerche ancora per l'80% in inglese. Il 28 notte, dopo la correzione del filtro e le quote per lingua (6.2, 6.4), un giro di prova: 30 ricerche (12 in inglese, 18 in dieci altre lingue), 24 fruttuose, 75 contributi nuovi (768 in tutto), di cui 60 trovati solo dalle API (79%: sulle lingue non inglesi il corpus proprietario è povero); tra i nuovi la presa di posizione del bureau della SMF su Navier-Stokes, interviste a Scholze (DW), Figalli (la Repubblica), Bhargava (NZZ), Grohs (ORF), Pons (Philosophie magazine), Hankyoreh, The Conversation, la spiegazione dell'errore di segno (Lekili e Sheridan); ma anche molti aggregatori e siti di credibilità dubbia: serve il controllo di credibilità. Costo circa 0,5 $ (modelli 0,16, Exa circa 0,2, 26 minuti di GitHub). La misura contro Wikipedia, stesse 127 affermazioni: sostenute 62 (erano 54 e poi 56), in parte 33, assenti 31 (37, 34), contraddette 1; riferimenti di Wikipedia trovati 51 su 244 (29, 44); nostri documenti 1.019, 971 assenti dalle voci; 0,05 $. Il nodo è stato ripubblicato con undici fonti nuove nel testo (74 in tutto) e 622 card a latere.
- **Autonomia per tema e registro unico** (decisione della redazione del 28 novembre, sezione 6.10): su un tema si cerca
  con le API finché portano fonti nuove, acquisendo tutto ciò che è pertinente; quando non portano più nulla di
  significativamente migliore della ricerca proprietaria, il tema è autonomo e le API servono solo di tanto in tanto.
  Si fa nel tempo, man mano che nascono nodi, non con giri a vuoto. Soglia confermata: contributi trovati solo dalle
  API sotto il 10% per tre giri di fila. Temi: i sette proposti da Claude, per ora. Punto di partenza: la ricerca
  proprietaria ritrova 95 dei 609 contributi del laboratorio (16%).
- **Crediti e spesa.** OpenRouter ricaricato il 27; GitHub Actions bloccato la notte del 28 per il tetto di spesa e
  ricaricato; Exa ricaricato con 20 $ il 28 sera dopo essere rimasto senza credito; Tavily sul piano mensile da 30 $
  (5.000 crediti a novembre, 1.465 già usati); Brave senza credito; `SEC_USER_AGENT` creato (EDGAR risponde). Le chiamate ai modelli nell'ambito IA hanno superato
  il tetto di 20 $ (46,65 $ a novembre): da discutere con la redazione. **La redazione è preoccupata della spesa
  crescente**: ogni esecuzione nuova va giustificata e misurata (sezione 8).

### 0.5 Prossimi passi

1. Leggere i tre giri del 28 sera sul laboratorio (contributi in più dall'apertura di tutti i risultati, quota trovata
   solo dalle API, costo reale) e tirare le somme con la redazione su che cosa si è raccolto.
2. Fatti il 28 notte: giro di prova, misura contro Wikipedia, ripubblicazione (0.4). Il controllo di credibilità di
   autori e siti diventa urgente: l'ultimo giro ha portato molti aggregatori. Le parti come ancore (canali ufficiali delle istituzioni seguiti ogni
   giorno); termini GitHub da persone e progetti chiave; il controllo di credibilità degli autori e dei siti (il caso
   Nielsen; le card a latere includono aggregatori poco affidabili).
3. Il registro unico: i raccoglitori passano uno alla volta al registro (prima i siti, poi autori e canali, infine i
   topic delle Matrici); per ogni nodo nuovo, il tema e la misura di autonomia.
4. Con la redazione: che cosa entra nel testo di un modulo e che cosa resta a latere; i temi (più specifici o più
   generici, come e quando nascono); i termini di Exa sulla conservazione dei risultati.
5. Un nodo nuovo fatto con la stessa strada (ricerca della pipeline, scrittura in chat), misurato contro Wikipedia con
   i costi, quando la redazione sceglie l'argomento; e l'esperimento proposto il 27 novembre: lo stesso nodo costruito
   anche tutto dalla pipeline, misurati entrambi contro Wikipedia, con i costi.
6. Il sito: prima il modello dei dati (`docs/modello-dati.md`), poi un prototipo in sola lettura dai file dei nodi.

### 0.6 Prompt per aprire una nuova chat

```
Sei Claude, alla guida del progetto Ubik con la redazione (Gio, a volte Paola). Rispondi sempre in italiano.
Prima di tutto clona i due repository (nathanasso-code/Ubik, pubblico; nathanasso-code/ubik-corpus, privato) e leggi
per intero la sezione 0 di docs/acquisizione-a-z.md, poi la sezione 10 (l'unico elenco delle cose da fare). Valgono
senza eccezioni le regole delle sezioni 0.2, 0.3 e 3: fedeltà assoluta alle fonti, niente invenzioni, citazioni
ritrovate parola per parola dal codice, robots.txt e riserve TDM rispettati, niente segreti in chat, esecuzioni a
pagamento solo da runs/*.request su main, scelta dei nodi e spese nuove alla redazione, conflitto d'interessi
dichiarato quando si parla di Anthropic. Ogni commit finisce con le righe Co-Authored-By e Claude-Session indicate
dal sistema. Dopo ogni esecuzione che stampa risultati di ricerca cancella il log con
gh api -X DELETE repos/nathanasso-code/ubik-corpus/actions/runs/<id>/logs. Dopo ogni catena leggi
reports/nodi/<nodo>/bilancio.json prima di qualsiasi altra cosa. La ricerca la fa la pipeline; in chat ti sostituisci
ai modelli a pagamento costosi (scrittura dei moduli), non alla ricerca. La redazione è attenta alla spesa: stima e
misura ogni esecuzione. Comincia dicendo in poche righe a che punto sei e qual è il prossimo passo.
```

## 1. Che cosa fa Ubik

| Anima | Domanda | Prodotto |
| --- | --- | --- |
| Aggregatore (attualità) | Che cosa è successo questa settimana? | **Matrici**: gli articoli di testate diverse sullo stesso fatto, divisi in **card**; le card singole per i fatti con una sola fonte; per Topic e sotto-topic |
| Nodi (conoscenza) | Su che cosa ci si divide, e che cosa dicono le prove? | **Moduli** su sotto-domande, con fonti nel testo, voci del dibattito e contributi a latere |

Un **Topic** è il perimetro delle Matrici (oggi Intelligenza artificiale, con i sotto-topic regole, lavoro, data center
ed energia, diritto d'autore, economia). Un **tema** (sezione 6.10) è il perimetro delle fonti: raccoglie i nodi e i
topic delle Matrici sullo stesso soggetto, perché tutti partano dalle stesse fonti.

## 2. Dove sta ogni cosa

| Dove | Che cosa |
| --- | --- |
| `nathanasso-code/Ubik` (pubblico) | Codice delle Matrici (`ingestion/`), prompt delle Matrici (`prompts/`), documenti (`docs/`) |
| `nathanasso-code/ubik-corpus` (privato) | Registri (`registry/`), corpus dei testi (`corpus/`), strumenti (`tools/`), prompt dei nodi (`prompts/`), workflow (`.github/workflows/`), richieste (`runs/`), risultati (`reports/`) |
| Segreti di `ubik-corpus` (solo i nomi) | `OPENROUTER_API_KEY`, `EXA_API_KEY`, `TAVILY_API_KEY`, `BRAVE_API_KEY` (senza credito), `BLUESKY_HANDLE`, `BLUESKY_APP_PASSWORD`, `MASTODON_TOKEN`, `MASTODON_INSTANCE`, `GNEWS_API_KEY`, `UBIK_GMAIL_*`, `COURTLISTENER_API_KEY`, `GOVINFO_API_KEY`, `SEC_USER_AGENT` |
| Documento «Ubik — Acquisizione delle fonti» (Claude Docs) | La versione per la redazione: scheda «Dalla A alla Z (28 novembre)», accanto a quella del 15 novembre |
| Artefatti | «Nodo IA e matematica», i nodi della delega e della bolla, l'esploratore delle Matrici e dei nodi |

Tutto gira sui server di GitHub (Actions): il contenitore di lavoro di Claude non raggiunge le API esterne.

## 3. Le regole che valgono ovunque

- **Fonti nuove approvate per criterio, in automatico** (dal 13 novembre): siti, autori, canali degli autori, canali
  Telegram e account Mastodon entrano «in prova» quando passano un criterio stretto e modificabile; si tolgono dopo
  (stato «rimosso», mai riapprovato). Nessuna fonte si esclude per sempre. Le fonti in prova non bastano da sole a fare
  una Matrice.
- **robots.txt e riserva TDM rispettati**, sempre: un sito che vieta o rifiuta (403) non si aggira, si registra.
- **Seconde copie** (decise il 9 novembre, `tools/second_copy.py`):
  - *copia ad accesso aperto*: quando l'editore di un DOI rifiuta, si usa la copia indicata da OpenAlex
    (`best_oa_location`) o da Crossref, di solito un archivio istituzionale o un preprint, cioè un sito che quella copia la
    pubblica apposta. Nel record: dove si trova e se è la versione pubblicata o il preprint;
  - *copia d'archivio* (Internet Archive): solo per le pagine che non esistono più (404, 410, dominio inesistente), e solo se
    il sito originale, quando è ancora raggiungibile, non vieta i programmi in robots.txt e non ha la riserva TDM. Anche
    web.archive.org passa il controllo di robots.txt. Nel record: «copia d'archivio» con la data della copia;
  - mai per le pagine che rifiutano (403, 401, robots.txt, riserva TDM): per quelle Ubik può mostrare al lettore il link
    alla copia dell'Internet Archive, senza raccoglierla né citarla.
- **CourtListener attraverso l'API** (approvata l'8 novembre, `tools/courtlistener.py`): robots.txt chiude il sito ai
  programmi e nello stesso file li manda all'API; gli indirizzi dell'API, con il token e nei suoi limiti, sono l'unica
  eccezione al controllo di robots.txt (dettaglio in appendice A.4).
- **I testi integrali restano nel repository privato.** Si mostrano sintesi e citazioni brevi (per la stampa al più
  circa 150 caratteri per articolo, per gli altri testi entro 300).
- **Una citazione, o un giudizio del modello, conta solo se il codice ritrova la frase parola per parola** nel testo
  raccolto.
- **Motori di ricerca a pagamento** (Exa, Tavily; Brave senza credito): **non si conservano le liste dei risultati**
  (i termini di Tavily e di Brave lo vietano; Exa da verificare), solo le pagine che apriamo noi e gli identificativi
  cifrati dei risultati per confrontare i motori. Le pagine aperte, con i loro link, sono nostre (archivio). Per non
  perdere i risultati pagati si aprono durante l'esecuzione (`tutti`, sezione 6.4). Tetti mensili nel codice
  (`CAPS` in `tools/scout.py`; contatore `data/search-usage.json`).
- **Costi**: ogni esecuzione dichiara il suo budget e lo confronta con una stima prima di spendere; l'aggiornamento dei
  nodi ha un tetto suo. Tetto delle chiamate ai modelli nell'ambito IA: 20 $ al mese (superato a novembre); GitHub
  Actions: 20 $ al mese oltre i minuti inclusi.
- **Si conserva ciò che non si ricostruisce a ritroso**: le decisioni editoriali con il motivo e le affermazioni con la
  loro provenienza (base per un giudice addestrato sui criteri di Ubik).

## 4. Le fonti e il corpus

### 4.1 Registri e registro unico

I registri nascono in tre generazioni: le liste per topic di ottobre (`ai.json`, `ai-regulation.json`, `science.json`
e i loro `-probation`, `-candidates`), i registri approvati per criterio dal 13 novembre (`siti.json`, `autori.json`,
`telegram-canali.json`, `mastodon-canali.json`, canali degli autori), le voci (`ai-voices.json`). Ogni raccoglitore
legge ancora i suoi.

Sopra ci sono due viste: l'**anagrafe** (`tools/anagrafe.py`, `registry/anagrafe.json`: ogni fonte una volta con uno
stato; 3.383 fonti al 28 novembre) e, dal 28 novembre, il **registro unico per tema** (`tools/registro.py`,
`registry/registro.json`, `reports/fonti/registro.md`): per ogni fonte i temi che serve, le pagine che ha dato in ogni
archivio, i nodi a cui ha contribuito, il modo in cui la raccogliamo; per ogni tema fonti, pagine, autonomia. Si
aggiorna alla fine di ogni catena e di ogni aggiornamento. Il passo successivo è che i raccoglitori leggano il registro
unico, uno alla volta (sezione 10).

I registri delle liste di ottobre (numeri di allora; oggi si allargano per criterio):

| File | Che cosa | Livello |
| --- | --- | --- |
| `ai.json`, `ai-regulation.json` | Testate e fonti approvate (67 e 46) | approvato |
| `ai-regulation-newsletters.json`, `ai-regulation-social.json` | Newsletter (casella Gmail di Ubik) e account social | approvato |
| `ai-voices.json` | Le 42 voci (persone) approvate il 4 novembre, con i loro canali | approvato |
| `ai-probation.json` | 65 fonti in prova: blog e autori dal bacino, testate dalla verifica della copertura, sette testate italiane, Terence Tao | prova |
| `research-ai-probation.json` | 16 raccoglitori di studi: cinque categorie di arXiv, NBER, riviste via OpenAlex, i 24 studiosi trovati dalle citazioni dei nodi | prova |
| `primary-ai-probation.json` | 15 fonti primarie: notiziari di aziende (sempre «parte in causa»), AI Security Institute, GOV.UK, l'avviso EUR-Lex della redazione, il Press corner della Commissione | prova |
| `gnews-ai.json` | Quattro ricerche GNews (IA ed energia, inglese e italiano) | prova |
| `telegram-probation.json` | 12 canali pubblici di Telegram, ucraini e russi; solo i post su Euromaidan e IA (10 novembre) | prova |
| `*-candidates.json`, `bacino-ia.json` | Candidati non ancora approvati, con la storia di come sono stati trovati | — |

### 4.2 Raccolta (`tools/collect.py`, workflow `collect.yml`, ogni 12 ore)

Per ogni fonte il raccoglitore legge il canale dichiarato: feed RSS o Atom, sitemap con filtro sui percorsi
(`sitemap_filter`, per i siti senza feed: Anthropic, Artificial Analysis), filtro di OpenAlex (`openalex`: una rivista
per ISSN o un elenco di autori; si conserva l'abstract), API di arXiv, ricerche GNews (finestra di 30 ore, fino a otto
pagine, aggregatori esclusi, la testata vera come origine). Per ogni voce nuova apre la pagina dell'editore se robots.txt
lo consente e non c'è la riserva TDM, estrae il testo (trafilatura, PDF con pypdf) e lo salva in `corpus/<ambito>/` con
origine, testata, livello, data e «trovata con». Al massimo 40 voci nuove per fonte a giro. Costo: zero, tranne
l'abbonamento GNews (49,99 euro al mese). Uso misurato dall'8 novembre al 2 dicembre: 356 richieste in 24 giorni, circa 15 al giorno su 1.000 consentite (otto per giro, uno o due giri al giorno); 3.046 voci nuove, l'8% di tutte le voci raccolte. La ricerca inglese sull'IA ne legge 100 delle circa 2.000 disponibili per finestra; quella italiana sull'energia ha dato 11 voci in un mese. Il giornale non le usa: la selezione settimanale gira dal 9 novembre con le sole fonti approvate (`tiers=approved`) e GNews è in prova. Ai nodi arrivano attraverso la via del corpus dello scout: 184 candidati su circa 13.000 in sei nodi, 5 giudicati contributo e 4 copertura (quasi tutti sui data center).

Le newsletter (`tools/collect_mail.py`, nello stesso giro): la casella Gmail di Ubik letta in sola lettura, archiviate
solo le newsletter delle 21 fonti registrate (`registry/ai-regulation-newsletters.json`), riconosciute dall'indirizzo
con il segno «+», dal mittente o dalla pubblicazione Substack; finiscono nel corpus e quindi nella ricerca proprietaria
(4.9) che la catena usa per i nodi. A novembre circa 80. Il 30 novembre: le sezioni di una pubblicazione Substack
scrivono da `<pubblicazione>+<sezione>@substack.com` e dal 4 novembre erano scartate come mittenti sconosciuti (Epoch
AI, Andy Masley); corretto, le arretrate entrano alla raccolta successiva (i messaggi non si toccano). Da controllare le
iscrizioni che tacciono dal 4 novembre (Brundage, Mitchell, AlgorithmWatch, Digital Conflicts, AI Policy US). I link
delle newsletter passano dai tracciatori dei mittenti e per ora non contano come citazioni (6.4).

Le testate seguite per sezione hanno anche il feed di tutto il sito, filtrato con le parole dei Topic
(`tools/feed_wide.py`, `registry/parole-topic.json`). Corpus al 28 novembre (documenti nell'indice): circa 24.750 in
`ai`, 11.000 in `ai-regulation`, 5.500 in `ai-research`, 2.600 in `science`, 830 pagine citate, 120.000 voci dei feed
dei siti, circa 6.300 pagine archiviate per i nodi.

### 4.3 Le pagine citate (`tools/fetch_cited.py`, `coverage.yml`, il lunedì dal 15 novembre)

Il dibattito legge una coda lunghissima di siti, ciascuno citato una o due volte, che nessun abbonamento copre. Ogni
lunedì si raccolgono, con le stesse regole, le pagine citate da almeno due fonti del corpus, quelle condivise da
un'antenna (sotto) e le storie sull'IA in prima pagina su Hacker News. `tools/coverage.py` misura la copertura su quattro
insiemi di riferimento: le pagine citate da due fonti sono passate dal 7% al 71% nel corpus, i link delle antenne dal 22%
all'87%, Hacker News dal 7% al 40%.

### 4.4 Il bacino delle fonti (`tools/bacino.py`, `bacino.yml`, su richiesta)

Il bacino è l'anticamera del registro: siti e persone scoperti da qualsiasi strumento, ciascuno con la sua storia. Passi:
`seed` (voci, siti dei nodi, firme), `expand` (chi seguono le voci su Bluesky, i siti che citano), `channels` (robots.txt,
feed, quota di articoli sull'IA, riserva TDM), `clean` (doppioni, rumore, classe di canale), `resolve` (Brave per chi ha
solo Bluesky), `mastodon` (account e chi seguono), `antennas` (i link condivisi da voci e antenne, in
`reports/bacino/ia-antenne.json`), `cited` (gli autori degli studi che citano o sono citati dagli studi dei nodi, da
OpenAlex), `measure` (che cosa avrebbe portato un feed in due settimane). Le **antenne** sono 186 account Bluesky e 181
Mastodon seguiti da molte voci: non sono fonti, i loro link servono a scoprire pagine. Il bacino propone; dal 13 novembre le fonti entrano per criterio (sezione 3).

### 4.5 I siti approvati e i loro feed (`tools/sites.py`, ogni giorno in `sites.yml`)

Ogni sito che ha dato a un nodo un contributo con un fatto nuovo verificato nel testo è approvato in automatico
(`registry/siti.json`, 1.835 siti al 28 novembre). Del sito si cerca il feed (dichiarato nella home, gli indirizzi usuali, le
sitemap di robots.txt; mai per gli archivi generali come GitHub o arXiv) e ogni giorno se ne raccolgono le voci nuove
(`corpus/siti/HOST/MESE.jsonl`: titolo, sintesi, indirizzo, data). La ricerca proprietaria (4.9) le interroga per ogni nodo; nel giornale
entrano solo le voci di siti con almeno due fatti verificati e un termine dell'IA nel titolo, fino a 40 a settimana.

**Credibilità (29 novembre, decisa con la redazione; `tools/sites.py fiducia`, in `sites.yml` dopo l'approvazione).**
L'approvazione dice che un sito è servito una volta, non chi c'è dietro: newruntime.com e Quanta valevano uguale.
Il controllo aggiunge a `registry/siti.json` un grado per sito, con i segnali che lo danno (`fiducia`):
- `piattaforma`: archivi di documenti di ogni tipo (arXiv, GitHub, DOI, Zenodo): conta l'autore, non il sito;
- `alta`: riconosciuto fuori da Ubik: dominio istituzionale (.gov, .edu, .ac.uk, europa.eu, università), una voce di
  Wikidata il cui sito ufficiale è quello, purché la voce sia una testata, un editore o un'istituzione (una borsa di
  criptovalute no; una sezione come science.orf.at prende la voce del dominio), o una fonte approvata negli elenchi di
  ottobre;
- `bassa`: un riscrittore (`registry/rewriters.json`) o, dalla scheda che il modello economico scrive dalla home e
  dalla pagina «chi siamo» (`prompts/site-credibility.txt`, con le prove copiate e ricontrollate), testi ripresi senza
  dirlo, testi scritti da modelli (anche se curati da una persona), aggregatori; un dominio gratuito o sospetto senza
  persone né dati legali;
- `media`: la scheda nomina un editore e persone o dati legali (chi ripubblica o traduce dichiarando la fonte resta
  `media`: si cita l'originale);
- `da verificare`: le pagine non dicono chi c'è dietro, o non si leggono.
Le pagine uguali a quelle di altri siti (impronta del testo) sono un segnale per la scheda, non una prova: il
comunicato di una procura coincide con i portali che lo riportano. Il grado è il `tier` del giornale: `alta` e `media`
«approved», `piattaforma` «cited», il resto «probation» (le fonti in prova non si confermano tra loro in una Matrice).
Un sito nuovo è «in osservazione» nell'anagrafe finché non è controllato. Nessuna esclusione: ogni sito resta raccolto
e cercabile; i siti `bassa` non entrano nella selezione settimanale del giornale. Si ricontrolla dopo 90 giorni (un
sito `da verificare` anche quando dà contributi nuovi); `fiducia_solo=REGEX` in `runs/sites.request` ricontrolla i
siti i cui segnali corrispondono. Primo passaggio, 29 novembre: 1.967 siti, 811 alta, 579 media, 441 da verificare,
118 bassa, 18 piattaforme; tre passate, circa 0,39 $. Taratura a mano sui 69 siti dell'ultimo giro del laboratorio:
circa nove su dieci d'accordo; corretti dopo la taratura ORF, Unisinos, newruntime.com. Restano errori noti: un
editore predatorio con voce Wikidata (SCIRP) risulta `alta`; i siti di aziende (kucoin.com) risultano `media`, con
l'interesse dichiarato nella scheda.
Le pagine buone di ogni nodo sono conservate in `corpus/targeted/NODO/pagine/` (`tools/archive_node.py`).

### 4.6 Autori e loro canali (`tools/authors.py`, `tools/author_channels.py`, ogni giorno)

Il giudice nomina per ogni contributo l'autore competente. I nomi si normalizzano una volta (persona, istituzione o
redazione); una persona con almeno 2 pagine con un fatto nuovo verificato, e 2 nodi o 3 pagine, entra «in prova»
(`registry/autori.json`); un controllo sull'attività rende «storico» chi non è più attivo (Lighthill). Per ogni autore
si cercano i canali: OpenAlex, la pagina personale, Bluesky, Mastodon, Substack (X e LinkedIn solo annotati). I casi
incerti (un omonimo) li rivede un modello come li rivedeva Claude (17 su 18 uguali alla prova); quelli che restano
incerti vanno a Claude, 8 alla volta (`reports/fonti/canali-da-rivedere.md`).

### 4.7 Telegram e Mastodon

**Telegram** (`registry/telegram-probation.json`, 12 canali fissi; `registry/telegram-canali.json`, approvati in
automatico): i canali inoltrati o citati da quelli seguiti, dalle pagine del corpus o dal giudice; esame se citati da
almeno 2 fonti, di cui una non di Stato né di propaganda; anteprima pubblica, 1.000 iscritti, 5 post; il modello dice
che cosa sono (istituzione, testata, giornalista, analista, OSINT, testimone, aggregatore, propaganda, spam) e se un
canale serve uno Stato (il paese da solo non basta). Spam e aggregatori fuori, il resto in prova con le etichette.
«Primario» solo se l'istituzione garantisce il canale (un sito governativo lo cita, o il suo sito rimanda al canale):
i suoi post sono documenti. Raccolta ogni 12 ore.

**Mastodon** (`tools/mastodon.py`, `registry/mastodon-istanze.json`, `registry/mastodon-canali.json`): gli account
delle istanze governative (social.bund.de, social.overheid.nl: 81 in prova, primari per costruzione), raccolti per RSS
ogni giorno; l'account Mastodon degli autori approvati; robots.txt e la scelta di chi chiede di non essere indicizzato.

### 4.8 Le voci dai social (opinioni, separate da resoconti e documenti)

Per ogni nodo attivo, a ogni aggiornamento (e nelle catene con `social_voices`): Bluesky (`tools/social_voices.py`: ricerche brevi dai termini e dalla catena; i
fili dello stesso autore ricomposti), Mastodon (`tools/mastodon_voices.py`: hashtag scelti dal modello su 12 istanze e
la ricerca a testo col nostro account), Telegram (`tools/telegram_voices.py`: solo canali di giornalisti, analisti,
OSINT e testimoni, con visualizzazioni e reazioni). Filtri in ordine: lunghezza, seguito (contro bot, spam e uscite
estemporanee), account (età, post, follower), giudice (aggiunge una posizione o una competenza che le fonti non
danno?). Chi non dichiara una competenza entra solo con qualcosa di verificabile e un seguito triplo; una voce non
ripete una posizione già tenuta; le testate tra le voci diventano fonti (strada `segnalati`); un secondo passaggio
cerca le parti non ancora sentite. Le voci si sommano di settimana in settimana (`reports/nodi/NODO/voci-social.json`)
e si vedono nell'esploratore con la loro rete.

### 4.9 La ricerca proprietaria (`tools/corpus_index.py`)

Un indice a testo pieno (SQLite FTS5) su tutto ciò che Ubik ha raccolto o archiviato: corpus delle Matrici, voci dei
feed dei siti, autori, Mastodon, Telegram, pagine citate e, dal 28 novembre, le pagine archiviate di tutti i nodi
(174.625 documenti, circa un minuto per costruirlo, ricostruito a ogni esecuzione). Nelle catene è la via `home`, in
ogni giro: le stesse ricerche dei motori, con una qualsiasi delle parole e i risultati ordinati per pertinenza,
escluse le pagine del nodo stesso. È la base dell'autonomia per tema (6.10).

## 5. Le Matrici della settimana

`ubik-corpus/tools/select_ai_week.py` sceglie gli articoli della finestra (solo fonti approvate), toglie i doppioni e
applica un prefiltro sui termini dei Topic. Poi `Ubik/ingestion/ubik_daily5.py` con DeepSeek V4.1 Flash: una nota per
articolo, il raggruppamento in Matrici e card, la conferma del codice (due articoli stanno insieme solo se date e parole
lo provano; servono due origini indipendenti e una fonte approvata o primaria), un secondo giro sulle card singole, i
testi. Le grandi storie restano nel sotto-topic dove sono principalmente a tema, con rimandi negli altri. In calendario
il lunedì alle 4:23 UTC sulla settimana chiusa (`daily.yml`); a mano da `runs/daily.request`. Costo: circa 0,7-1,3 $ a
settimana. Specifica: `docs/daily-spec.md`.

I passi del modello, in breve (dettaglio in `docs/daily-spec.md`):

1. **nota** per articolo: pertinenza, tipo, evento (attore, azione, oggetto, data), sintesi e citazione, sotto-topic;
2. **raggruppamento** per sotto-topic in Matrici e card, con il motivo di ogni card separata;
3. **conferma del codice**: due articoli stanno insieme solo se date e parole di attore o oggetto lo provano; servono
   almeno due origini indipendenti, e almeno un articolo da una fonte approvata o primaria (una Matrice fatta solo di
   fonti in prova si scioglie);
4. **secondo giro** sulle card singole e fusione delle Matrici gemelle; controllo delle card;
5. **filtro del sotto-topic** e **testi** (titolo neutro, essenza, testi delle card) solo dalle sintesi.

## 6. I nodi: l'acquisizione

### 6.1 La scheda del nodo

`reports/nodi/<nodo>/node.json` e `scout.json`: la domanda, le sotto-domande (3-5 rendono meglio di 8), le lingue della
stampa del campo, i termini, le ancore, le ricerche per le lacune. Un nodo nuovo nasce dalla sola domanda
(`bootstrap` in `runs/catena.request`, domanda in `runs/domande/NODO.txt`): il modello scrive sotto-domande, lingue,
termini e prime ricerche. Nella scheda compilata a mano (i primi nodi) ci sono anche le ricerche per GitHub e per la
letteratura, i DOI, la voce di Wikipedia, le date del caso (`dates`) e le fonti già note (`known`) per misurare.

### 6.2 La catena di ricerche (`tools/entity_rounds.py`, `catena.yml`)

A ogni giro un modello economico legge che cosa dicono le fonti trovate e scrive fino a `q=` ricerche nuove. Doveri
fissi: coprire tutta la storia della questione fase per fase; cercare il testo integrale dei documenti che il nodo ha
solo come riassunto; sentire ogni parte con le sue parole, comprese le istituzioni del settore e le reazioni nominate,
nelle lingue della stampa del campo; non ricercare invano due volte lo stesso documento; seguire le **persone chiave**
(`tools/node_people.py`: le persone citate da almeno 2 fonti o autrici di almeno 2, lette dalle pagine archiviate).
Il giro si chiude con il conteggio (`tally`): ci si ferma quando un giro porta meno di `min=` contributi nuovi. Dal 28
novembre le ricerche sono **adattive**: nella stessa esecuzione un giro ha il doppio delle ricerche che hanno portato un
contributo nuovo nel giro prima (almeno 8 e un terzo di `q=`, al più `q=`; `ricerche_fruttuose` in `catena.json`).
Dal 28 novembre (notte) le **quote per lingua** sono nel codice (`tools/node_languages.py`, `quotas`; `balance` in
`tools/entity_rounds.py`), perché tre giri del laboratorio avevano l'80% delle ricerche in inglese nonostante la regola
nel prompt. Un nodo dichiara in `scout.json` la sua **portata**: `geografica` (il valore di base: le lingue dei fatti e
delle parti, `languages`, più quelle dei domini delle ancore; inglese al massimo al 50%) o `trasversale` (un campo,
una tecnologia, una scienza: tutte le lingue principali, en zh es fr de ja ru pt it ar ko, più quelle dichiarate;
inglese al massimo al 40%). Le ricerche non inglesi si dividono tra le altre lingue, prima quelle cercate meno nei giri
precedenti (`ricerche_per_lingua` in ogni giro di `catena.json`): con poche ricerche le lingue si alternano. Il
pianificatore riceve le quote (`quote_lingue`); se una lingua resta sotto, una chiamata in più chiede solo quelle
(`lingue_mancanti`, meno di un centesimo); le ricerche inglesi oltre la quota lasciano il posto, e se mancano ricerche
nelle altre lingue l'inglese riempie il giro. Il laboratorio è `trasversale`.

### 6.3 Le vie dello scout (`tools/scout.py discover`)

| Via | Che cosa porta |
| --- | --- |
| `home` | La ricerca proprietaria (4.9), in ogni giro |
| `brave` (il nome è storico: sono i motori a pagamento) | Le ricerche della catena su Exa e, come complemento, Tavily (sotto) |
| `corpus`, `corpus-cited` | Gli articoli del corpus che citano le ancore e i link che citano |
| `fonti` | I link nei testi delle fonti del nodo |
| `riferimenti` | I documenti che le fonti descrivono come prova (`tools/node_refs.py`, 6.6) |
| `snowball` | Apre i 40 candidati migliori e le ancore e raccoglie i link che citano (solo nel corpo del testo; per le ancore anche le altre pagine dello stesso archivio); un link citato da due pagine è forte |
| `atti`, `istituzioni` | Numeri di causa risolti su EUR-Lex; documenti di banche centrali, FMI, BIS, OCSE, uffici statistici, SEC EDGAR |
| `telegram`, `bluesky`, `hn`, `github` | Le ricerche del nodo nei canali approvati, nei post, su Hacker News, nei repository |
| `openalex`, `s2`, `wikipedia` | Letteratura; i riferimenti di Wikipedia (spenti nei banchi di prova contro Wikipedia) |
| `segnalati`, `chat` | Gli articoli postati dalle testate tra le voci; le pagine proposte da Claude in chat |
| Antenne | I link condivisi da voci e antenne (valgono per la copertura più che per i nodi) |
| Corpus (feed) | Anche le voci dei feed dei siti, degli autori e di Mastodon (dal 13 novembre) |
| `web` | Spento: Bing vieta l'uso automatico |

**Motori** (dal 28 novembre, `_complement` in `tools/scout.py`): un motore per ricerca, il secondo come complemento.
Exa cerca per primo; Tavily solo quando dei 20 risultati di Exa al massimo 8 sono pagine nuove per il nodo
(`SEARCH_COMPLEMENT_MAX`; `SEARCH_ROUTING=entrambi` torna ai due motori). Negli aggiornamenti quotidiani Exa non ha
finestra temporale e porta pagine vecchie, così entra Tavily, che la finestra ce l'ha (`SEARCH_SINCE`). Se un motore è
senza credito, si passa all'altro e il bilancio dà l'allarme.

### 6.4 Filtro e giudizio

**Primo livello, il filtro per codice** (`tools/rank_candidates.py`). Senza aprire le pagine, da indirizzo, titolo, menzioni e voci: nomina il caso (frasi, coppie di parole come «fair use»,
parole distintive, traslitterazioni, plurali), è uno studio, un documento ufficiale, un repository; la data del caso
nell'indirizzo; trovato cercando il caso (Bluesky, Hacker News, casa, e dal 28 novembre i motori) con un titolo. Toglie piattaforme e post social,
pagine di servizio, titoli da motore di ricerca. Ogni segnale ha un peso visibile nella classifica
(`reports/scout/<nodo>/rank.json`). Tiene circa un terzo dei candidati. Costo zero.
Lo scarto eccessivo dei risultati dei motori (28 novembre): i risultati di Exa e Tavily alle ricerche della catena non
avevano il segno «trovato cercando il caso», e passavano solo se titolo o indirizzo contenevano i termini di partenza
del nodo (frasi generiche come «AI mathematics 2026 OpenAI proof Erdős problems»), mentre le ricerche della catena
vanno su nomi e documenti precisi. Rifatta la prova sui 693 contributi del laboratorio come se li avessero trovati
solo i motori: 102 sarebbero stati scartati (il postmortem di de Moura, «FLT: Anthropic has beaten me to it» di
Buzzard, lo Stacks Project, il resoconto del Riemann-Projekt). Ora contano come trovati cercando il caso; restano le
esclusioni di piattaforme, post, pagine di servizio e home, e ogni pagina che passa è letta dal giudice. Sui nodi di
prova (fair use, weight space, Maidan) la classifica e le scelte della redazione non cambiano.
**I segnali comuni e le corsie** (30 novembre, redazione; `tools/signals.py`, comune ai nodi e al giornale). L'articolo
di Nature sull'ipotesi di Riemann, collegato da due fonti del nodo, era 164° su 1.588 e non è mai stato aperto: i
segnali sopra leggono solo indirizzo e titolo, così Nature, il Guardian e un blog pesavano allo stesso modo. Ora la
classifica legge, senza aprire la pagina:
- **la credibilità** di chi sta dietro il sito (`tools/sites.py grades`): il grado del registro dei siti, e fuori dal
  registro i segnali che non chiedono un modello (dominio istituzionale, elenchi di ottobre, piattaforme, riscrittori,
  una voce di Wikidata come testata o istituzione, conservata in `registry/testate.json` per 90 giorni): alta +1,5,
  media +0,5, bassa -1,5;
- **la diffusione**, i condivisori di un link contati una volta: le fonti del nodo che lo collegano o lo citano come
  prova, pesate per il loro grado (alta 1, media 0,6, le altre 0,3: un link da Nature conta più di uno da un blog); le
  fonti del corpus di Ubik che lo collegano (feed dei siti e degli autori, account Mastodon seguiti, Telegram); gli
  account Bluesky che l'hanno postato (visti dalla scoperta, e cercati per link con l'account di Ubik); i punti di
  Hacker News; le tendenze dei link di Mastodon (l'istanza di Ubik e quattro grandi istanze, un'interrogazione
  ciascuna). I conteggi in rete stanno in `registry/condivisioni.json` per 7 giorni, al più 100 link chiesti per giro
  (`SHARES_MAX`). Peso da 0 a 3 («circola: N condivisori»). Una pagina collegata da più fonti del nodo pesa anche di
  più nel segnale «linkato dalle fonti del nodo» (+0,5 per ogni fonte oltre la prima, fino a +1,5).
- **le corsie**, tre classifiche separate, ciascuna con la sua quota delle pagine che il giudice apre (decise con la
  redazione: 45, 30, 25; un nodo controverso o di nicchia può alzare gli outsider con `"corsie"` in `scout.json`):
  **autorevoli** (sito di grado alta o documento primario: studio, documento ufficiale, documento citato come prova
  dalle fonti del nodo), in ordine di punteggio; **diffuse** (almeno due condivisori, o 30 punti su Hacker News, o fonti
  del nodo che pesano 1,5), in ordine di diffusione; **outsider** (tutto ciò che non è autorevole: siti mai visti o
  senza grado, piccoli blog, voci emergenti), in ordine di punteggio. Una pagina autorevole e condivisa sta in due
  classifiche, e la prende la prima corsia che la raggiunge; i posti che una corsia non riempie passano alle altre in
  proporzione alle quote. «In attesa» non è una corsia: una pagina scoperta a fine giro compete nella sua corsia al
  giro dopo (la quota di un quarto per le pagine in attesa, aggiunta la mattina del 30, è tolta).
Misura sul nodo della matematica, senza rete: 1.488 pagine tenute, 1.047 autorevoli, 231 con almeno due condivisori,
441 outsider; su `k=220` il giudice ne aprirebbe 99, 66, 55, su `k=80` 36, 24, 20. Con i segnali in rete
(`runs/segnali.request`, `.github/workflows/segnali.yml`, nessun modello, 5 minuti; `reports/scout/NODO/corsie.json`):
221 siti cercati in Wikidata, 48 riconosciuti come testate o istituzioni; dei 144 link chiesti, 76 condivisi su
Bluesky (fino a 88 account per l'annuncio di OpenAI su Navier-Stokes) e 43 su Hacker News; nessuno tra i link di
tendenza di Mastodon, che seguono l'attualità generale e servono poco a un nodo di nicchia (gli account Mastodon seguiti
contano attraverso il corpus). Corsie: 1.094 autorevoli, 273 diffuse, 394 outsider; l'articolo di Nature sale al 48°
posto. In testa alle diffuse il post di Buzzard sui controesempi (62 condivisori), il resoconto di Retraction Watch
sui preprint ritirati da OpenAI (25), il New York Times dell'8 settembre (50). Nel giornale
gli stessi segnali si scrivono su ogni notizia della settimana (`segnali` in `select_ai_week`); la selezione non li usa
ancora: lì la diffusione conterà anche le testate che riprendono la stessa storia, e gli outsider potranno avere una
quota della prima pagina (da decidere con la redazione).

**Secondo livello, il giudizio** (`tools/judge_candidates.py`, `prompts/judge-node.txt`). Gira nello stesso giro dello scout, così
vede anche le pagine trovate solo dai motori (che non si conservano). Per i primi `k=` della classifica apre la pagina, ne prende le prime 1.400 parole e chiede a DeepSeek V4.1 Flash (circa 0,0003 $ a pagina): è pertinente? che tipo di pagina? è
derivata da un'altra? porta prove proprie, qualcosa di nuovo per le catene del nodo, argomenti contro, fonti primarie, un
autore competente? Ogni «sì» deve citare una frase che il codice ritrova nel testo. Il codice calcola il punteggio (prove
proprie 2,5, novità 2, argomenti contro 1, autore 1, fonti primarie 0,5, più il peso del tipo, con analisi e opinioni
competenti a 0,8 come i resoconti dal 27 novembre; una pagina derivata perde 2,5). Le copie dello stesso documento e
le riprese di una stessa voce si riconoscono (fasce «copia» e «ripresa»).

Quattro fasce: **contributo** (punteggio da 5), **copertura** (pertinente, da 3 a 5: non serve al nodo, serve alle
Matrici e alle card), **scarto**, e dal 30 novembre **da leggere**: le pagine che il sito ha rifiutato al programma
(pagamento, blocco dei programmi, robots.txt, riserva TDM: 402, 403, 406, 451). Prima finivano tra gli scarti senza che
nessuno se ne accorgesse: sul nodo della matematica erano 163, tra cui il Guardian, il New York Times, Le Monde, El País,
Euronews e Nature. Non sono un compito per la redazione (dietro un pagamento sarebbero illeggibili anche per lei):
restano elencate, le più credibili prima (`python tools/judge_candidates.py da_leggere NODO`,
`reports/scout/NODO/da-leggere.json`), e quelle in alto nella classifica (nel quarto migliore delle pagine aperte nel
giro, al più 10; mai quelle dei soli motori), se il giudice dal solo titolo le trova pertinenti (circa 0,0003 $ a
titolo), danno una ricerca del loro titolo al giro di catena successivo (`ricerche-rifiutate.json`, dopo le lacune dei
moduli, al più un sesto delle ricerche), per trovare la notizia in fonti leggibili. Il solo fatto di essere rifiutata
non basta, e nemmeno la classifica: nel giro di prova del 30 novembre tre ricerche su quattro inseguivano pagine fuori
tema (il lavoro dei giovani laureati a Montréal, le mappe britanniche, PISA), perché le parole del caso di un nodo
trasversale sono larghe. Una pagina nota solo per impronta (un risultato dei motori scartato) che una via di Ubik
ritrova (le fonti del nodo la collegano, una proposta in chat) si riapre una volta e si conserva con il suo indirizzo:
l'articolo di Nature sull'ipotesi di Riemann era stato aperto come risultato di un motore, rifiutato (406) e ridotto a
un'impronta, così sembrava mai aperto. Nulla aggira il rifiuto. Le pagine con un errore passeggero
(429, 502, 503, 504) si riprovano al giro successivo.

Senza `tutti` nella richiesta, le pagine dei motori corrono nelle corsie come le altre, e quelle che non entrano si
perdono (i risultati non si conservano): negli scout del 30 novembre su Navier-Stokes, senza `tutti`, se ne sono aperte
80 su circa 350. Per le ricerche sulle lacune si mette sempre `tutti`.

**Copie contate, non scartate; il budget come unico limite** (30 novembre, redazione). Nel giornale la ripetizione ha
valore (misura il peso di una notizia e moltiplica le fonti della sintesi), e in parte anche nei nodi: le copie si
contano. Prima di aprire, la classifica raggruppa le copie probabili di una pagina (lo stesso DOI o numero arXiv a un
altro indirizzo, o lo stesso titolo di almeno sei parole su un altro sito: un pezzo d'agenzia, un articolo
ripubblicato): si apre la meglio classificata, le altre ne alzano la diffusione («ripreso da N siti», +0,5 ciascuna fino
a +1,5) e restano in classifica senza corsia; se il sito rifiuta la migliore, nello stesso giro si apre la sua copia
successiva. Sul nodo della matematica 30 copie probabili, quasi tutte giuste (lo stesso articolo su arXiv e alphaXiv, le
dichiarazioni ripubblicate, Le Monde ripreso da un altro sito); qualche titolo uguale unisce documenti diversi ma
vicinissimi (la conferenza di Tao e il suo articolo). Prima si riconoscevano solo dopo averle aperte e pagate (123 su
circa 2.050, il 6%). Nel giornale nessun raggruppamento prima di aprire: le Matrici le contano già. Il giudice apre
tutte le pagine tenute dal codice (`k=` alto nella richiesta) finché il budget basta (circa 0,0005 $ di modello a pagina
più i minuti di GitHub: mille pagine circa 0,60 $); quando non basta, prima le pagine dei motori, che non possono
aspettare, e il resto lo scelgono le corsie. Sul nodo della matematica il giudice aveva già aperto 1.432 delle 1.488
pagine tenute: il filtro vero è il primo livello.

**Il giro di prova delle nuove regole** (catena del 30 novembre, sera, su `ia-matematica`, `k=2000`, budget 1 $, con
`tutti`). Il giudice ha scelto 473 pagine (tutte quelle nuove tenute dal codice: il budget bastava, le corsie non hanno
dovuto tagliare), ne ha giudicate 381, 75 buone (52 trovate solo dai motori); 32 copie probabili contate e non aperte;
nessuna copia aperta al posto di una pagina rifiutata (nessuna rifiutata aveva copie). I tre pezzi di Nature proposti in
chat: la notizia su Navier-Stokes e l'editoriale sull'attribuzione rifiutati (406), l'articolo su Riemann saltato come già
visto (sopra). Tra le pagine nuove il documento di OpenAI sull'esplosione per le equazioni di Eulero. Costo: modelli
0,12 $ (giudice 0,08, riferimenti 0,03), Exa 29 ricerche (circa 0,20), Tavily 7 crediti, 37 minuti di GitHub (circa
0,30): circa 0,65 $.

**I link delle pagine archiviate** (30 novembre). L'archivio conservava il testo di una pagina, non i suoi link; lo
scheletro dei moduli (7.2) li legge per sapere chi collega chi. Ora il giudice tiene i link del corpo del testo delle
pagine da archiviare e l'archivio li scrive (`outbound_links`); per le pagine archiviate prima, `tools/archive_links.py`
le scarica una volta (robots.txt e riserva TDM rispettati, nessun modello; `runs/segnali.request` con `collegamenti`):
sul nodo della matematica 746 pagine su 1.125 hanno link, 378 nessuno (PDF, pagine senza link nel testo).

**Setaccio**: i link citati dalle pagine «contributo» (solo nel corpo del testo) diventano i candidati del giro
successivo, in ordine di quante pagine buone li citano, fino a 250 per giro. Si ferma quando un giro non trova nulla. Nelle catene il giudizio fa un giro solo (`rounds=1`):
il setaccio lo fanno le vie `fonti` e `snowball` del giro di catena successivo.

Risultato in `reports/scout/<nodo>/judge.json` (con le vie che hanno trovato ogni pagina); i testi delle pagine buone
si archiviano (6.5). Nelle catene il giudizio legge solo le pagine nuove (`only_new`).

Con **`tutti`** nella richiesta (dal 28 novembre) ogni pagina restituita dai motori si apre e si giudica durante
l'esecuzione, oltre ai `k=` migliori delle altre vie, e le pagine pertinenti ma sotto la fascia contributo si archiviano
comunque per il tema (`JUDGE_ALL_ENGINES`, `ARCHIVE_PERTINENT`). Prima, del laboratorio, si erano giudicate 572 pagine
sulle 5.474 restituite dai motori.

### 6.5 L'archivio

`tools/archive_node.py`: le pagine contributo e copertura (e, con `tutti`, le pertinenti) con il loro testo, in
`corpus/targeted/NODO/pagine/<sha256 dell'indirizzo canonico, 16 caratteri>.json`, dopo ogni giro.

### 6.6 I documenti citati (`tools/node_refs.py`, `tools/ref_scout.py`)

Le fonti del nodo descrivono documenti come prova (studi, sentenze, rapporti, leggi): si leggono, si cercano (link nel
testo, OpenAlex, arXiv, CourtListener, ricerca web con Exa o Tavily, `refweb=`), si confermano e passano al giudice; i
non trovati vanno al pianificatore. Due budget separati (lettura `refs=`, ricerca `find=`); i documenti decisivi per
primi. Su Nord Stream è il passo che ha reso di più.

### 6.7 Il bilancio (`tools/chain_audit.py`)

Ogni catena e ogni aggiornamento finiscono con `reports/nodi/NODO/bilancio.json` e avvisi nel workflow: saturazione,
lingue (allarme se più del 70% in una lingua), documenti citati mai cercati, vie ferme o in errore, motori senza
credito, ricerche per motore, persone chiave, e l'**autonomia** (6.10). Nato il 27 novembre, quando si è scoperto che
metà dell'architettura di Nord Stream non girava senza che nessuno se ne accorgesse.

### 6.8 L'aggiornamento dei nodi (`settimana.yml`, `tools/weekly.py`, `registry/nodi-attivi.json`)

- **Ogni giorno alle 5:17 UTC** i nodi in `quotidiani` (oggi `ia-matematica`): un giro con le impostazioni di
  `quotidiano` (20 ricerche, finestra di 2 giorni, tetto di 1 $ al giorno), persone chiave, archivio, bilancio.
- **Il sabato** i nodi in `nodi` (fair use, data center, uso dei contenuti, Nord Stream): la catena in modalità
  settimanale (prima ciò che è successo dall'ultimo giro), le voci, l'archivio, i documenti citati, poi le novità nella
  bozza (`tools/light_node.py update`), le decisioni automatiche (`tools/auto_decide.py`, le dubbie a Claude in
  `da-decidere.json`) e l'integrazione nel testo (`tools/integrate.py`). Prima di partire il massimo possibile si
  confronta con il tetto (4 $); poi siti, autori, canali.
- Il calendario è acceso (`automatico: true`, dal 15 novembre). A mano: `runs/settimana.request` (`quotidiano` per i
  nodi quotidiani).

### 6.9 Le misure contro Wikipedia (`tools/wiki_bench.py`, `runs/week-refs.request`)

Le affermazioni di una o più voci di Wikipedia (`wikiq=en:Titolo|en:Altro`), fissate una volta (`fisse=`) per misurare
sempre sulle stesse, cercate nei documenti del nodo con le parole nelle lingue del nodo; e i riferimenti in comune.
Wikipedia resta esclusa dalle vie nei banchi di prova.

### 6.10 L'autonomia per tema

Decisione della redazione del 28 novembre. Un tema (`registry/temi.json`: nodi e registri delle Matrici su uno stesso
soggetto) si acquisisce con le API finché portano fonti nuove, aprendo tutti i risultati e archiviando tutto ciò che è
pertinente. A ogni giro si conta quanti contributi nuovi hanno trovato solo le API e quanti anche la ricerca
proprietaria (`vie_contributi` in `catena.json`; `autonomia` nel bilancio; `quota_solo_api`). Il tema è **autonomo**
quando la quota resta sotto il 10% per tre giri di fila (soglia confermata dalla redazione); da allora le API servono
solo di tanto in tanto per scovare fonti nuove, e se la quota risale il tema torna in acquisizione. Si fa nel tempo,
man mano che nascono i nodi di quel tema, non con giri a vuoto. Avvertenza dal laboratorio: dopo undici giri la
maggior parte dei contributi nuovi veniva ancora da siti mai visti, quasi tutti con un solo contributo.

Temi provvisori (proposta di Claude, in uso finché la redazione non li ridefinisce): matematica, intelligenza
artificiale, economia dell'IA, regolazione e diritto dell'IA, energia e territorio, scienza, Europa orientale e
sicurezza. 374 fonti seguite non hanno ancora un tema.

### 6.11 Gli strumenti della forma precedente (catene di anelli e bozza a punti), ancora nel codice

**Proposte** (`tools/propose_links.py`, `prompts/propose-link.txt`): per i contributi, DeepSeek propone l'anello nel formato del nodo (catena, che cosa afferma, relazione, citazione); il
codice controlla che la citazione sia nel testo e la regola per la stampa. Le proposte vanno in
`reports/nodi/<nodo>/proposte.json`; il nodo non si tocca.

**Raccolta e costruzione**: le pagine scelte vanno in `reports/scout/<nodo>/pick.json`; `scout.py fetch` le raccoglie nel corpus privato
(`corpus/targeted/<nodo>/`). Claude, in conversazione, legge i testi, decide gli anelli, scrive sintesi e relazioni,
verifica sui documenti primari (le sentenze, i paper) e aggiorna `reports/nodi/<nodo>/node.json`. `tools/build_model.py`
costruisce il modello che l'esploratore mostra, con la regola delle citazioni. Le segnalazioni della redazione entrano come
`segnalazione` in `corpus/targeted/<nodo>/`.

La bozza a punti dei nodi d'attualità (`tools/light_node.py`, `runs/light.request`), le decisioni automatiche
(`tools/auto_decide.py`) e l'integrazione nel testo (`tools/integrate.py`) girano ancora nell'aggiornamento del sabato
(6.8) e producono l'esploratore (`tools/build_model.py`, `ingestion/ubik_explorer.py`).

## 7. I nodi: la scrittura

### 7.1 Dalla pipeline (`tools/node_modules.py`)

`moduli=NODO` in `runs/judge.request`: i nuclei (le sotto-domande con le fonti), le cifre con il loro contesto
(`tools/node_estimates.py`, `tools/figures.py`), le lacune (`tools/node_gaps.py`, Opus), la scrittura dei moduli
(Sonnet o Opus), i controlli `check()` (ogni numero nelle fonti citate dalla frase) e `chosen_box()` (il riquadro di
confronto solo tra cifre che misurano la stessa cosa). È la strada per i nodi che la redazione non segue; costa di più.

### 7.2 In chat (la strada principale per ora)

Esempio completo: `ubik-corpus/reports/nodi/ia-matematica/chat/`.
1. La pipeline cerca fino al pieno (catene, documenti citati, persone, voci).
2. Claude legge in chat le pagine archiviate che servono (`t.py head PREFISSO`, `t.py grep`; i prefissi sono i primi
   caratteri dello sha256 dell'indirizzo canonico).
3. Scrive i moduli in `moduli2.py`: le fonti si citano per chiave tra parentesi quadre, `[chiave]`; per ogni chiave i
   passaggi copiati dalla pagina; le voci social con `{"v": nome, "t": citazione}`, ritrovate per nome e testo in
   `voci-social.json`.
4. `build2.py` numera le fonti nell'ordine di citazione, ritrova ogni passaggio e citazione parola per parola, esegue
   `check()`, prepara le card a latere (gli altri contributi del nodo, una card ciascuno, ordinati per il punteggio del
   giudizio, senza le copie delle fonti citate) e scrive `nodo2.json`. Si pubblica solo con zero problemi.
   **Il margine con la pipeline delle Matrici (29 novembre, decisione della redazione: un solo modello per il feed e
   per i nodi).** Le 622 card del laboratorio, tutte con punteggio tra 5 e 10, mescolavano la stessa notizia ripetuta
   da decine di testate e pagine marginali. Ora `tools/node_margin.py` (workflow `node-margin.yml`, `runs/margine.request`)
   passa i contributi alla stessa pipeline del giornale, `ingestion/ubik_daily5`, con i moduli come sottotemi
   (`reports/nodi/NODO/margine/config.json`: il tema, un perimetro in inglese per modulo, la regola di assegnazione, le
   parole comuni a tutto il nodo che non provano lo stesso evento, come Lean e OpenAI; senza il file il giornale non
   cambia, impronta del prompt compresa). `prepare` mette tra i pezzi anche le pagine citate nel testo, con il tier dal
   grado del sito; la pipeline scrive le note, accorpa le fonti sullo stesso fatto, una card per fatto distinto;
   `levels` divide ogni modulo in tre livelli: **in evidenza** (al più 8: gruppi senza pagine citate e card sul modulo,
   prima il punteggio del giudizio più il grado, al più due per sito e tre per tipo; sono anche la lista di lettura di
   Claude per il testo), **per tema** (gli altri gruppi; quelli che contengono una pagina citata sono già coperti dal
   testo), **altri** (al più 12 card), più **riserva** e **archivio** (siti `bassa`, copie delle pagine citate, pagine
   solo in parte sul modulo): non mostrati, conservati, contati nella pagina. **Stessa forma del giornale** (29
   novembre, redazione: sono le vere Matrici, potenzialmente visibili nel feed): la pagina del nodo le disegna con i
   componenti del giornale, `matrice_html`, `single_html` e `component_css` in `ingestion/ubik_daily3.py` (le pagine
   del giornale restano identiche byte per byte, provato su due sottotemi del 16 novembre); la card della fonte mostra
   il grado del sito e se il testo la cita, quando il pezzo li porta. Una Matrice riunisce più fonti sullo stesso
   fatto; una fonte sola è una card, come nelle «Altre notizie» del giornale (redazione, 29 novembre: le fonti singole
   restano card, non diventano Matrici). Il formato della Matrice è quello dell'Esploratore, la vista attuale del
   giornale: in ogni card una sola sintesi e sotto l'elenco delle fonti (testata, data, lingua, titolo originale,
   grado); la sintesi e la citazione di ogni fonte solo aprendo «Sintesi e citazione di ogni fonte». Vale per il
   giornale e per i nodi, perché il componente è lo stesso.
   **Testo o margine (29 novembre, criteri concordati con la redazione; `tools/node_margin.py compare`,
   `prompts/node-margin-compare.txt`, `margine/proposte.json`).** Una Matrice o una fonte entra nel testo di un modulo
   solo se: (1) aggiunge ciò che il testo non ha e la domanda del modulo richiede (un fatto, una posizione o una voce,
   soprattutto contraria, un documento primario, una misura); se il testo ha già il fatto, conta solo che citi la fonte
   migliore; (2) viene da una fonte credibile (grado alto o medio, o un archivio aperto con autore competente; una
   fonte di grado basso solo se è l'oggetto della notizia); (3) si può verificare parola per parola. Peso: un fatto
   riportato da più testate indipendenti merita il testo; una fonte singola solo se primaria, esperta o contraria. Il
   resto sta a margine. Il modello economico confronta ogni candidato in evidenza con il testo del modulo (una chiamata
   per modulo; la frase del testo e il passo del candidato sono ricopiati e ritrovati dal codice); il codice applica i
   criteri e propone `testo`, `coperto` o `margine`; Claude legge per intero le fonti proposte per il testo e le scrive
   con la regola di fedeltà; la redazione può sempre spostare una Matrice o una fonte con `margine/redazione.json`
   (`{"testo": [...], "margine": [...]}`), che vince sulle proposte. In `runs/margine.request`: `confronta` (dopo note
   e accorpamenti) o `solo_confronto` (senza rifarli); `confronta_tutti` confronta ogni fonte del margine, non solo
   quelle in evidenza, a blocchi di venti, tenendo le risposte già date (`confronta_ricalcola` le rifà). Al più tre
   proposte per il testo per modulo (prima le contrarie, poi i fatti riportati da più testate credibili, poi i
   documenti primari, poi gli esperti); le altre restano `candidata`.
   **Annotazioni e pesi (29 novembre, redazione: «tutte le fonti acquisite vengano annotate affinché sia possibile
   modificare i pesi a posteriori»).** Ogni fonte del margine porta in `margine/margine.json` (`pezzi`) tutte le sue
   annotazioni: punteggio e criteri del giudice (prove proprie, novità per il nodo, argomenta contro, fonti primarie,
   autore competente), tipo secondo il giudice e secondo la nota, se è derivata, grado del sito, lingua, temi del
   modulo, citazione verificata, modulo di appartenenza, esito del confronto con il testo; `margine/annotazioni.json`
   tiene per fonte l'esito del confronto (aggiunge, nel testo, non pertinente, citata nel testo) e la proposta. I pesi
   stanno nel `config.json` del nodo, alla voce `pesi` (giudice, grado, sul modulo, testate, esito del confronto,
   criteri del giudice; i valori di partenza in `DEFAULT_WEIGHTS` di `tools/node_margin.py`, con l'esito e i criteri a
   zero): cambiarli e rifare `levels` riordina il margine senza chiamare modelli. Prima passata sul laboratorio: 717
   fonti annotate su 784 (le restanti, che non comparivano in nessun modulo, nella seconda), 0,024 $.
   **Le fonti proposte, lette e scritte (29 novembre, sera).** Delle 19 proposte 18 sono entrate nel testo dei moduli
   (Epoch AI, lo studio con Gemini e il problema 707 in «Che cosa è successo»; il repository di DeepMind in «Il caso
   Riemann»; il controllo dei banchi di prova Lean, le note sui file Lean di DeepMind e First Proof in «Le
   dimostrazioni reggono?»; Wolfram, Seewoo Lee e Tao all'Observer in «Capire o dimostrare?»; Meng, l'AHM sui dottorati
   e il summit di Harvard in «Chi forma i matematici»; i due documenti di OpenAI in «Chi decide le regole»; gli esperti
   di formalizzazione, la lettera di Gualtieri e la tavola rotonda dell'ICM in «Evoluzione o regressione?»); una resta
   a margine. `margine/lette.json` dice dove è entrata ciascuna e perché quella no; una fonte letta e lasciata fuori
   non torna tra le proposte. Dopo la riscrittura il margine si è ricalcolato (784 fonti, tutte annotate; 0,0075 $ la
   seconda passata) e il confronto propone un nuovo gruppo di 10 fonti per il testo: è il lavoro della prossima
   revisione, a ogni giro le Matrici in evidenza si rinnovano.
   **Il testo come reportage (prova del 29 novembre, sera; redazione).** Il testo dei moduli era diventato una rassegna
   di dichiarazioni. L'obiettivo è un prodotto più divulgativo, come il reportage di un giornale serio (narrazione,
   argomenti, fatti, voci, prospettive), senza perdere il legame vincolante con le fonti. Tre specie di frase, ciascuna
   con la sua regola controllata dal codice (`reports/nodi/ia-matematica/chat/reportage.py`): **fonte** (una o più
   note; fatti della vicenda, numeri, attribuzioni, ma anche il contesto più ampio che le fonti danno oltre a ciò che
   il modulo riportava, sempre con i passi ricopiati e i numeri ritrovati nei passi); **sfondo** (segnata `{sf}`:
   conoscenza comune che il modello porta da sé, verificabile con una ricerca veloce; non nomina i protagonisti, non
   attribuisce; il modello economico la verifica, `tools/node_margin.py background`, `prompts/node-background.txt`,
   `sfondo` in `runs/margine.request`); **autore** (nessun segno: attacco, passaggi, domande, sintesi; niente cifre,
   citazioni, attribuzioni, nomi assenti dalle frasi con nota). La provenienza di ogni frase è tracciata
   (`chat/traccia-<modulo>.json`: specie, fonti, passi più vicini, controlli, verifica dello sfondo, conteggi in
   parole) e la pagina di prova ha l'interruttore «Mostra la provenienza». Prova su «La disputa su Navier-Stokes»
   (`reportage_ns.py`, `reports/nodi/ia-matematica/reportage-navier-stokes.html`): 49 frasi, 45% attribuzioni dalle
   fonti, 42% contesto dalle fonti, 6% sfondo del modello, 8% voce dell'autore; zero problemi.
   **Plagio e citazione: la regola in vigore (decisa con la redazione il 30 novembre, `reportage.py`).** Ciò che viene
   da una fonte si riscrive sempre con parole e struttura proprie e resta attribuito: la nota su ogni frase, e
   l'attribuzione anche nel testo («secondo Scientific American») quando l'informazione è propria di quella sola fonte
   (una sua scoperta, un'analisi, un'intervista). Il confine etico ha due lati: il merito (chi ha trovato
   un'informazione va riconosciuto: non si riscrive per rendere irriconoscibile la provenienza) e la sostituzione (non
   si prende tanto da rendere inutile leggere l'originale); i tetti sono una scelta di misura sul secondo. Tetti
   assoluti per fonte, perché una quota cresce con il modulo (in un modulo lungo un quarto è un articolo intero):
   - parole del modulo che poggiano su una fonte: al più 80 per una fonte secondaria (stampa, analisi, opinione: chi
     racconta la vicenda), 150 per una primaria (le parti, i documenti, gli studi, le istituzioni: chi la fa); una
     frase sostenuta da più fonti indipendenti si divide tra loro, ed è il premio per chi trova conferme;
   - citazioni dirette: una per fonte secondaria, due per una primaria, di al più 30 parole ciascuna;
   - in pubblico, per fonte, al più due passi e 40 parole, voci in evidenza comprese (l'«estratto molto breve»
     dell'art. 43-bis della legge sul diritto d'autore: non deve dispensare dal leggere l'originale); i passi completi
     restano nel registro interno, nel repository privato;
   - un passo che nomina un'altra fonte del modulo la riprende e non la alleggerisce: il codice lo segnala e il fatto si
     cita dall'originale; una fonte letta in una copia si nomina senza collegare la copia (`"url": ""` nella scheda);
   - la voce propria del modello, autore e sfondo, fino a un quarto delle parole del modulo (`MODEL_MAX`); lo sfondo
     viene solo da ciò che il modello sa senza cercare (fino a giugno 2026), verificato dal modello economico: ciò che
     arriva da una ricerca è una fonte e si cita.
   Quando una fonte è piena si cercano altre fonti sugli stessi fatti, prima tra quelle già acquisite dal nodo e poi con
   la catena (`da_cercare` nella traccia), e ciò che resta oltre il tetto si accorcia. Nessuna eccezione per le fonti
   insostituibili (discussa e scartata il 30 novembre: chiamerebbe in causa la redazione senza un criterio che la
   giustifichi), e nessuna specie di frase «sintesi» a parte (la divisione tra più fonti basta).
   Come ci si è arrivati, sul modulo Navier-Stokes: la prima versione poggiava per un terzo su Scientific American e ne
   mostrava più di metà parola per parola; con un tetto in quote (un quarto del modulo, 29 novembre) scendeva al 16%;
   con i tetti fissi a 60 parole (30 novembre, mattina) aveva cinque fonti oltre il tetto e 391 parole di troppo su
   1.396. Le fonti già acquisite (NPR, ABC, Der Standard, il comunicato e le regole del Clay Institute, la versione dei
   contatti nel resoconto di OpenAI) hanno ridotto l'eccesso a 129 parole e corretto due errori (il Clay Institute
   «tace», mentre l'11 settembre aveva pubblicato un comunicato; la versione di OpenAI «manca», mentre stava nel suo
   resoconto). La catena sulle lacune rimaste (8 ricerche scritte da Claude in `scout.json`, via dei motori; il primo
   tentativo sulla via «web», cioè Bing, non ha portato nulla; circa 0,4 $) ha portato RTVE con Córdoba, COPE con
   Martínez-Zoroa, l'Unione Matematica Italiana, la versione di Bubeck al New York Times (letta in una copia di
   dnyuz.com, approvata in automatico lo stesso giorno: da segnare come copia) e l'annuncio di Cao-Labora e Chen, un
   risultato costruito sulla dimostrazione di OpenAI. Il resto è stato accorciato. Con la regola in vigore (quarta
   versione, 30 novembre, pomeriggio) tornano le due cose che solo Scientific American riporta (il giudizio di
   Cao-Labora sull'approccio, OpenAI che all'annuncio non capiva la dimostrazione del suo modello) e lo sfondo spiega
   di più (l'esplosione, che cosa garantisce un controllo in Lean; il modello economico ha giudicato dubbie altre due
   frasi di sfondo, che cos'è una singolarità e il ruolo della forza esterna: la prima ora poggia su NPR e sull'Unione
   Matematica Italiana, la seconda è tolta). Risultato: 63 frasi, 1.540 parole, 23 fonti (erano 14), nessuna oltre il
   tetto; voce propria del modello 19% (autore 12%, sfondo 8%), tutto lo sfondo giudicato verificabile; zero problemi. Restano da cercare un'analisi del metodo indipendente da Scientific American, la conferma di
   Fefferman che RTVE riporta, il New York Times nell'originale.
   **Il formato del modulo (prototipo del 30 novembre, sera; `chat/modulo.py`, `modulo-navier-stokes.html`).** Tre viste
   parallele con un tasto ciascuna:
   - **Breve**: circa 200 parole, scritta da capo e non tagliata dall'approfondita (`BREVE` in `reportage_ns.py`): i
     fatti essenziali, il punto conteso con le sue parti, il giudizio più importante; stesse note, stessi tetti, stessi
     controlli (`reportage.check(R.BREVE)`). Prende il posto della frase di sintesi in apertura del modulo precedente.
   - **Approfondita**: il reportage.
   - **Scheletro**: il feed del modulo (1° dicembre, redazione: i nodi sono nati come un feed di fonti su un tema, e
     quell'impronta resta). Un'unica lista di tutte le fonti del modulo, citate nel testo e no (`chat/scheletro.py`: le
     citate, le fonti del margine che il giudice ha dato «sì» per il tema tolte la credibilità bassa e le copie di una
     citata, i post social del modulo tolti quelli con un errore di fatto, `SOCIAL_OUT`), in tre ordinamenti: **per
     punto**, il legame con il testo (sotto ogni paragrafo prima le fonti citate, con il quadratino e il numero della
     nota, poi quelle che riguardano quel punto, dalla più recente); **per data**, il giornale del nodo (tutte, dalla
     più recente, con i filtri nel testo, fuori dal testo, social; le fonti di una Matrice del margine in una riga con
     «+N sullo stesso fatto»); **per contesa** (3 dicembre), ogni punto conteso come una domanda («La verifica in Lean
     garantisce la dimostrazione scritta?», `DOMANDE` in `reportage_ns.py`), le risposte una di fronte all'altra, ogni
     risposta fatta di voci (chi la sostiene con la propria voce, una persona o un'istituzione con la fonte in cui
     parla, `VERSIONI[...]["voci"]`; poi «+N altre fonti con la propria voce» dalle relazioni), e sotto ogni voce,
     ripiegate, le fonti che la riprendono su quel punto. Niente verbi tra fonti: la redazione non distingueva alla
     lettura «contesta», «conferma» e «precisa», perché il verbo non dice su che cosa una fonte dà torto o ragione
     all'altra; la domanda lo dice. Una fonte compare una volta sola: una copia di una voce (la sua frase sta nel
     testo della voce) va sotto la voce, una fonte che risponde in tutti e due i sensi alla stessa domanda resta fuori. Tre livelli: una riga (il quadratino colorato per tipo, tratteggiato e senza
     numero se la fonte è fuori dal testo; la testata, il titolo, la data, quante fonti rispondono, la corsia); la riga
     aperta (una frase di contesto, dove sta nel testo con «torna al testo», la risposta che dà nei punti contesi, le
     voci che riporta, le copie, la Matrice, il tipo e la credibilità); la card del giornale o i passi brevi. Una nota
     nel testo apre la sua riga nello scheletro. Lo scheletro è l'unico posto delle fonti: la lista in fondo al modulo e
     il blocco delle altre fonti sul tema non ci sono più. Le relazioni le dà il modello economico
     (`tools/node_relations.py`, su richiesta: `runs/margine.request` con `relazioni` o `solo_relazioni`; `rifai_mappa`
     rifà solo la mappa). Per ogni fonte, con il testo archiviato (fino a 6.000 parole), le versioni contese e le fonti a
     cui può rispondere (le primarie del modulo, quelle che collega, le testate che nomina), il modello dice il punto
     del modulo, le parti, i rapporti con le altre fonti e fino a otto questioni che solleva, ogni volta con una frase
     della fonte che il codice ritrova nel testo, altrimenti l'affermazione cade. **Chi parla e il verbo (2 dicembre,
     redazione: distinguere la ripresa dalla contesa).** Il modello dice solo chi parla nella frase: la fonte con la
     sua voce, oppure un terzo che la fonte riporta, con il nome. Il verbo lo decide il codice: una voce riportata non
     è mai «contesta» (la fonte «riprende» chi parla, e la posizione resta come voce riportata, attribuita a lui);
     «contesta», «conferma» e «precisa» solo per la voce propria; una frase con un verbo di attribuzione non in prima
     persona («said», «denied», «according to», «secondo», «ha dichiarato», in cinque lingue) conta come riportata
     qualunque cosa dica il modello; quando il modello nomina come chi parla la fonte stessa (OpenAI per il post di
     OpenAI) è voce propria. La risposta grezza del modello si conserva, e i verbi si ricalcolano gratis
     (`rideriva`). **La misura** su un campione di 44 relazioni etichettate a mano
     (`chat/campione-relazioni-navier-stokes.json`, resta come banco di prova; `misura` lo applica a qualunque file di
     relazioni): il primo metodo 16 verbi giusti su 44, e delle 27 «contesta» date solo 10 erano vere; il nuovo metodo
     20-22 giusti sulle 33-34 coppie con un verbo atteso o dato (le altre sono voci riportate attaccate a chi parla, non
     errori), e le «contesta» date sono giuste 5 o 6 volte su 6 o 7. Il prezzo: delle 11 vere contese il nuovo metodo
     ne trova 5 o 6; le altre finiscono attribuite agli autori del preprint come voce riportata, o come «precisa».
     Il campione è tratto dalle relazioni del primo metodo, quindi pesa le sue contese. Costo: circa 0,017 $ per le 65
     fonti e la mappa. I verbi restano nei dati (servono alla misura), ma lo scheletro non li mostra più (3 dicembre):
     usa chi parla, per mettere le riprese sotto la voce giusta, e le parti, per le risposte alle domande. La mappa
     resta ferma quando si rifanno le relazioni (`mappa` per rifarla), perché la copertura del testo rimanda alle sue
     questioni per numero.
   La provenienza a tre colori: dalle fonti attribuito, dalle fonti contesto, voce di Ubik (passaggi e sfondo insieme, una
   sola percentuale; la differenza resta nel dettaglio della frase). Le note sono i quadratini del nodo, colorati per
   tipo di fonte. Sotto le viste: le voci (gli esperti dalle fonti e i post social del modulo, segnati «dai social»), Da
   notare, Che cosa manca. Le fonti e le pagine non lette stanno nello scheletro. Il dibattito non è più una sezione: sta
   nel testo.
   **Che cosa entra nel testo (regola del 30 novembre, in vigore dal 3 dicembre).** Ciò che serve alla domanda del modulo ed è: un fatto
   della vicenda, dalla fonte più primaria e credibile, con le conferme come note in più; un punto conteso, sempre con le
   versioni di tutte le parti; un giudizio esperto che cambia il modo di leggere i fatti (uno per posizione, qualificato
   e indipendente, i conflitti dichiarati); il contesto necessario; costi e conseguenze. Restano fuori le ripetizioni
   dello stesso fatto (diventano «riportato anche da»), i commenti senza fatti o argomenti nuovi, la credibilità bassa,
   ciò che appartiene a un altro modulo, le voci che ripetono una posizione già rappresentata; vanno nel margine, nelle
   voci o in riserva, sempre annotati.
   **Le lacune emergono scrivendo: la mappa delle questioni (2 dicembre, redazione; in vigore dal 3 dicembre, con la
   soglia di tre testate credibili).** Il testo di Navier-Stokes era stato
   scritto dalle fonti scelte per il testo, senza una vista d'insieme delle 65 fonti del modulo, e la contesa sulla
   corrispondenza tra Lean e testo scritto, sollevata da una ventina di fonti, era rimasta in una frase. Ora prima di
   scrivere si fa la mappa: `node_relations.py` raccoglie le questioni che ogni fonte solleva (un fatto, una tesi, una
   critica, con chi parla), una chiamata ne trae le questioni condivise e altre, a blocchi di 120, assegnano ogni
   questione a una di quelle; il codice conta per ognuna le fonti, le testate, le testate credibili (alta e media, o
   citate) e le voci. La mappa indica che cosa leggere meglio, non sostituisce la lettura: per trattare una questione
   si legge e si cita una delle fonti che la sollevano. Il controllo di scrittura (`reportage.py`) vuole che ogni
   questione con almeno tre testate credibili sia trattata in un paragrafo che cita una delle sue fonti, o esclusa con
   un motivo (`COPERTURA` in `reportage_ns.py`; «paragrafo via chiave» quando la mappa conosce la questione solo da chi
   riprende un originale che il testo cita). Vale per l'approfondita, non per la breve. **Prova di richiamo**: dieci
   fonti scelte a caso, tre lunghe, lette per intero da Claude (67 questioni) e confrontate con la mappa; con al più 4
   questioni per fonte e 2.500 parole di testo la mappa ne coglieva circa 30, con 8 questioni e 6.000 parole circa 43.
   Perde soprattutto le questioni di una sola fonte e i fatti secondari delle analisi lunghe (per esempio il preprint
   di Constantin, Ignatova e Vicol citato da Science et Vie). Sul modulo: 100 questioni, 29 sopra la soglia; la mappa
   divide ancora uno stesso tema in più questioni vicine (sette sulla verifica in Lean, sei sul merito).
   **La riscrittura dalla mappa (2 dicembre).** Delle 29 questioni, 21 erano già trattate; mancavano la contesa tra il
   testo e la verifica, la dichiarazione dei medaglie Fields (presa dall'originale, non dalla ripresa di Retraction
   Watch) e l'«intervento umano minimo» di cui parla Buckmaster; la questione dei preprint ritirati è esclusa perché
   riguarda altri manoscritti, nel modulo «Che cosa è successo». Un paragrafo nuovo, «Il testo e la verifica», legge il
   preprint completo di Bastounis, Circelli e Hansen (le copie sul sito di Cambridge, `copie` in `SRC`), Der Standard
   con Josef Urban e un audit indipendente (Carlos Toledo, fatto con l'IA e non rivisto) che trova l'enunciato formale
   identico a quello del Clay Institute. Risultato: 1.811 parole, 25 fonti, voce propria del modello 18%, zero
   problemi; tutte le 29 questioni trattate o escluse; la breve, 205 parole, ha una frase sulla contesa. Resta da
   cercare la risposta di OpenAI sulle discordanze, che New Scientist avrebbe raccolto e che arriva solo di seconda
   mano.
   **Chi sceglie le fonti del testo (idea della redazione, 29 novembre).** Dopo la scrematura già stabilita (giudice,
   Matrici, confronto con il testo), Claude decide quali fonti entrano nel testo secondo il contributo che portano,
   leggendo quelle proposte e, per ogni fatto, la fonte migliore della sua Matrice; ogni scelta è registrata con il
   motivo (`margine/lette.json`) e la redazione può sempre cambiarla (`margine/redazione.json`).
   **Note e Matrici (principio discusso il 29 novembre).** Una nota rimanda sempre alla Matrice intera; quando la frase
   porta un dato puntuale (un numero, una citazione, chi ha detto cosa) la nota apre la Matrice sulla card e sulla fonte
   che lo sostengono. Il discrimine è la specie della frase, non una scelta tra le card. Da realizzare quando le note
   dei nodi rimanderanno alle Matrici. Un pezzo sta nel modulo più specifico tra
   quelli su cui verte; un gruppo compare una volta sola. Primo risultato: 771 pezzi, 149 card mostrate (54 in evidenza, 77 altre, 18 gruppi per tema; 31 gruppi in tutto),
   172 di riserva, 58 in archivio; circa 0,25 $ in due passate (le note si pagano una volta).
5. `gen_page2.py` scrive `reports/nodi/NODO/nodo.html`; la pagina si guarda a schermo (desktop e telefono) e si
   pubblica come artefatto.

## 8. Quanto costa

### 8.1 Prezzi

| Voce | Prezzo |
| --- | --- |
| Modelli: DeepSeek V4.1 Flash (acquisizione, Matrici) | Giudizio circa 0,0003 $ a pagina (la stima preventiva ne conta 0,0015); piano della catena circa 0,002 $ a giro; persone chiave 0,07 $ la prima volta, poi meno di 0,01 al giorno; voci circa 0,03 $; documenti citati fino a 0,07 $ a giro. Stima del 27 novembre per un nodo quotidiano, senza minuti di GitHub e con le quote gratuite: circa 0,2 $ al giorno |
| Modelli: Sonnet, Opus (moduli della pipeline, lacune) | Decimi di dollaro per modulo |
| Exa | 7 $ ogni 1.000 ricerche a listino (circa 3 osservati a novembre); ricaricato con 20 $ il 28 novembre |
| Tavily | Piano mensile da 30 $ (5.000 crediti a novembre, uno per ricerca base); oltre 0,008 $ a credito |
| Brave | Senza credito; i termini vietano di conservare i risultati senza un piano apposito |
| GitHub Actions | 0,006 $ al minuto oltre la quota (runner sul computer della redazione 0,002 $ dal 1° marzo 2026); minuti di novembre circa 4.300 |
| GNews | 49,99 € al mese |
| Aperture del giudice (misura del 4 dicembre, giro quotidiano del laboratorio; dal 4 dicembre sera, con l'accordo della redazione, 250 pagine a giro nei nodi quotidiani e 300 nei settimanali, budget del giudice 0,5 $) | 120 pagine aperte in 137 secondi, 93 giudicate per 0,0097 $ (circa 0,0001 $ a pagina, un terzo della stima di 0,0003); il tetto in dollari del giudice conta 0,0015 $ a pagina, quindi con 0,30 $ ammette 200 pagine e il limite vero è `candidati_per_giro` (120). Ogni 100 aperture in più al giorno: circa 0,01 $ di modello e 2 minuti di GitHub (circa 0,4 $ al mese oltre la quota). Il voto sui titoli: circa 0,005 $ ogni 1.000 titoli |

### 8.1a La spesa dopo i tagli (4 dicembre, sera)

Con i giri ridotti al nodo della matematica, alla raccolta di IA e scienza e ai feed dei siti. **OpenRouter**: credito
caricato 70 $, usati 63,95 $, restano circa 6 $; dicembre fino al 4: 0,31 $ (0,06 $ il 4), cioè circa 2-3 $ al mese
con il solo giro quotidiano. I 46,65 $ di novembre venivano quasi tutti dai giri a richiesta (catene profonde, moduli
scritti dai modelli forti, banchi di prova), non dal calendario. **Exa**: 2.483 ricerche a novembre, 60 dal 1° al 4
dicembre, circa 20 al giorno dal giro quotidiano (2-4 $ al mese). **Tavily**: piano mensile di 30 $ con 5.000 crediti;
a novembre 1.462 crediti usati, a dicembre 5: oggi è il complemento di Exa e il piano è quasi inutilizzato (a consumo
costerebbe circa 1 $ al mese: da verificare le condizioni sul sito). **GNews**: abbonamento sospeso dalla redazione il 4
dicembre; la raccolta non lo chiama più. **GitHub**: circa 45 minuti al giorno (raccolta 10, siti 2, giro quotidiano
circa 30), circa 1.350 al mese. Totale atteso, senza Tavily: circa 5-7 $ al mese più i giri a richiesta.

### 8.2 Stime a regime (28 novembre)

Con 2-3 nodi nuovi al giorno le quote gratuite non contano. Prima dei tagli: un nodo nuovo (ricerca della pipeline,
scrittura in chat) circa 8-9 $; un aggiornamento quotidiano circa 15-17 $ al mese per nodo; 60-90 nodi al mese,
500-800 $. **Nella stima i minuti di GitHub pesano più dei modelli.** Tagli decisi dalla redazione: (1) un motore per
ricerca con il secondo come complemento (sulle 238 ricerche del laboratorio fatte con entrambi: 425 contributi su 459
con 88 ricerche Tavily invece di 238); (3) ricerche adattive. Restano fuori: prima le vie gratuite (le lacune degli
strumenti gratuiti sono sistematiche), minuti di GitHub e due livelli di profondità (per il futuro). Aprire tutti i
risultati dei motori costa circa 2,5-3 $ in più per un nodo approfondito e 4-5 $ al mese per un nodo quotidiano. La
via d'uscita dai costi delle API è l'autonomia per tema (6.10). Le stime si rifanno con i costi misurati nel bilancio.

## 9. Che cosa dicono le misure

- **Il giudizio rende**: costa poco e trova molto più della ricerca a mano; circa 7 contributi su 10 sono davvero utili
  al nodo (campione del 9 novembre); la fascia copertura non è rumore.
- **Seguire le fonti** (link, documenti citati, persone chiave) è il passo che rende di più; i giri di catena portano
  contributi a lungo (Nord Stream 11 giri, il laboratorio 11 giri senza saturare).
- **Nord Stream** (12-15 novembre, senza Wikipedia, 93 affermazioni della voce inglese): il nodo seguito a mano ne copre
  75, quello nato dalla sola domanda 72 dopo i documenti citati, il dossier di un modello avanzato 52.
- **Il laboratorio `ia-matematica`** (27-28 novembre, 127 affermazioni di cinque voci): 56 sostenute, 35 in parte, 34
  assenti, 2 contraddette; le assenze stanno in testate chiuse ai programmi e nella storia prima del 2026.
- **Motori**: sulle stesse ricerche Exa trova più contributi di Tavily, ma Tavily ne aggiunge di suoi sparsi su ogni
  tipo di ricerca (sul laboratorio: Exa solo 365, Tavily solo 199, insieme 459); il complemento tiene il 93% con il 37%
  delle ricerche Tavily.
- **Perché l'architettura di Nord Stream era usata a metà nei nodi successivi** (scoperto il 27-28 novembre): la ricerca dei documenti
  citati si fermava in ogni catena dal 26 novembre per un riferimento scritto male (`body_links._words`, corretto) e
  la sua ricerca web passava solo da Brave, senza credito (ora Exa); i giri si fermavano a tre, lontani dal pieno; le
  ricerche erano quasi tutte in inglese; il giudice scartava le opinioni competenti; le voci social fallivano su un
  nodo nuovo. Nessuno se n'era accorto: ora ogni catena e ogni aggiornamento finiscono con un **bilancio per via**
  (`tools/chain_audit.py`, `bilancio.json`, avvisi nel workflow).
- **Dove si perde ancora**: a monte (le ricerche non arrivano a certi archivi, soprattutto non inglesi), nell'accesso
  (403, robots.txt, riserve TDM), nella lingua delle ricerche; le sintesi del modello possono rovesciare un esito anche
  quando la frase citata è vera (per questo in chat Claude rilegge le fonti).

## 10. Da fare

L'elenco unico di Ubik. Aggiornato il 30 novembre.

**In corso**
- Tirare le somme con la redazione sui tre giri del 28 sera (risultati nella 0.4); rifare la misura contro Wikipedia
  sulle stesse 127 affermazioni (circa 0,06 $ più i minuti).
- L'aggiornamento quotidiano del laboratorio (5:17 UTC): verificare ogni giorno che parta e che il bilancio sia pulito.

**Da fare, acquisizione**
1. Fatto il 28 notte: quote per lingua nel pianificatore (6.2) e filtro corretto per i risultati dei motori (6.4); da
   verificare sul giro di prova. Da valutare: tradurre i termini del nodo anche nelle lingue principali per i nodi
   trasversali (`tools/node_languages.py`, frazioni di centesimo).
2. Le parti come ancore: i canali ufficiali delle istituzioni del campo seguiti ogni giorno.
3. Termini GitHub ricavati da persone e progetti chiave.
4. Fatto il 29 novembre per i siti (4.5) e il margine dei nodi (7.2). Restano: gli autori (il caso Nielsen); un elenco
   degli editori predatori (SCIRP ha voce Wikidata e risulta «alta»); il grado degli autori per le pagine delle
   piattaforme; il voto dei lettori sulle Matrici in evidenza. Da affrontare (redazione, 29 novembre): nel nodo una
   Matrice documenta un passaggio, con un rapporto uno a uno tra affermazione e fonte, mentre nel giornale una Matrice
   può essere articolata in più card su aspetti diversi; non tutte le Matrici del giornale sarebbero così usabili nei
   nodi, e il nodo non offrirebbe Matrici articolate. (Misura: le Matrici del laboratorio hanno una card in 37 casi su
   53, quelle del giornale del 16 novembre in 33 su 39: la pipeline è la stessa.) Direzione concordata il 29 novembre:
   la nota rimanda alla Matrice intera, aperta sulla card quando la frase porta un dato puntuale (7.2). (Messa da parte il 29 novembre: i moduli come Matrici,
   troppo diversi per lunghezza e varietà. Idea prematura, da verificare: i moduli come contributi interni di Ubik, come
   lo sarebbero i post degli utenti, nel feed con titolo, testo espandibile e rimando al nodo.)
5. Le reazioni nominate dalle testate chiuse ai programmi: cercarle in fonti leggibili (comunicati, blog degli autori,
   agenzie); la storia prima del 2026 come sotto-domanda del laboratorio.
6. Misurare nel bilancio i minuti di GitHub e il costo di ogni passo (Exa, Tavily, OpenRouter).
7. Leggere i termini di Exa sulla conservazione dei risultati.
7a. Segnare dnyuz.com come copia nel controllo di credibilità. I tre pezzi di Nature: la notizia su Navier-Stokes e
    l'editoriale sull'attribuzione rifiutati dal sito (406) nel giro del 30 novembre; al prossimo giro della catena le
    ricerche dei titoli dell'editoriale e dell'articolo sull'ipotesi di Riemann (`ricerche-rifiutate.json`, rivedute a
    mano). Le pagine rifiutate nel margine del nodo come «non lette» (titolo, testata, link: nel prototipo del modulo ci
    sono già). Gli accessi ufficiali delle testate ai
    programmi (il Guardian ha un'interfaccia pubblica): verificare le condizioni. I link delle newsletter attraverso i
    tracciatori dei mittenti, perché contino nella diffusione. Mastodon come via di scoperta dei link (oggi conta solo
    per diffusione). Le corsie nel giornale (6.4), con la redazione. I post social nei nodi: oggi entrano solo se
    citati nel testo di un modulo; nel margine non hanno posto (da decidere con la redazione).

7b. **GNews e la scelta delle pagine da aprire (3 dicembre, prossimo lavoro).** GNews è sfruttato all'1,5% della
    quota (1.1) e ridotto alla radice dal codice: della ricerca inglese sull'IA si chiedono 100 articoli su 2.000-2.500
    per finestra, la raccolta ne tiene i primi 40 nuovi per il tetto per fonte, e il giornale non li vede perché gira
    con le sole fonti approvate dal 9 novembre (scelta per la misura di base, mai rivista). Il vincolo vero è aprire le
    pagine (tempo e minuti di GitHub), non le richieste. Proposta: prendere tutto, aprire poco (titolo, descrizione e
    testata di tutti gli articoli; doppioni e aggregatori via dal codice; il modello economico giudica e si aprono solo
    le pagine che passano); ricerche orientate per ambito del giornale e per nodo al posto di quella larga; GNews come
    motore nei giri dei nodi; il giornale di nuovo con le fonti in prova, provato prima sulla settimana chiusa.
    **Il test prima di decidere come scegliere** (richiesta della redazione: quanto conta il titolo, quanto è affidabile
    il giudizio sul titolo, che cosa si perde): sui circa 3.000 articoli GNews già aperti e conservati con il testo
    (nessuna apertura nuova), per due o tre argomenti (un nodo, per esempio i data center, e un ambito del giornale,
    per esempio il diritto d'autore): (a) il modello economico giudica la pertinenza dal solo titolo, poi da titolo e
    descrizione, poi con la testata; (b) lo stesso modello giudica il testo intero, con la frase pertinente ritrovata
    nel testo; (c) Claude legge una sessantina di testi, tutti quelli pertinenti nel testo ma scartati dal titolo più
    un campione degli accordi, e giudica sia il titolo sia il testo, per misurare entrambi i giudizi del modello. Ne
    escono: quanti articoli pertinenti hanno un titolo che li farebbe scartare, quanto aggiunge la descrizione, e che
    cosa hanno in comune quelli persi (testata, quota dei suoi articoli pertinenti all'argomento, sezione nell'indirizzo,
    lingua). Da lì un punteggio di apertura (giudizio sul titolo e sulla descrizione più il peso della testata
    sull'argomento) con la soglia scelta per un richiamo dato (per esempio il 90% dei pertinenti) al minimo di aperture.
    Costo stimato: pochi decimi di dollaro, tutto in modello economico, oltre alla lettura di Claude.
    **Risultato del test (3 dicembre sera)** (`tools/gnews_open_test.py`, `runs/judge.request apertura_gnews`;
    analisi `tools/gnews_open_analysis.py`; dati in `reports/prove/gnews-apertura/`). 2.886 articoli, due argomenti: il
    nodo dei data center (domanda del nodo più perimetro) e l'ambito del diritto d'autore. Spesa misurata 0,12 $, 18
    minuti. Voti da 0 a 3; pertinente = 2 o 3 sul testo (primi 1.200 parole) con la frase ritrovata. Data center: 369
    pertinenti (12,8%); dal titolo con voto almeno 1 si aprono 507 articoli e si prende il 90%; con la descrizione 542 e
    il 93,8%; la testata data al modello non cambia nulla (546, 93,8%). Diritto d'autore: 33 pertinenti (1,1%: la
    ricerca GNews è sull'IA in generale e sull'energia); titolo 126 aperture e 87,9%, con la descrizione 96 e 93,9%.
    Aprire chi passa su titolo e descrizione per almeno uno dei due argomenti: 636 articoli su 2.886 (22%). La
    descrizione recupera circa metà dei persi dal titolo (19 su 37 e 3 su 4). In italiano il titolo perde di più (data
    center: preso il 67% dal titolo, 81% con la descrizione, contro il 92% e il 95% in inglese). **La lettura di Claude**
    (41 persi dal titolo più 23 accordi e falsi positivi): dei 37 persi sui data center solo una decina sono davvero
    pertinenti (la causa di Missoula sotto un titolo muto, la lettera dei lettori, la legge che accelera i data center, i
    test britannici sulle comunità, i riepiloghi giornalieri con una voce sul tema); gli altri sono pezzi di borsa e di
    economia con una frase sui referendum: il giudizio sul testo è largo (2 a una menzione con un dato), quindi il
    richiamo vero del titolo è più alto di quello misurato. Diritto d'autore: 3 persi su 4 veri (diritti sulla propria
    immagine via diritto d'autore, accordi di VerticalScope con i laboratori dentro una trimestrale, la legge italiana
    sulle opere fatte con l'IA). Gli accordi del campione sono giusti; alcuni «pertinenti» sono energia per i data center
    senza comunità (il perimetro del nodo va stretto meglio nel prompt). 13 testi di swissinfo e altri sono menu, non
    articoli (errore di estrazione, non del titolo). **Che cosa hanno in comune i persi**: pezzi di finanza, opinione e
    riepiloghi in cui il tema è un paragrafo; testate generaliste o economiche (livemint, quotidiano.net, techstartups);
    il peso della testata sull'argomento è basso (mediana 0,09 contro 0,18 dei pertinenti presi); le sezioni
    nell'indirizzo non distinguono nulla. **Punteggio di apertura proposto**: voto su titolo e descrizione più a × peso
    della testata (quota dei suoi articoli pertinenti all'argomento, lisciata, senza l'articolo stesso). Al 90% di
    richiamo il peso della testata con a = 2 fa risparmiare poco (480 aperture contro 507 del solo titolo e 542 di
    titolo e descrizione); conviene la regola semplice: si apre ogni articolo con voto almeno 1 su titolo e descrizione,
    per qualunque argomento attivo, e il peso della testata si tiene solo per ordinare le aperture quando il tempo non
    basta. Da decidere con la redazione; dopo vengono le altre proposte del 7b.
    **«Prendere tutto, aprire poco»: il codice (3 dicembre, sera, spento)** (`tools/gnews_triage.py`, chiamato da
    `tools/collect.py`). Per una fonte GNews con `"triage": true`: si tolgono i già visti, il modello economico dà il voto
    a titolo e descrizione di ogni articolo nuovo per tutti gli argomenti attivi (i cinque ambiti del giornale e i nodi
    di `nodi-attivi.json`), si aprono solo quelli con voto almeno 1, dal voto più alto, fino a `open_max` (120 di
    partenza); gli scartati non si conservano (solo i conteggi nel log); un lotto fallito passa intero; nel record resta
    il voto (`apertura`). Oggi nessuna fonte ha l'interruttore acceso. **Misure di oggi** (log della raccolta): un giro al
    giorno, 8 richieste, circa 170 articoli visti e 100 aperti, mentre la sola ricerca inglese sull'IA ne ha 2.200-3.200
    per finestra. **Stima con tutto** (un giro al giorno): circa 150 richieste su 1.000, 3.500 titoli giudicati (circa
    90 chiamate, intorno a 1 $ al mese), aperture al 22% circa 770 al giorno contro 100: è il costo vero, perché GNews sta
    in un solo gruppo della raccolta e le pagine si aprono una dopo l'altra (ordine di 25 minuti in più al giorno, circa
    4-5 $ al mese di minuti oltre la quota). **Proposta di prova**: accendere solo `g-en-ia` con `pages` 40 e `open_max`
    150 per una settimana, misurando minuti, spesa e pertinenti in più; la redazione decide (spesa nuova).
    **La prova sui nodi (3 dicembre, notte)** (`tools/title_bench_node.py`, `runs/judge.request titoli_nodo=NODO`;
    `reports/prove/titoli-nodo/`). Domanda della redazione: il criterio vale per ogni raccoglitore? Sulle 2.293 pagine del
    nodo della matematica già giudicate sul testo (928 contributi, 95 coperture, 1.130 scarti; escluse le «da leggere»),
    il modello economico ha dato un voto da 0 a 3 dal solo titolo e indirizzo: 0,009 $, nessuna apertura. **A parità di
    aperture il modello sceglie molto meglio dell'ordine del codice** (`rank_score`): sul primo quarto 360 contributi
    contro 235, sulla metà 716 contro 442, sui tre quarti 911 contro 728; l'ordine del codice, dentro le pagine che ha già
    tenuto, non fa meglio del caso (i suoi segnali misurano credibilità e diffusione, non la pertinenza). Con voto almeno 1
    si aprono 1.577 pagine su 2.293, si prendono 906 contributi su 928 (98%) e si evitano 680 scarti su 1.130. La regola
    a parole del codice prima del 28 novembre ne apriva 1.281 e prendeva 726 contributi (78%). Navier-Stokes (90 pagine):
    52 contributi, il modello li prende tutti, le parole 38. Per tipo e per via il modello prende almeno il 94% in ogni
    gruppo (studi 151 su 161, documenti primari 107 su 111, riferimenti 104 su 110). I 22 contributi persi: articoli
    matematici senza parole sull'IA nel titolo (zenodo, aiXiv, arXiv), schede di vulnerabilità, un post di Tao sul blowup
    di Eulero. Limite: le pagine sono quelle che il codice aveva già tenuto e il giudice aperto; le scartate dal codice
    non hanno un giudizio sul testo. **Proposta**: nei nodi il giudice apre prima per voto del modello sul titolo (da 1
    in su), e dentro lo stesso voto valgono corsie, credibilità e diffusione; lo stesso passo per GNews (sopra) e per
    ogni raccoglitore che non può aprire tutto. Da decidere con la redazione.
    **L'archivio** (domanda della redazione, 3 dicembre): resta legato al giudizio. `tools/archive_node.py` conserva con
    il testo solo le pagine contributo e copertura (con `tutti`, le pertinenti), dopo ogni giro di catena, scout,
    settimana e siti: oggi 1.324 pagine per la matematica, 586 per i data center, 288 per il fair use. Le pagine non
    aperte o scartate non entrano; dei risultati dei motori resta solo l'impronta. Aprire tutto solo per archiviare non è
    in vigore: la decisione del 28 novembre è aprire tutti i risultati delle API e archiviare tutto ciò che è pertinente
    (6.10), e si applica solo con `tutti` nella richiesta.
    **Gli scarti in archivio (4 dicembre, in vigore, redazione)**: il giudice tiene in memoria il testo di ogni pagina
    che apre; a fine giro le pagine scarto, copia e ripresa vanno in `corpus/scarti/NODO/` con banda, tipo e pertinenza
    (archivio «scarti» della ricerca proprietaria), senza un secondo download e senza minuti in più; i testi delle pagine
    buone passano ad `archive_node.py` attraverso `scout-transient/NODO-texts.json`, che prima le riscaricava tutte.
    **Le pagine mai aperte del laboratorio (4 dicembre)** (`tools/lab_title_test.py`, `runs/judge.request prova_lab=NODO`,
    `reports/prove/titoli-nodo/ia-matematica-inedite-e-tipo.json`; 0,027 $ misurati, più circa 0,01 $ di un primo giro
    con le risposte del modello troncate). Dei 532 candidati che il giudice non aveva mai aperto il modello, dal titolo,
    ne vota 166 con 2 o 3: aperti e giudicati dal giudice del nodo, 62 contributi e 16 coperture (33 non leggibili); dei
    25 di controllo con voto 0 nessun contributo. Tolti i 13 già giudicati con un altro indirizzo, **49 contributi nuovi**,
    circa 45 distinti (il 5% in più sui 928 del nodo): tra questi «Navier-Stokes lost in translation» (stateofproof), il
    repository di OpenAI su Navier-Stokes ed Eulero, la notizia del blowup rivendicato per Navier-Stokes senza forzante,
    tre post di Scott Aaronson («The Mathocalypse»), Asterisk sull'automazione della matematica, il baco del kernel di
    Lean (CVE-2026-72711) e le correzioni nel repository di Lean. Alcuni sono home page di progetti (mathandai.org,
    icarm.io) che il giudice ha premiato: da rivedere a mano. 22 dei contributi erano tenuti dal codice ma mai entrati nel
    budget, 8 scartati dal codice, 32 mai passati dalla classifica. **Il tipo di pagina dal titolo non funziona**: sulle
    2.217 pagine giudicate il modello indovina il tipo nel 47% dei casi (notizie 81%, analisi 31%, studi 31%, opinioni
    35%, SEO 4%) e le pagine derivate quasi mai (41 su 218, con 253 falsi allarmi): le corsie restano su credibilità e
    diffusione, il modello serve solo alla pertinenza. **L'affidabilità dei siti dal giudizio** (proposta della redazione,
    misura del 4 dicembre su tutti i nodi): 4.129 siti, 1.057 con almeno tre pagine giudicate, 324 mai utili; ma tra questi
    ci sono SEC, PubMed, Reuters, New York Times, Bloomberg, Wall Street Journal e Nature, scartati perché il testo era
    chiuso o fuori tema per quel nodo, non perché inaffidabili. Il dato serve come utilità del sito per tema, contata
    solo sulle pagine lette per intero, per ordinare i feed di quel tema, non come credibilità e mai per escludere.
    **Il metodo nuovo nel giudice e la prova A/B (4 dicembre, sera)**. Nei nodi oggi il codice toglie le pagine inutili,
    le ordina con i suoi segnali (parole del caso, credibilità, diffusione, vie) e le divide in tre corsie (45/30/25); il
    giudice apre le prime di ogni corsia finché il budget basta. Il metodo nuovo aggiunge un passo prima delle corsie: il
    modello dà un voto da 0 a 3 a titolo e indirizzo di ogni pagina tenuta (circa un centesimo per 2.000 titoli); le
    pagine con voto 0 non si aprono e in ogni corsia si va prima per voto, poi per l'ordine di oggi. Tutto il resto resta
    uguale. Nel codice: `JUDGE_TITLE_GRADE` (`1` metodo nuovo, `ab` prova), per nodo da `voto_titoli` in
    `registry/nodi-attivi.json`, letto dal giro quotidiano (`settimana.yml`); `signals.pick(..., first=)`;
    `title_grades` e `ab_report` in `tools/judge_candidates.py`. **Prova A/B accesa sul laboratorio** dal giro quotidiano
    del 5 dicembre: sugli stessi candidati e con lo stesso k si calcolano la scelta vecchia e la nuova, si apre l'unione
    (budget alzato quanto serve, circa 0,05 $ in più) e si contano contributi, coperture e scarti di ciascuna
    (`reports/prove/ab-titoli/ia-matematica-DATA.json`). Misura la scelta in un giro, non l'effetto che si somma di giro
    in giro (le pagine buone generano le ricerche successive): per quello servirebbe un nodo rifatto da zero con il
    metodo nuovo (alcuni dollari, decide la redazione). Il nodo attuale, Navier-Stokes compreso, è frutto del metodo
    vecchio; la ricerca in chat è rimasta alla pipeline (decisione del 27-28 novembre), con 3 pagine proposte da Claude
    in chat (`proposte-chat.json`); la prova A/B misura solo la pipeline.

**Interruttori da decidere** (4 dicembre: l'unico elenco delle funzioni costruite e non accese, o accese solo a
richiesta; quando una decisione è presa, la funzione diventa il comportamento normale e la riga si toglie)

| Interruttore | Dove | Stato | Che cosa fa | Quando si decide |
| --- | --- | --- | --- | --- |
| Voto del modello sui titoli nel giudice | `voto_titoli` in `registry/nodi-attivi.json` (`ab`, `1`) | prova A/B sul laboratorio dal 5 dicembre; spento sugli altri nodi | prima delle corsie il modello vota la pertinenza dal titolo; in ogni corsia si apre prima per voto (7b) | dopo i risultati della prova: se conferma, normale per tutti i nodi |
| GNews: prendere tutto, aprire poco | `"triage": true` per fonte in `registry/gnews-ai.json` | spento; abbonamento sospeso il 4 dicembre e GNews tolto dalla raccolta | tutte le pagine dei risultati GNews, il modello vota titolo e descrizione, si apre solo chi passa (7b) | redazione: prova di una settimana sulla ricerca inglese sull'IA (spesa nuova, minuti) |
| Il giornale con le fonti in prova | `tiers=approved` nel calendario di `daily.yml` | dal 9 novembre solo fonti approvate | con `tiers` più largo entrano le fonti in prova, GNews compreso | redazione: prima sulla settimana chiusa (7b) |
| Aprire tutti i risultati dei motori | `tutti` in `runs/catena.request` (`JUDGE_ALL_ENGINES`, `ARCHIVE_PERTINENT`) | solo a richiesta; i giri quotidiani e settimanali no | apre ogni pagina dei motori, che non si può conservare, e archivia le pertinenti (6.4, 6.10) | la decisione del 28 novembre dice «aprire tutti i risultati»: da confermare se vale anche per i giri automatici (minuti) |
| I segnali nella selezione del giornale | `segnali` in `select_ai_week` | calcolati, non usati | credibilità, diffusione e corsie anche per le notizie della settimana (6.4) | redazione: quota per gli outsider in prima pagina |
| Ricerche per testata nello scout | `SCOUT_OUTLETS` in `catena.yml` e `settimana.yml` | spente | ricerche del caso dentro le testate seguite | tecnico: costo e resa da misurare se servono |

**Da fare, registro unico e temi**
8. I raccoglitori sul registro unico, uno alla volta: siti, poi autori e canali, poi i topic delle Matrici.
9. Un tema per le 374 fonti seguite che non ne hanno; per ogni nodo nuovo, il suo tema.
10. Con la redazione, a parte: come si definiscono i temi (più specifici o più generici, come e quando nascono).

**Da fare, nodi e sito**
11. Con la redazione: che cosa entra nel testo di un modulo e che cosa resta a latere.
12. Il formato a moduli in tre parti sugli altri nodi, quando la redazione lo considera pronto; l'accorpamento dei
    moduli della delega (rinviato). Il testo come reportage con la regola del 30 novembre (7.2) sugli altri moduli del
    nodo della matematica, dopo l'approvazione della redazione; il controllo di `reportage.py` nel codice comune dei nodi.
12a. Il prototipo del modulo (7.2, `modulo-navier-stokes.html`): la redazione guarda lo scheletro come feed (tre
    ordinamenti, tre livelli; per contesa: domande, voci, riprese) e indica che cosa cambiare; la mappa che divide uno
    stesso tema in più questioni; le «altre fonti con la propria voce» che il modello mette da una parte, da
    ricontrollare (qualche precisazione finisce tra le risposte); la risposta di OpenAI
    sulle discordanze tra testo e codice (New Scientist) da cercare; l'ordinamento per
    data nella pagina del nodo, per tutti i moduli; le modifiche si fanno con il materiale già raccolto, senza nuovi giri. Poi il
    formato sugli altri moduli: la sintesi breve, le `VERSIONI` dei punti contesi, le voci. Una regola per scegliere i
    post social da mostrare tra le voci (pertinenza al modulo, nessun errore di fatto; oggi a mano, `SOCIAL_OUT`).
13. Il controllo di aderenza frase per frase anche per il testo scritto in chat.
14. Un nodo nuovo con la strada del laboratorio, misurato contro Wikipedia con i costi.
15. Il modello dei dati del sito e un prototipo in sola lettura (`docs/modello-dati.md`).
16. Lo studio sul linguaggio (banco di titoli e sintesi con le scelte della redazione) e sui criteri di scelta dei nodi.

**Da discutere con la redazione**
- La spesa: il tetto dei modelli nell'ambito IA (20 $) superato a novembre (46,65 $); la spesa complessiva del mese.
- Le proposte di nodo dalle Matrici, ferme in attesa dei criteri di scelta.

**Annotati per dopo**: la visibilità e la parte gratuita del sito, il diritto degli editori sugli estratti prima del
lancio, gli originali a pagamento, le newsletter per le fonti bloccate, Common Crawl, Wikidata, Substack, un modello
locale per la prima scrematura, il runner sul computer della redazione.

**Decisioni recenti** (le precedenti nell'appendice B e nella storia del repository)
- 3 dicembre: nello scheletro niente verbi tra fonti; un punto conteso è una domanda, le risposte sono fatte di voci e
  sotto ogni voce stanno le fonti che la riprendono, una fonte una volta sola (7.2). La redazione lascia a Claude le
  proposte aperte: entrano in vigore la mappa delle questioni con il controllo di copertura (soglia di tre testate
  credibili) e la regola su che cosa entra nel testo.
- 2 dicembre: le lacune del testo emergono scrivendo: prima la mappa delle questioni del modulo, poi il testo, e il
  controllo vuole trattata o esclusa con un motivo ogni questione sollevata da almeno tre testate credibili; la mappa
  dice che cosa leggere, non sostituisce la lettura. Nelle relazioni il modello dice chi parla e il codice decide il
  verbo: riportare una voce non è contestare (7.2).
- 1° dicembre: lo scheletro è il feed del modulo, l'unico posto delle fonti, citate e no, con tre ordinamenti (per
  punto, per data, per contesa) e tre livelli (riga, riga aperta, card o Matrice); le relazioni tra le fonti le dà il
  modello economico, sempre con una frase ritrovata; le note tornano quadratini colorati per tipo (7.2).
- 30 novembre, sera: le copie si contano e non si scartano (nei nodi si apre la migliore, le altre ne alzano la
  diffusione; nel giornale restano tutte); il giudice apre tutte le pagine tenute finché il budget basta, le corsie
  decidono solo quando non basta (6.4); l'archivio conserva i link delle pagine; il modulo ha tre viste parallele,
  Breve, Approfondita e Scheletro, e lo scheletro si prova in due versioni, ancorato ai paragrafi del testo e con le voci
  opposte a confronto (7.2).
- 30 novembre: nei testi dei nodi una regola unica contro il plagio, senza eccezioni (7.2): riscrivere sempre e
  attribuire, tetti fissi per fonte (80 parole per le secondarie, 150 per le primarie), voce propria del modello fino a
  un quarto; nella selezione delle fonti tre corsie separate (autorevoli 45%, diffuse 30%, outsider 25%) con credibilità
  e diffusione calcolate da un codice comune ai nodi e al giornale; le pagine rifiutate dai siti non sono più scarti,
  e solo quelle in alto in classifica danno una ricerca del titolo (6.4).
- 28 novembre: autonomia per tema e registro unico; soglia del 10% per tre giri; i temi di Claude per ora; aprire tutti
  i risultati delle API (non si possono conservare); un motore per ricerca più il complemento; ricerche adattive;
  Tavily sul piano mensile, Exa ricaricato; il nodo della matematica riscritto in chat con card per voci e contributi.
- 27-28 novembre: priorità all'acquisizione con il laboratorio; confronto solo con Wikipedia; aggiornamento quotidiano
  dei nodi d'attualità; in chat la ricerca resta alla pipeline.
- 26 novembre: i nodi scritti in chat da Claude con la redazione come strada principale; la visione del sito (0.1).
- 23-26 novembre: il nodo a moduli.
- 14-15 novembre: delega a Claude sulle fonti; ciclo automatico e calendario acceso.
- 13 novembre: fonti approvate per criterio, in automatico; Exa e Tavily al posto di Brave.

## 11. Come si lancia un'esecuzione

**Il calendario** (4 dicembre, sera, dopo i tagli decisi con la redazione; ore UTC, in Italia un'ora in più). Finché il
lavoro è sul nodo della matematica restano solo i giri che servono a lui e all'archivio delle fonti. GitHub ritarda i
giri a calendario, a volte di ore, e ne salta alcuni.

| Quando | Che cosa (`ubik-corpus`, salvo dove detto) | Servizi a pagamento | Stato |
| --- | --- | --- | --- |
| Ogni giorno 5:23 | Raccolta (`collect.yml`): feed dei registri dell'IA e della scienza, social, fonti in prova, GNews, newsletter; Telegram solo a richiesta | GNews (abbonamento) | attivo, una volta al giorno (prima due); circa 10 minuti |
| Ogni giorno 4:23 | Feed dei siti approvati, canali degli autori, Mastodon, anagrafe (`sites.yml`; le parti a pagamento solo a richiesta) | nessuno | attivo, circa 2 minuti |
| Ogni giorno 5:17 | Giro quotidiano del nodo della matematica (`settimana.yml`): persone, piano, scout, giudice (250 pagine; prova A/B del voto sui titoli), riferimenti, voci, archivio, bilancio, bozza, decisioni, integrazione | Exa, Tavily, DeepSeek; tetto 1 $ al giorno | attivo |
| Sabato 3:41 | Giro settimanale dei nodi attivi (fair use, data center, contenuti pubblicati, Nord Stream) e approvazioni | Exa, Tavily, DeepSeek | sospeso (`settimanale_automatico` false in `nodi-attivi.json`) |
| Lunedì 4:17 | Registro dei link, scoperta dei feed, fonti in prova (`links.yml`) | nessuno | sospeso (cron commentato) |
| Lunedì 4:23 | Il giornale della settimana chiusa (`daily.yml`) | DeepSeek | sospeso (cron commentato) |
| Lunedì 4:41 | Controllo di copertura (`coverage.yml`) | nessuno | sospeso (cron commentato) |
| Martedì 5:17 | Repository pubblico: corpus UCDP sull'Ucraina (`refresh-ucdp.yml`) | nessuno | attivo |
| Quando cambiano i candidati | Controllo delle fonti candidate (`check-feeds.yml`) | nessuno | attivo |

Si riaccendono quando il sito sarà fruibile o quando sarà il momento di controllare gli automatismi. Minuti misurati a
fine novembre (30 giri per flusso): raccolta 1.514, siti 1.354 (quasi tutti dai giri a richiesta: quello a calendario
dura 2 minuti), nodi 1.630. Una raccolta completa dura 47 minuti, di cui 38 per i 181 canali Telegram (9 voci nuove il
4 dicembre); IA e scienza circa 10.
Tutto il resto parte solo da un file `runs/*.request` (tabella sotto).

Scrivere una riga nel file di richiesta (un commento sotto, senza parole che siano anche opzioni) e spingerla su
`main` di `ubik-corpus`:

| File | Esempio e opzioni |
| --- | --- |
| `runs/catena.request` | `nodes=ia-matematica rounds=3 tutti engines=exa,tavily q=30 k=220 budget=1.2 min=5 routes=brave,web,…`; `bootstrap` (nodo dalla sola domanda, `runs/domande/NODO.txt`), `subq=`, `first=` (budget del primo giudizio), `refs=`, `find=`, `refweb=`, `refs_first`, `social_voices`, `replay=A:B`; la via `home` si aggiunge da sola |
| `runs/settimana.request` | l'aggiornamento a mano; `quotidiano nodes=…` per i nodi quotidiani |
| `runs/week-refs.request` | `nodes=` (documenti delle fonti dei nodi), `claims=NODO bench=NODO wikiq=en:A\|en:B fisse=PATH` (misura contro Wikipedia), `textbench=`, `web=`, `budget=` |
| `runs/judge.request` | `moduli=NODO` (scrittura dalla pipeline), `nuclei_auto`, `con_stime`, `lacune`, `bench=`, `resoconto=`, `saldo_openrouter` |
| `runs/sites.request` | `archive=NODI` (archivio delle pagine buone) |
| `runs/daily.request` | le Matrici a mano: `version=5 label=… tiers=… notes=…` |
| `runs/light.request` | la bozza di un nodo nella forma precedente (`forma=descrittiva`) |
| `runs/scout.request` | lo scout fuori dalla catena: `nodes=… mode=discover judge=yes known k=500 budget=0.6 rounds=2` (mai una nuova mentre un'altra è in corso) |
| `runs/judge.request` (altri modi) | rank, giudizio e proposte senza scout (`propose=only` per le sole proposte); `bench=` (banco dei modelli); `resoconto=NODO models=… [forma=compatto] [solo_genealogia\|senza_genealogia]` |
| `runs/week-refs.request` (altri modi) | `mode=tutto weeks=2026-11-02` (riferimenti descritti dagli articoli della settimana, scout dei riferimenti, originali delle riprese, bibliografia); `mode=originals`, `mode=biblio`, `resolve` per un passo solo; `nodepick` (un nodo scelto dalle Matrici) |
| `runs/matrix-nodes.request` | `weeks=… budget=0.10` (proposte di nodo dalle Matrici) |
| `runs/bacino.request` | `ambito=ia steps=seed,expand,channels,clean,measure` |
| `runs/coverage.request` | `fetch=yes` per raccogliere anche le pagine citate |
| `runs/segnalazioni/NOME.txt` | un testo segnalato dalla redazione: i suoi riferimenti, nel corpus e fuori |

Dopo un'esecuzione che stampa risultati di ricerca: leggerli e cancellare il log (0.3).

## Appendice A. Costi per voce, misure e indicazioni (8-15 novembre)

Le tabelle e le misure di metà novembre, conservate perché spiegano le scelte di oggi. Dove dicono Brave come motore,
o l'aggiornamento solo settimanale, valgono per quel momento (sezioni 6 e 8 per lo stato attuale).

### A.1 Costi per voce (metà novembre)

| Voce | Costo | Cresce con |
| --- | --- | --- |
| Raccolta, pagine citate, bacino, scout, primo livello | Zero (Actions gratuite) | — |
| GNews | 49,99 euro al mese | Fisso |
| Brave | Accantonato il 13 novembre: niente più credito gratuito (5 dollari ogni 1.000 ricerche, con l'obbligo di citarlo) | — |
| Exa (motore principale dal 12 novembre) | Da verificare nel pannello: il listino dice 7 dollari ogni 1.000 ricerche con 10 risultati più 1 per ogni risultato oltre il decimo (17 con i nostri 20); il consumo osservato sembrava molto più basso. I risultati dall'11° al 20° portano circa il 30% dei contributi | Ricerche dei nodi |
| Tavily (secondo motore) | Gratuito fino a 1.000 crediti al mese (il piano della redazione ne dà 1.500; tetto nostro 1.450), poi 8 dollari ogni 1.000; dal 28 novembre solo come complemento di Exa (sezione 0.4) | Ricerche dei nodi |
| Aggiornamento settimanale dei nodi | Circa 0,17 dollari a nodo per giro (piano, giudizio, voci) più 20-25 ricerche; prima settimana 0,66 dollari per quattro nodi | Nodi attivi × giri |
| Voci dai social, autori, revisione dei canali | 2-6 centesimi a nodo; meno di un centesimo per il resto | Nodi e autori nuovi |
| Matrici | 0,7-1,3 dollari a settimana per Topic | Articoli della settimana (le note sono il grosso) |
| Giudizio | 0,13-0,41 dollari per nodo, due giri (circa 0,0007 dollari a pagina; il controllo preventivo ne stima 0,0015) | Candidati × nodi × giri |
| Proposte | Circa 0,02-0,03 dollari per nodo | Contributi |
| Costruzione del nodo | Lavoro di Claude in conversazione, non misurato in dollari | È il passo che non scala |
| Proposte di nodo dalle Matrici | Circa 2 centesimi a settimana (41 Matrici, 3 centesimi per due settimane) | Matrici |
| Riferimenti descritti dagli articoli | 0,3-0,5 dollari a settimana: lettura 0,28-0,43, conferma 0,06-0,09 | Articoli che nominano uno studio, un rapporto, un sondaggio |
| Scout dei riferimenti (link degli articoli, OpenAlex, arXiv) | Circa 6 centesimi a settimana (la conferma; le ricerche sono gratuite) | Riferimenti senza documento nel corpus |
| Originali delle riprese | Circa 2 centesimi a settimana | Attribuzioni ad altre testate |
| Bibliografia dei documenti trovati (OpenAlex) | Zero | — |
| Documenti su cui poggiano le fonti di un nodo | 3-10 centesimi per nodo (16-29 fonti lette) | Fonti del nodo |
| Segnalazioni | Circa 0,2 centesimi a testo | Testi segnalati |
| Telegram nello scout | Gratuito cercare; il giudizio dei post costava circa 0,15 dollari per nodo, ora entrano solo gli articoli linkati | Nodi nelle lingue dei canali |
| GitHub Actions (repository privato) | Budget di 10 dollari al mese oltre i minuti inclusi | Esecuzioni |

Sui grandi numeri: un Topic di otto nodi costa circa 2-3 dollari al primo passaggio di giudizio e proposte, poi pochi
centesimi a nodo per gli aggiornamenti se si giudicano solo i candidati nuovi; le Matrici crescono con gli articoli. Le
leve per contenere il costo: due giri di setaccio invece di tre, il prefiltro, il riuso delle note, il giudizio solo sul
nuovo, e più avanti un modello locale per la prima scrematura.

Il conto per settimana, dall'11 novembre (un Topic, due settimane misurate): note e Matrici 0,7-1,3 dollari; riferimenti
descritti, scout dei riferimenti, originali e proposte di nodo circa 0,4-0,6 in più. Le leve già individuate, da provare
dopo aver scelto che cosa tenere: chiedere i riferimenti descritti nella stessa chiamata della nota (una chiamata invece
di due per gli articoli che nominano uno studio: circa 0,3 dollari a settimana in meno, ma le note si rifanno una
volta); confermare in una sola chiamata tutti i candidati di un articolo (lo fa già la verifica dei riferimenti); un
prefiltro più stretto per i riferimenti (oggi si legge un articolo su due); il modello locale per le conferme, che sono
domande sì o no.

**Confronto dei motori** (13 novembre, Nord Stream, stesse ricerche; contati con gli identificativi dei risultati, senza
conservare le liste). Exa ha tra i suoi risultati 313 contributi del nodo, 201 che Tavily non trova; Tavily 176, 64 che
Exa non trova. Dei 166 contributi trovati con Brave prima del 12 novembre, Exa e Tavily rifacendo le stesse ricerche ne
ritrovano 105 (Exa 88, Tavily 67): circa 61 erano solo di Brave, ma sono già nel nodo. Decisione provvisoria di Claude:
Exa principale, Tavily dentro la quota gratuita, Brave accantonato.

**Proiezione** (13 novembre, stime dai costi misurati, da rifare a ogni tappa). Un nodo nuovo costa circa 1 dollaro di
modello più 120-150 ricerche Exa (0,5-2,5 dollari secondo il prezzo vero): 1,5-3,5 dollari. Prima fase, privata
(acquisizione e costruzione, circa 300 nodi, Matrici e card per alcuni mesi): circa 650-1.250 dollari in tutto, nodi
storici costruiti con un modello avanzato esclusi. Seconda fase (20 nodi nuovi al giorno, aggiornamento dei nodi attivi
finché portano contributi, acquisizione e Matrici continue): 1.700-3.500 dollari al mese con 10 topic, 2.000-4.500 con
100 (Matrici e card crescono con gli articoli, non con i topic: un articolo si legge una volta). Le leve: il prezzo di
Exa (10 risultati invece di 20), nodi nuovi più leggeri, nodi attivi solo finché rendono. Con 100 topic l'archivio esce
da git (server, database, archivio a oggetti) e la redazione diventa il collo di bottiglia. Ipotesi della redazione, non
decisa: abbonamento a 4,99 euro al mese, obiettivo minimo 1.000 abbonati (netti circa 3,7-3,8 euro l'uno dopo IVA e
commissioni: copre la fascia bassa della seconda fase); un piano annuale accanto.

### A.2 Che cosa dicono le misure (8-9 novembre)

**Brave nel giudizio e setaccio** (tre nodi, 0,81 dollari). Le pagine trovate solo da Brave sono tra il 13% e il 29%
dei contributi del primo giro: Brave non è sostituibile. Il setaccio funziona: il secondo giro aggiunge 43, 8 e 9
contributi, il terzo 11, 6 e 0; tra un quinto e un terzo dei contributi arriva per riferimento. Rispetto alle scelte
fatte a mano: nel MIT 16 su 23 promosse; nel fair use e nel 20 febbraio solo 2 su 13. Le cause: il taglio della classifica
(CCIA era al 479° posto), l'accesso (CourtListener vieta i programmi: 131 pagine; perma.cc e doi.org rifiutano), la
severità sulla stampa, e la variabilità di Brave e Bluesky tra un giorno e l'altro.

**Rimisura dopo le correzioni** (8 novembre, sera; scout e giudizio nello stesso giro, `k=600`, due giri, 0,90 dollari,
circa due ore).

| | MIT | Fair use | 20 febbraio |
| --- | --- | --- | --- |
| Pagine giudicate al primo giro | 373 | 600 | 378 |
| Contributi, primo giro (di cui solo da Brave) | 94 (15) | 105 (14) | 16 (6) |
| Secondo giro del setaccio | +59 | +15 | +6 |
| Contributi in tutto (prima, con tre giri) | 153 (148) | 120 (66) | 22 (25) |
| Fascia copertura | 5 | 69 | 1 |
| Scelte a mano promosse (prima) | 16 su 23 (16) | 3 su 13 (2) | 2 su 13 (2) |
| Scelte a mano in copertura | 2 | 3 | 0 |
| Costo (prima) | 0,37 $ (0,39) | 0,41 $ (0,26) | 0,13 $ (0,16) |

Che cosa è cambiato. Nel fair use i contributi quasi raddoppiano, soprattutto grazie a CourtListener: 40 chiamate (il
limite per esecuzione, raggiunto), 35 contributi tra atti RECAP e PDF; restano 97 pagine di CourtListener oltre il limite,
vietate da robots.txt. CCIA ora è promossa (il taglio della classifica era la causa). Due giri del setaccio rendono quanto
tre giri il giorno prima. Il rimbalzo sull'archivio dell'ancora ha dato 3 pagine nel 20 febbraio, tutte scartate.

Dove si perdono ora le scelte a mano: non più nel giudizio ma a monte. Non diventano candidate 2 nel MIT, 4 nel fair use
(tre memorie amicus e la Texas Law Review) e 7 nel 20 febbraio (le fonti ucraine lb.ua, texty.org.ua, Radio Svoboda, e
openDemocracy, Nonzero, Econ Journal Watch, ICCT). Altre sono bloccate dal sito: doi.org e due testate ucraine (403, 429),
TorrentFreak (riserva TDM). Una sola scelta cade al primo livello (il blog di Stanford sulla memorizzazione, al 579° posto).

Contributi del primo giro trovati da una sola via: GitHub 31, Brave 15, Bluesky 14 nel MIT; Bluesky 36, Brave 14, pagine
citate dal corpus 14, Wikipedia 11 nel fair use; Brave 6 e Wikipedia 6 nel 20 febbraio. Semantic Scholar 2 in tutto,
OpenAlex 10, le antenne nessuno.

**Precisione dei contributi** (9 novembre, fair use, campione casuale letto a mano: 30 contributi e 15 pagine della fascia
copertura). Dei 30 contributi, 18 sono davvero utili al nodo, 9 marginali (procedure, il riparto dell'accordo Bartz, una
guida del 2023 sulla registrazione), 3 sono riscritture di siti aggregatori (briefly.co, anythingengineoptimization.com,
paktechstan.com) al posto dell'originale. Stima: dei 120 contributi, circa 70 utili. La fascia copertura non è rumore:
10 pagine su 15 sono utili come copertura. Difetti trovati:
- lo stesso documento giudicato in due modi: la sentenza Bartz nella copia dell'Authors Guild prende 9,5, la stessa su
  CourtListener 4,0;
- la sentenza di Monaco su GEMA, documento primario in tedesco, finisce in copertura senza criteri compilati: nel nodo c'è
  solo un commento di Taylor Wessing;
- una sintesi rovescia l'esito: per Kadrey contro Meta scrive «nega il fair use», mentre la sentenza dà ragione a Meta. Il
  codice verifica la frase citata, non la sintesi che il modello ne ricava.

**Lingue del nodo, prima prova** (9 novembre, 20 febbraio, ucraino e russo; 0,31 dollari, la traduzione 0,001). I
contributi passano da 22 a 45: 18 in ucraino, 8 in russo (comprese testate ucraine in russo), 19 in inglese; 27 dei 39 del
primo giro arrivano solo da Brave. Entrano fonti ucraine solide che prima mancavano: Ukrainska Pravda, Babel, Slidstvo.info,
Tyzhden, Ukrinform, Ukrainska Moderna (la risposta a Katchanovski), la nota delle Nazioni Unite sulle indagini, la sentenza
nel registro dei tribunali. Le scelte a mano promosse restano 2 su 13: lb.ua (2023), ICCT, Nonzero e openDemocracy ora
vengono trovate, ma solo da Brave e non passano; texty.org.ua e l'articolo scelto di Radio Svoboda restano introvati (Radio
Svoboda entra con un altro articolo). Due problemi: la tesi di Katchanovski entra moltiplicata dalle ristampe (rama.com.ua,
stena.ee, ruskline.ru, Global Research, Canadian Dimension) e da una copia pirata del libro (dokumen.pub, ora esclusa:
`registry/excluded-hosts.json`); entrano testate statali russe (Rossijskaja Gazeta, RIA). Le traduzioni sono corrette ma a
volte calcate dall'inglese («масові вбивства на Майдані» invece di «розстріли на Майдані»): si possono correggere nel file.

**Lingue del nodo, seconda prova** (9 novembre, 20 febbraio, con le traduzioni corrette a mano). Si è fermata per il
credito OpenRouter esaurito: 121 pagine giudicate, 147 rifiutate con HTTP 402 (0,13 dollari). I giudizi riusciti sono
uniti a quelli della prima prova. Le regole nuove sono applicate senza nuove chiamate (`judge_candidates.py reband`):
- **Contributi:** 48 in tutto, 3 nuovi (Lutsenko su patrioty.org.ua, Antydot, Butusov su Glavcom), 23 in cirillico.
- **Stessa voce:** la regola funziona. Nove testi della tesi di Katchanovski diventano «ripresa», tra cui Global
  Research due volte, Canadian Dimension due volte, ruskline.ru, stena.ee, l'intervento su Umoloda e Rossijskaja Gazeta.
  Restano contributi il libro e l'articolo migliore. La recensione critica di Oylupinar resta contributo, perché ha un
  altro autore.
- **Testate di Stato:** RIA e Rossijskaja Gazeta portano l'etichetta.
- **Scelte a mano:** promosse sempre 2 su 9, cioè il rapporto del Consiglio d'Europa e Hromadske. Gli articoli di Radio
  Svoboda, lb.ua e texty.org.ua non entrano nei candidati nemmeno con i termini corretti. Il limite resta a monte: le
  ricerche gratuite in ucraino non arrivano a quegli archivi.

Il giudice ora si ferma alla prima risposta 402, e una pagina fallita per errore del modello non conta come già vista.

**Nodo leggero, prima prova** (9 novembre, fair use, dai 15 contributi migliori del giudizio; `tools/light_node.py`,
risultato in `reports/nodi/fair-use/light.md`). Tre versioni, da 1,3 a 1,8 centesimi ciascuna. Nelle prime due il modello
riceveva i 15 testi insieme: ha ignorato cinque documenti primari, tra cui le sentenze Bartz e Getty, e nella seconda la
riga di stato sbagliava su Bartz. La terza lavora in due passi (prima un estratto per fonte, con la frase verificata,
poi la sintesi dagli estratti): 7 punti, 15 citazioni su 15 ritrovate, esiti corretti per Bartz (addestramento sui libri
comprati: fair use; biblioteca di copie piratate: no), Kadrey, Thomson Reuters contro Ross, Monaco e Getty. Rispetto al
nodo pieno coglie bene tre catene su cinque (l'addestramento in sé, la provenienza dei dati, il modello contiene le opere)
e in parte le altre due: manca la diluizione del mercato, che le prime due versioni avevano. Difetti: il codice verifica
che la frase esista, non che sostenga l'esito (per la biblioteca piratata la frase descrive la biblioteca, non la
decisione); i punti cambiano da un'esecuzione all'altra e possono perdere una controversia centrale.

**Quarto nodo d'attualità, leggero** (9 novembre: «I data center dell'IA danneggiano le comunità in cui vengono
costruiti?», dalle Matrici di due settimane; cinque sotto-domande: bollette, acqua, lavoro e tasse, trasparenza, voto e
proteste; lingue de, es, nl; `reports/nodi/data-center-comunita/light.md`). Ricerca e giudizio a `k=250`, un giro: 0,17
dollari, 59 contributi, quasi tutti documenti pubblici e studi (gli ordini esecutivi di Pennsylvania e Texas, il Congressional
Research Service, il gruppo di lavoro dello Stato di Washington, la commissione dell'Assemblea di Londra, lo studio di E3 sulle
tariffe, Good Jobs First, Brookings, il Laboratorio di Berkeley, lo studio della provincia di Noord-Holland sull'acqua, il
ministero tedesco dell'Economia); 7 copie dello stesso documento riconosciute; 3 copie d'archivio di pagine scomparse. Bozza:
1,7 centesimi, 6 punti, 15 citazioni su 15 ritrovate; i 2 punti del completamento con citazioni inventate sono stati
scartati dal codice. Tre punti reggono (benefici fiscali, posti di lavoro, bollette: le due parti verificate), tre sono da
rivedere (due «contesi» senza la parte contraria, uno «aperto» su un'affermazione di parte). Manca il voto, che resta
contesto più che punto del contendere. Totale del nodo: circa 0,19 dollari.

**Verifica degli scarti** (a campione). Sotto 5 si perde circa un contributo su dieci, quasi sempre articoli pertinenti
senza prove proprie: ora sono la fascia «copertura». Al primo livello si perdevano pagine pertinenti con titoli espliciti
(«Third Circuit affirms… rejects fair use») per termini troppo stretti, e le cronache datate 20 febbraio 2014: corretto
con le coppie di parole, i plurali, le date e la via di ricerca. Nei giri del setaccio molti link erano di servizio
(schema.org, pagine «chi siamo», pubblicità): ora si leggono solo i link del corpo del testo.

**Prova di profondità** (il primo inverno dell'IA, senza Wikipedia, 0,18 dollari). Venti fonti aperte scelte da
Wikipedia e altrove come lista d'oro.

| Esito | Fonti |
| --- | --- |
| Trovate e promosse | 2: la trascrizione del dibattito Lighthill, la recensione di McCarthy |
| Trovate, fascia copertura | 1: le risposte di Sutherland e altri al rapporto |
| Trovate, bloccate dal sito | 2: il video della BBC (robots.txt), Haigh su CACM (403) |
| Trovate, non lette | 1: il robot Freddy |
| Lo stesso documento a un altro indirizzo | 3: il rapporto ALPAC (mt-archive), Agar (archivio UCL), la pagina del dibattito BBC a Edimburgo |
| Restituita da Brave ma non scelta | 1: Funding a Revolution (National Research Council) |
| Non trovate | 10: storie divulgative e retrospettive (Turing Post due volte, Computerworld 2005, Hendler 2008, AI Expert Newsletter, Open Philanthropy), la storia dell'IA a Edimburgo, due saggi di Hutchins, il memorandum di Weaver, il documento originale dell'esperimento Georgetown-IBM |

In sostanza 9 su 20 raggiunte, 10 contando quella vista e persa. In più lo scout ha trovato 20 contributi che la lista
non ha: la testimonianza di un ricercatore presente a Edimburgo nel 1972-73, l'analisi del memo di Minsky e Papert del
1971, una tesi di Edimburgo sulla controversia delle reti neurali, Minsky su Web of Stories, il saggio di Hutchins del 1996
sull'ALPAC, la critica coeva di Michie. Trova bene i documenti primari; non trova la letteratura divulgativa e le fonti
citate solo nei PDF, perché il setaccio legge i link delle pagine web e non i riferimenti bibliografici. Il setaccio si è
fermato al secondo giro (90 pagine): i contributi buoni erano quasi tutti PDF.

### A.3 Il banco di prova di Nord Stream (12-15 novembre)

Un nodo costruito da zero senza Wikipedia, misurato sulle 93 affermazioni fisse della voce inglese e confrontato con un
dossier scritto da un modello avanzato (Fable) con le sue ricerche. Con la misura alla pari (parole chiave nelle lingue
del nodo, corretta il 13 novembre): delle 93 affermazioni di Wikipedia il nodo ne copre 69, Fable 52, almeno uno dei due
74; delle 90 affermazioni di Fable il nodo ne copre 70. Le assenze vere stavano nei primi mesi del caso, nelle udienze di
Amburgo e nelle conseguenze: i doveri nuovi della catena (6.7) le hanno colmate in buona parte in un giro (24 contributi,
quasi tutti lì). Sui motori, sulle stesse ricerche: Exa 313 contributi tra i risultati (201 solo suoi), Tavily 176 (64).
**La prova pulita** (15 novembre): lo stesso caso avviato dalla sola domanda («Chi ha fatto saltare i gasdotti…»), con il
modello che scrive sotto-domande, lingue e prime ricerche, senza le fonti del nodo fatto a mano e senza Wikipedia;
quattro giri di catena, solo Exa. Risultato: 190 documenti (il nodo fatto a mano 602, in 11 giri); delle 93 affermazioni
di Wikipedia ne copre 54 (a mano 69, Fable 52, almeno uno dei due 68); delle 90 di Fable 62 (a mano 70). Le due versioni
coincidono su 53 affermazioni; quelle che solo il nodo a mano ha sono le dichiarazioni di parte (Cremlino, Zelens'kyj,
Casa Bianca su Hersh), le indagini e gli arresti in Germania e Polonia, i dettagli tecnici dei crateri e delle cariche,
l'ONU. Costo: 0,62 dollari la catena, 0,70 le due misure. In sostanza: un nodo nato da solo arriva in quattro giri al
livello del dossier di Fable; servono più giri, o una catena che chieda esplicitamente le posizioni delle parti, per
arrivare al nodo seguito a mano. Mancava la strada Telegram (l'avvio non scriveva le ricerche per Telegram): aggiunta.
Due giri in più con i doveri nuovi della catena (sentire ogni parte con le sue parole; non ricercare due volte invano lo
stesso documento) e con il piano che riprova quando riscrive ricerche già fatte (al quinto giro su 59 proposte 30 erano
ripetute: per questo le ricerche calavano da 30 a 4): 247 documenti, Wikipedia 57 su 93 (prima 54), Fable 64 su 90
(prima 62), circa 0,25 dollari. Restano fuori soprattutto le indagini e gli arresti in Germania e Polonia, le
dichiarazioni di Kyiv e della Casa Bianca, i dettagli tecnici.
Due giri che seguono le fonti del nodo (i link nei loro testi, strada `fonti`; i documenti che descrivono come prova,
`node_refs.py` dopo ogni giro, strada `riferimenti`, e quelli non trovati passati al piano): 314 documenti, circa 0,55
dollari. Poi la misura corretta: le parole delle affermazioni ora anche nelle lingue dei nodi (tedesco, svedese, danese,
polacco, russo, ucraino), le stesse per i due nodi, perché fatti che il nodo aveva in pagine tedesche o svedesi venivano
contati assenti. Con la misura corretta: nodo a mano 75 affermazioni di Wikipedia su 93, nodo nato dalla sola domanda
68 (Fable 52). La distanza scende da 15 a 7; ognuno ha affermazioni che l'altro non ha (il nodo a mano 14, quello dalla
domanda 7). Il passaggio sui documenti citati ha elencato circa 1.000 riferimenti ma ne ha cercati pochi (budget speso
nella lettura). Separati i due budget (lettura e ricerca, i documenti decisivi per primi) e rifatto: dei 1.306
riferimenti 388 erano già nel nodo, 241 trovati e confermati (149 passati al giudice nel giro dopo), 642 non trovati
e passati al piano; un giro solo ha portato 65 contributi. Il nodo nato dalla sola domanda arriva a 72 affermazioni di
Wikipedia su 93 (il nodo fatto a mano 75), circa 1,15 dollari in tutto per la prova. Seguire le fonti è il passo che ha
reso di più: da adottare nell'aggiornamento settimanale.

### A.4 Giudizio e indicazioni (8-15 novembre)

- **Che cosa vale**: la raccolta allargata (GNews e le fonti in prova: 42 Matrici invece di 27), le pagine citate (la
  copertura del dibattito), Brave nello scout, il giudizio (costa poco e trova molto più della ricerca a mano), il
  setaccio a due giri.
- **Che cosa rende poco, da potare se serve semplicità**: Semantic Scholar (limiti continui, quasi nulla di unico), la
  via web (spenta), le antenne dentro lo scout (da zero a un candidato per nodo: valgono per la copertura, non per i
  nodi), la ricerca per parole chiave su OpenAlex, `resolve` (96 siti, 4 feed), il terzo giro del setaccio.
- **Per la profondità storica**: tenere accesa Wikipedia (è la mappa già fatta: 17 delle 20 fonti d'oro vengono da lì) e
  aggiungere al setaccio i riferimenti bibliografici degli studi, risolti con OpenAlex o Crossref (gratuiti), e il grafo
  delle citazioni degli studi promossi (chi citano e chi li cita).
- **Per l'attualità**: oltre a ciò che c'è, il valore aggiunto viene dalle citazioni interne alle fonti (pagine citate,
  antenne, setaccio), dalle segnalazioni della redazione e, più avanti, da una comunità. Rifare lo scout sul nodo ogni
  settimana, giudicando solo i candidati nuovi, è il modo economico di tenerlo aggiornato.
- **CourtListener attraverso l'API** (approvata l'8 novembre, `tools/courtlistener.py`, segreto `COURTLISTENER_API_KEY`).
  robots.txt chiude tutto il sito ai programmi non nominati (`User-agent: *`, `Disallow: /`, che alla lettera comprende
  anche l'API) e nello stesso file li manda all'API («If you would like to crawl CourtListener, please contact us. We also
  have an extensive REST API»). Gli indirizzi dell'API, usati con il token dell'account e nei suoi limiti, sono l'unica
  eccezione al controllo di robots.txt; tutto il resto, compresi i PDF su storage.courtlistener.com, resta controllato.
  Quando il giudizio o la raccolta mirata incontrano una pagina di docket con il numero della voce, o una sentenza, la
  sostituiscono con il documento RECAP (testo estratto o PDF) o con il testo della sentenza. Piano gratuito: 5 richieste al
  minuto, 50 l'ora, 125 al giorno; al massimo 40 chiamate per esecuzione, ci si ferma al primo rifiuto. Token verificato l'8
  novembre (risposta 200). Le seconde copie (accesso aperto, archivio) seguono le regole della sezione 3.

## Appendice B. Diario dal 9 al 28 novembre

Le voci del diario come erano nella sezione 10 prima della riscrittura del 28 novembre (le cose da fare aggiornate
sono nella sezione 10). Contengono le indicazioni della redazione sulla forma dei nodi, le procedure provate, le
misure giro per giro.


- **Priorità della redazione (27-28 novembre): l'architettura di acquisizione ed estrazione delle fonti, con
  `ia-matematica` come laboratorio.** Obiettivo: come su Nord Stream, pari o meglio di Wikipedia sullo stesso argomento
  (il confronto con un modello avanzato è accantonato), in modo strutturale e con i costi stimati. I nodi d'attualità
  si aggiornano ogni giorno. Il formato nuovo e l'accorpamento dei moduli della delega sono rinviati.
- **Nodi a moduli:** `bolla-ia`; `delega-conoscenza` (nove moduli scritti in chat, seconda versione con «Le posizioni»;
  proposta di accorparli in sei, rinviata); `ia-matematica` (sette moduli in chat nel formato a tre parti, con il caso
  Riemann; pagina `reports/nodi/ia-matematica/nodo.html`, artefatto «Nodo IA e matematica»). Nodi precedenti nella
  forma vecchia: fair use, data center, uso dei contenuti, Nord Stream, Euromaidan.
- **Laboratorio, misura di partenza** (27 novembre, contro cinque voci inglesi di Wikipedia; file `wiki-claims-base.json`
  e `wiki-bench-base.json` del nodo): delle 127 affermazioni delle voci il nodo ne sosteneva 54, in parte 31, 4
  contraddette, 37 assenti; dei 244 riferimenti distinti ne avevamo 29. Le assenze: reazioni nominate (disputa su
  Navier-Stokes, caso Riemann), istituzioni del campo, stampa non inglese, storia prima del 2026, GitHub, X.
- **Perché l'architettura di Nord Stream era usata a metà** (scoperto il 27-28 novembre): la ricerca dei documenti
  citati si fermava in ogni catena dal 26 novembre per un riferimento scritto male (`body_links._words`, corretto) e
  la sua ricerca web passava solo da Brave, senza credito (ora Exa); i giri si fermavano a tre, lontani dal pieno; le
  ricerche erano quasi tutte in inglese; il giudice scartava le opinioni competenti; le voci social fallivano su un
  nodo nuovo. Nessuno se n'era accorto: ora ogni catena e ogni aggiornamento finiscono con un **bilancio per via**
  (`tools/chain_audit.py`, `bilancio.json`, avvisi nel workflow).
- **Aggiunto al laboratorio:** persone chiave (`tools/node_people.py`), istituzioni e reazioni nelle lingue della
  stampa del campo (dovere del pianificatore), aggiornamento quotidiano alle 05:17 UTC (`settimana.yml`, `quotidiani` in
  `registry/nodi-attivi.json`, Tavily sugli ultimi due giorni), via `chat`, `refweb=` nella catena, `wiki_bench` su più
  voci. Quattro giri profondi fatti il 27 sera (62, 52, 50, 49 contributi nuovi: non ancora saturo); in corso la ricerca
  dei 1.314 documenti citati mai cercati e la nuova misura contro Wikipedia.
- **Modelli della pipeline:** l'acquisizione usa solo DeepSeek V4.1 Flash (pianificazione circa 0,002 $ a giro, giudizio
  circa 0,0003 $ a pagina, persone 0,07 $ la prima volta); Sonnet e Opus solo nella scrittura dei moduli, nello schema
  delle stime e in `node_gaps.py`. Stima per un nodo quotidiano: circa 0,2 $ al giorno (Exa 0,06, giudizio 0,04,
  documenti citati fino a 0,07, voci 0,03), 6 $ al mese; Tavily gratuito fino a 1.500 crediti al mese.
- **GitHub Actions bloccato il 28 novembre alle 03:20 UTC** («spending limit»), ricaricato dalla redazione in
  mattinata; l'aggiornamento quotidiano delle 05:17 non è partito. Minuti di novembre circa 4.300 (escluso un'esecuzione
  annullata dell'11 novembre che il conteggio di GitHub dà per 21.516 minuti): catene profonde da 2 a 5 ore, il resto
  a minuti. **Nella stima dei costi i minuti di GitHub pesano più dei modelli**: un nodo quotidiano da 20-40 minuti al
  giorno sono 600-1.200 minuti al mese. Da fare: misurare i minuti di ogni passo nel bilancio, accorciare i passi lenti
  (lettura delle pagine, documenti citati), valutare un runner sul computer della redazione.
- **Ultimi risultati del laboratorio (28 novembre, notte):** documenti citati tutti cercati (1.942 letti, 320 proposte,
  561 già nel nodo, 977 non trovati; 60 ricerche web), tre giri con 45, 61 e 41 contributi nuovi (609 in tutto, non
  ancora saturo); il bilancio segnala che le ricerche restano in gran parte inglesi (23 su 29) nonostante il dovere
  nel pianificatore: serve un vincolo nel codice.
- **Il nodo `ia-matematica` riscritto in chat, seconda versione (28 novembre)**: otto moduli (nuovo: la disputa su
  Navier-Stokes), circa 4.700 parole, 63 fonti distinte citate nel testo con le note (100 citazioni tra i moduli); le voci del dibattito come card; gli altri
  490 contributi del nodo come card a latere sotto ogni modulo (titolo, sintesi della pipeline, link; i primi quattro
  visibili, ordinati per il punteggio del giudizio finché non ci sono voti; le copie delle fonti citate escluse).
  File: `reports/nodi/ia-matematica/chat/moduli2.py` (fonti citate per chiave, `[chiave]`, numerate dal codice),
  `build2.py` (controlli: 0 problemi), `gen_page2.py`, `nodo2.json`; pagina `nodo.html`, artefatto «Nodo IA e
  matematica». Le card a latere non sono rilette una per una: tra i siti ci sono aggregatori di dubbia affidabilità
  (serve il controllo di credibilità degli autori e dei siti).
- **Misura contro Wikipedia dopo i giri del 27-28** (stesse 127 affermazioni, `wiki-claims.json`, `wiki-bench.json`):
  sostenute da 54 a 56, in parte da 31 a 35, assenti da 37 a 34, contraddette da 4 a 2; riferimenti di Wikipedia
  trovati da 29 a 44 su 244; documenti nostri da 297 a 793 (750 assenti dalle voci). La copertura delle affermazioni
  cresce poco: le assenze sono ancora le reazioni nominate riportate da testate chiuse ai programmi (Nature, Al Jazeera,
  WSJ, Guardian, New York Times: 403 o robots) e la storia prima del 2026.
- **Autonomia per tema e registro unico (decisione della redazione, 28 novembre).** Strategia: su un tema circoscritto
  (per esempio «matematica») si cerca con le API finché portano fonti nuove, aprendo e giudicando tutti i risultati con
  una scrematura blanda e archiviando tutto ciò che è pertinente; quando le API non portano più nulla di
  significativamente migliore della ricerca proprietaria, il tema è autonomo e le API servono solo di tanto in tanto
  per scovare fonti nuove. Si fa nel tempo, man mano che nascono nodi su quel tema (non con giri a vuoto); i nodi e le
  Matrici dello stesso tema partono con le fonti già in casa. Ubik resta anche un aggregatore: il registro serve
  alle Matrici e alle card quanto ai nodi.
  Vincolo dei termini: i link delle pagine che apriamo sono nostri (archivio); la lista dei risultati non aperti no
  (Tavily e Brave vietano di conservarla; Exa da verificare sul testo originale). Per non perderli si aprono tutti
  durante l'esecuzione (`tutti` in `runs/catena.request`: `JUDGE_ALL_ENGINES`, `ARCHIVE_PERTINENT`); stima per un nodo
  approfondito circa 2,5-3 $ in più (giudizio circa 1,5 $, minuti di GitHub 1-1,5 $); prima si giudicavano 572 pagine
  su 5.474 restituite. Fatto (`ubik-corpus`): `registry/temi.json` (sette temi proposti da Claude, da confermare;
  regola di autonomia: quota dei contributi nuovi trovati solo dalle API sotto il 10% per tre giri di fila);
  `tools/registro.py` (registro unico per tema: ogni fonte una volta, con temi, pagine per archivio, nodi, modo di
  raccolta; per tema fonti, pagine, autonomia; `registry/registro.json`, `reports/fonti/registro.md`; alla fine di
  ogni catena e aggiornamento; per ora una vista: i raccoglitori leggono ancora i propri registri); la ricerca
  proprietaria (`tools/corpus_index.py`) ora con le pagine di tutti i nodi (174.625 documenti, circa un minuto) e
  ricerche per parole qualsiasi ordinate per pertinenza, via `home` in ogni giro (c'era nello scout ma in nessuna
  catena); misura per giro in `catena.json` (`vie_contributi`) e nel bilancio (`autonomia`). Punto di partenza: sulle
  277 ricerche del laboratorio la ricerca di casa ritrova 95 dei 609 contributi del nodo (16%).
- **Crediti (28 novembre, mattina):** OpenRouter ricaricato il 27 sera; GitHub Actions ricaricato il 28 mattina (la
  misura contro Wikipedia è ripartita); **Exa senza credito dalle 01:37 UTC del 28 (HTTP 402): gli ultimi due giri hanno
  cercato solo con Tavily; da ricaricare o da passare a un piano** (decisione della redazione); Tavily 1.290 crediti su
  1.500 (tetto nel codice 1.450); Brave senza credito (402); `SEC_USER_AGENT` creato (EDGAR risponde).
- **Costi a regime (28 novembre).** Con 2-3 nodi nuovi al giorno le quote gratuite non contano: Tavily 0,008 $ a
  credito oltre i 1.000 gratuiti (piani 0,005-0,0075), Exa 7 $ ogni 1.000 ricerche a listino (circa 3 osservati),
  GitHub 0,006 $ al minuto (runner sul computer della redazione 0,002 dal 1° marzo 2026). Prima dei tagli: nodo nuovo
  (ricerca della pipeline, scrittura in chat) circa 8-9 $, aggiornamento quotidiano circa 15-17 $ al mese per nodo;
  60-90 nodi al mese, 500-800 $. **Tagli decisi dalla redazione: due su cinque.**
  (1) *Un motore per ricerca, il secondo come complemento* (`_complement` in `tools/scout.py`). Misura sulle 238
  ricerche fatte dal laboratorio con entrambi i motori: insieme 459 contributi; solo Exa 365, solo Tavily 199; la
  scelta migliore possibile di un motore per ricerca 384, a caso 330. I contributi in più di Tavily sono sparsi su ogni
  tipo di ricerca: il motore non si sceglie dal tipo. Funziona Exa per primo e Tavily solo quando dei 20 risultati di
  Exa al massimo 8 sono pagine nuove per il nodo: 88 ricerche Tavily su 238, 425 contributi su 459 (meno 7%).
  `SEARCH_ROUTING=entrambi` torna ai due motori, `SEARCH_COMPLEMENT_MAX` cambia la soglia.
  (3) *Ricerche adattive* (`adapt` in `tools/entity_rounds.py`): dal Nord Stream c'era lo stop a saturazione (meno di
  `min=` contributi nuovi), ma le ricerche per giro restavano fisse; ora, nella stessa esecuzione, un giro ha il doppio
  delle ricerche che hanno portato un contributo nuovo nel giro prima (`ricerche_fruttuose` in `catena.json`), almeno
  8 e un terzo di `q=`, al massimo `q=`.
  Restano fuori: (2) prima le vie gratuite (la redazione: le lacune degli strumenti gratuiti sono sistematiche e non si
  misurano senza fare davvero le ricerche con tutti); (4) minuti di GitHub e (5) due livelli di profondità, per il
  futuro. Il bilancio conta ora le ricerche per motore e dà l'allarme quando un motore si ferma; i documenti citati
  passano al motore successivo quando uno è senza credito.

**Prossimi passi, 28 novembre mattina**

1. Finire il laboratorio: leggere la nuova misura contro Wikipedia (ripartita il 28 mattina) e misurare il primo giro
   con il complemento tra i motori e le ricerche adattive; il vincolo sulle lingue nel codice (23 ricerche su 29 in
   inglese); altri giri fino al pieno, dopo la ricarica di Exa; le parti
   come ancore (canali ufficiali delle istituzioni seguiti ogni giorno); termini GitHub dalle persone e dai progetti
   chiave; controllo di credibilità degli autori (il caso Nielsen); misura ripetuta dopo una settimana di aggiornamenti.
2. Fatta il 28 novembre (vedi 0.4); da decidere con la redazione che cosa entra nel testo e che cosa resta a latere,
   e se i siti delle card vanno filtrati per credibilità. In origine: la riscrittura del nodo `ia-matematica` da parte di Claude in chat, con le fonti nuove:
   più divulgativa, sulla falsariga di Wikipedia ma senza esagerare nella lunghezza; moduli divisi con delicatezza;
   voci del dibattito come card; contributi distinti tra quelli nel testo (con le note) e quelli a latere (card con
   titolo, sintesi, link; nel modulo i primi per un criterio dichiarato, gli altri accessibili).
3. Autonomia per tema: qualche giro sul nodo della matematica con `tutti` per farsi un'idea (dopo la ricarica di Exa);
   la redazione conferma temi e soglia; poi i raccoglitori passano uno alla volta al registro unico (prima i siti, poi
   autori e canali, infine i topic delle Matrici); per ogni nodo nuovo, il tema e la misura di autonomia.
4. Un esperimento di nodo costruito in chat con l'abbonamento della redazione, accanto allo stesso nodo costruito
   dalla pipeline, misurati entrambi contro Wikipedia, con i costi (argomento da scegliere con la redazione).
5. Il controllo di aderenza frase per frase anche per il testo scritto in chat.
6. Il sito vero e proprio: prima il modello dei dati (nodo, modulo, passaggio, fonte o card, proposta di modifica,
   commento, voto, utente), poi un prototipo in sola lettura generato dai file dei nodi.

- *Su che cosa si lavora: il nodo come studio.* La redazione vuole nodi che emergano dal dibattito tra i più
  competenti di un ambito e che diano risultati paragonabili a una ricerca originale, scegliendo le questioni dove Ubik
  fa la differenza. Tre domande proposte: per molti matematici la ricerca non ha più senso? I modelli evoluti possono
  dirsi coscienti? La bolla dell'IA è destinata a scoppiare? Si è partiti dalla bolla (`ubik-corpus/reports/nodi/bolla-ia/`),
  con il massimo di automatismo.
- *Che cosa ha detto la redazione sulla forma* (in ordine): le etichette «accertato/conteso» sono giudizi del modello,
  meglio una forma descrittiva che dia il peso di documenti e fonti, con un giudizio solo in casi limitati di forte
  evidenza; i resoconti lunghi del modello forte (A/B/C) troppo lunghi, fitti di dati non essenziali e poco
  aggiornabili; quelli brevi ancora no; il prototipo a nove nuclei in tabelle «troppe tabelle»; la direzione giusta è
  quella dei **moduli** («matrici di nodo»): ogni nucleo un paragrafo discorsivo con le fonti dentro, la sintesi che
  emerge dalla somma delle parti, tabelle standardizzate con una grafica propria, una modularità trasversale con le
  Matrici. Il prototipo a moduli (24 novembre) «è la base giusta»: piacciono i numeri delle note colorati per tipo di
  fonte (potrebbero diventare punti di discussione o di modifica della comunità: ipotesi), l'eredità dei vecchi nodi
  dell'esploratore («Da notare», «Manca», l'interesse delle fonti); la grafica rischia di essere un formato che Claude
  propone di default. Indicazione del 24 sera: testo più divulgativo ma non didascalico (riferimento Wikipedia senza
  l'intenzione enciclopedica), ogni nucleo un resoconto esaustivo, i dati in sequenza presentati con una formula di
  confronto non dispersiva.
- *Il prototipo a moduli.* `ubik-corpus/reports/nodi/bolla-ia/prototipo-moduli.html` (scritto a mano da Claude dal
  materiale della pipeline; pubblicato anche come artefatto «Nodo bolla AI»). Ogni modulo: sotto-domanda, tesi in
  grassetto (le tesi in fila fanno la sintesi d'apertura), paragrafo con note numerate colorate per tipo di fonte che
  si aprono su una scheda (chi, tipo, interesse, che cosa dice, passaggio verificato, link), striscia della composizione
  delle fonti per tipo, «Da notare», «Manca», Matrici collegate; in apertura la mappa delle nove strisce; in fondo
  previsioni attribuite, metodo, conflitto d'interessi. Accanto alla pagina: `moduli-strisce.json` (composizione
  delle fonti per nucleo) e `moduli-materiale.txt` (il materiale verificato per nucleo da cui sono scritti i paragrafi).
- *Fatto il 24 sera.* (1) La bolla con le vie social che aveva Nord Stream (`runs/catena.request` con `routes=` e
  `social_voices`, nuovi il 24): 26 voci (23 Bluesky, 3 Mastodon, 0 Telegram; 12 dello stesso autore, Ed Zitron, contate
  come una voce), poi due giri su Bluesky, Hacker News, OpenAlex, link segnalati e fonti delle fonti: 440 pagine
  giudicate, contributi da 386 a 442 (Bluesky 11 su 25 giudicate, OpenAlex 21, snowball 44), meno di 0,10 $ in tutto.
  Il primo lancio si era fermato perché il giudizio stimato (0,30) superava il tetto (0,25): con molti candidati il
  tetto va alzato. (2) Seconda versione dei moduli, sullo stesso file e artefatto: testo divulgativo (i termini tecnici
  spiegati nella frase), resoconti più completi, un riquadro «a confronto» per i dati in serie (barre sulla stessa
  scala, periodo e fonte riga per riga, valori negativi e intervalli), le voci social separate dalle fonti («Nel
  dibattito»), le previsioni divise per posizione. Le strisce ora contano le fonti per parole chiave
  (`ubik-corpus/.design/proto/material.py`, locale).
- *25 novembre, notte: i moduli scritti dalla pipeline* (`tools/node_modules.py`, modo `moduli=NODO models=…
  [nuclei=…]` di `runs/judge.request`; nuclei in `reports/nodi/NODO/moduli-nuclei.json`). Per ogni nucleo il codice
  sceglie fino a 24 contributi che lo toccano (documenti e istituzioni prima) e le voci social (al massimo due post per
  autore); il modello scrive tesi, paragrafi con le fonti dentro, un riquadro di confronto, «Da notare», «Manca», voci;
  il codice controlla ancore e numeri. Indicazioni della redazione nel prompt: un pizzico più divulgativo, un po' di
  contesto per ogni nucleo. Prima prova sulla bolla: DeepSeek 0,008 $ (121 numeri, 4 non trovati nelle fonti citate, uno
  attribuito alla società sbagliata), Sonnet 0,59 $ (123, 3), Opus 1,16 $ (87, 0; il più attento alla provenienza delle
  cifre). DeepSeek va chiamato senza ragionamento e con risposta JSON (prima tornava vuoto); Opus ha ricevuto 402 da
  OpenRouter su due moduli e li ha scritti al secondo lancio. Le quattro versioni (a mano, aggiornata con più contesto, e
  i tre modelli) sono alla cieca in `reports/nodi/bolla-ia/moduli-cieco/`, la chiave in `moduli-auto/chiave-cieca.json`,
  in attesa del giudizio della redazione. Se nessun modello soddisfa: integrare un modello forte nella pipeline con un
  flusso stabile e dedicato, sostenibile se i nodi non sono troppi (indicazione della redazione). Idea annotata, da non
  sviluppare ora: ogni nucleo somiglia a una Matrice e potrebbe avere una sua indipendenza nel feed.
- *25 novembre, mattina: le stime ripulite.* La redazione ha notato che i moduli mettono insieme cifre che misurano
  cose diverse, per frammentarietà e parzialità delle fonti; mia classifica dichiarata in conflitto d'interessi: Opus,
  Sonnet, la versione a mano, DeepSeek (che scrive che le stime «convergono»). Nuovo passaggio `tools/node_estimates.py`
  (modo `con_stime` di `runs/judge.request`): tutte le pagine del nucleo, senza il tetto di 24 fonti, e gli originali
  elencati in `reports/nodi/NODO/originali-NUCLEO.txt` (per la bolla: Sequoia, Bain, J.P. Morgan, Apollo, Damodaran;
  Gartner risponde 403 e non si aggira), ogni stima in schede uguali (chi la fa, valore, che cosa misura, ambito,
  orizzonte, rendimento, originale o ripresa, frase esatta), tenuta solo se la frase è nella pagina e il numero nella
  frase, riunita per autore; il riquadro lo costruisce il codice con le sole stime annue di settore e di gruppo; il
  «calcolo di Ubik» applica il rapporto di un autore al capitale indicato da un altro. Sul nucleo dei ricavi necessari:
  51 pagine, 162 stime verificate, 0,014 $; il testo di Sonnet ora è ordinato per domanda (chi deve incassare, entro
  quando, con quale rendimento) e misura la distanza dai ricavi di oggi (`moduli-cieco/necessari-stime-ripulite.html`).
  Da fare: estrazione con i campi in italiano, il calcolo con rapporti da studi (Wachter) più che da analisi, poi gli
  altri nuclei. Regola nel prompt: mai «trilioni».
- *25 novembre, il metodo reso strutturale e il nodo intero rifatto.* `tools/node_estimates.py` per ogni nucleo: uno
  schema delle grandezze da confrontare (modello forte), le cifre di tutte le pagine del nucleo estratte contro lo schema
  (modello economico, verificate dal codice), una ricerca per ogni autore noto solo di seconda mano sul suo stesso sito
  (Exa; trovate per esempio le pagine di Goldman Sachs; Gartner e il Substack di GeometricInvestor rispondono 403 e si
  lasciano), il calcolo di Ubik solo da un rapporto vero (tra 0 e 5 dollari per dollaro). Nel riquadro il modello
  sceglie le righe tra le cifre verificate e il codice prende i valori, scarta le righe di un'altra grandezza e calcola
  la quota coperta (barra chiara: quanto servirebbe; scura: quanto c'è con lo stesso ambito; accanto le due cifre e la
  percentuale). Costi del nodo: estrazione 0,45 $ (2.112 pagine lette in nove nuclei, 1.808 cifre), scrittura Sonnet
  1,08 $, Opus 2,19 $; 6 moduli su 18 tagliati a 5.000 token, ora 9.000 e tre tentativi. Pagine:
  `moduli-cieco/nodo-opus.html`, `nodo-sonnet.html`. Da fare: i nuclei e le loro parole scelti dalla pipeline (oggi
  sono quelli scritti a mano), le grandezze che si ripetono tra nuclei (i ricavi necessari compaiono anche in chip,
  adozione, stabilità), i campi in italiano, la riga «Manca» che diventa una ricerca mirata, l'aggiornamento per
  impronta dei soli moduli con fonti nuove.
- *26 novembre, notte: il nodo sulla delega della conoscenza* (proposto dalla redazione; `runs/domande/delega-conoscenza.txt`).
  Quattro catene su tutte le vie; 225 pagine buone, quasi tutte studi; 25 voci social. Correzioni lungo la strada:
  `q=` letto da solo (con `subq=5` i giri pianificavano 5 ricerche invece di 30), caratteri surrogati dei PDF puliti
  prima della scrittura (riferimenti e archivio fallivano), il pianificatore salta i file vuoti. Nuovi passaggi:
  `tools/node_nuclei.py` (i nuclei li sceglie la pipeline: 9, tutti tenuti), lo schema di ogni nucleo esclude le
  grandezze degli altri, `tools/node_gaps.py` (la riga «Manca» diventa ricerca del giro successivo, modo `lacune`).
  SEC EDGAR: il codice usa il segreto `SEC_USER_AGENT` (da creare dalla redazione in GitHub, Settings → Secrets and
  variables → Actions); senza, salta EDGAR e lo annota. **Esauriti:** il credito OpenRouter (60 $ caricati, 59,56 usati;
  402 dopo il primo modulo), il credito Exa (402) e il tetto mensile di Tavily: le catene passano da Brave
  (`engines=brave`). Per questo, e come prova dell'idea della redazione, gli altri otto moduli li ha scritti Claude in
  chat nello stesso formato, controllati dal codice della pipeline (`reports/nodi/delega-conoscenza/chat/`, pagina
  `nodo.html`).
- *27 novembre: le opinioni argomentate sulla delega della conoscenza.* Delle 221 fonti del nodo una sola era
  un'opinione: le vie accademiche (OpenAlex, citazioni a catena, riferimenti) erano le sole attive, i motori web senza
  credito. Claude ha scritto 15 ricerche su saggi, interviste ed editoriali di persone competenti
  (`ricerche-manca.json`); con le 15 del pianificatore, le stesse 30 ricerche sono state fatte prima su Exa poi su
  Tavily (`replay=110:140`, giudice solo sulle pagine nuove): Exa 74 contributi nuovi (7 opinioni, 30 analisi), Tavily
  34 in più oltre a Exa (2 opinioni, 15 analisi, forte sulla matematica), 9 trovati da entrambi; giudice 0,11 $.
  Errori lungo la strada: il giro 8 non aveva interrogato nessun motore perché `routes=` escludeva la via della ricerca
  web, che nel codice si chiama ancora `brave` (in `routes=` va scritto `brave`); il primo confronto è stato rifiutato
  dal giudice per un tetto troppo basso (`budget=0.18` contro una stima di 0,47). Il tetto di Tavily nel codice era 900
  e fermava Tavily con credito residuo. EDGAR risponde dopo aver tolto gli a capo dal segreto (`InvalidHeader`).
  Fatto lo stesso giorno: in `tools/node_modules.py` un terzo delle fonti di ogni nucleo va ad analisi e opinioni
  (prima le opinioni finivano in «altro», ultime). Seconda versione del nodo scritta in chat
  (`reports/nodi/delega-conoscenza/chat/moduli2.py`, `build2.py`, `gen_page2.py`): ogni modulo si apre con «Le
  posizioni», chi sostiene che cosa e con quali argomenti, e i dati vengono dopo, ridotti; tre riquadri invece di otto.
  Le fonti nuove hanno passaggi copiati dalla pagina archiviata e ritrovati dal codice parola per parola; escluse le
  pagine di dubbia autenticità (un'intervista dichiarata «ricostruzione editoriale»). Da fare: filtrare le copie e i
  siti di riassunti; portare il blocco delle posizioni nella pipeline automatica (`PROMPT` di `node_modules.py`).
- *27 novembre: il nodo sull'IA e la matematica* (chiesto dalla redazione, nato dal modulo sulla matematica del nodo
  sulla delega; `runs/domande/ia-matematica.txt`, catena con tutte le vie, Exa e Tavily, voci social). Prima stesura
  scritta in chat dalle fonti del nodo sulla delega (`reports/nodi/ia-matematica/chat/`): sei moduli nel formato chiesto
  dalla redazione, **contesto** (spiega che cosa è successo, il modello ha più iniziativa), **fatti** (ancorati a studi
  e fonti primarie), **dibattito** (le posizioni raccontate e, dentro ciascuna, le citazioni letterali delle voci, saggi
  o social, al posto del blocco separato «Nel dibattito»). Ogni passaggio e ogni citazione ritrovati parola per parola.
  Proposta per il nodo sulla delega, da decidere con la redazione: da nove a sei moduli (apprendimento e competenze;
  lavoro; matematica e verifica, breve, con rimando al nodo dedicato; scienza fatta dagli agenti; dipendenza da pochi
  sistemi; previsioni), con i disaccordi distribuiti nei dibattiti di ciascun modulo.
- *27 novembre, pomeriggio: perché l'acquisizione non trovava da sola ciò che la redazione ha trovato per caso.* Tre
  cause misurate sul nodo sull'IA e la matematica. (1) **Il giudice scartava le opinioni competenti**: il saggio di
  Tao e colleghi «Egoless Mathematics» aveva 4,5 punti (sotto 5) perché ogni studio prende un punto per il tipo e
  un'opinione zero; ora analisi e opinioni pesano 0,8 e `reband` ricalcola i punteggi (9 e 8 contributi in più, nessuno
  perso). (2) **Le voci social del primo giro sono fallite** perché il nodo non aveva ancora la scheda: la catena la crea
  prima degli strumenti delle voci. (3) **Le notizie in divenire**: la catena pianifica dalla domanda del nodo, non dagli
  ultimi giorni; il caso Riemann (20-27 novembre) è entrato solo con le ricerche scritte da Claude
  (`ricerche-manca.json`). Da fare: (a) un giro di aggiornamento periodico per i nodi con un caso aperto, che cerchi
  per nomi e fatti degli ultimi giorni; (b) seguire i canali delle persone chiave del nodo (blog, Mastodon, GitHub),
  con `author_channels.py`; (c) un controllo di credibilità degli autori (affiliazione verificabile su OpenAlex o ORCID,
  istituti di una sola persona, chi dichiara di aver risolto più problemi del millennio): un articolo di J. L. Nielsen,
  che la redazione segnala come non attendibile, era entrato tra i contributi del nodo sulla delega; (d) una sezione
  «Letture» nei nodi per i saggi lunghi, che il dibattito può solo riassumere.
- *27 novembre, sera: il laboratorio dell'acquisizione (nodo ia-matematica).* Decisione della redazione: prima
  l'architettura di acquisizione ed estrazione, poi il formato (accorpamenti e formato nuovo rinviati); i nodi
  d'attualità aggiornati ogni giorno; obiettivo, come su Nord Stream, pari o meglio di Wikipedia e di un modello
  avanzato sullo stesso argomento, in modo strutturale, con i costi stimati.
  **Misura di partenza** (`wiki_bench.py` ora legge più voci: `wikiq=en:A|en:B|…`; cinque voci inglesi: Mathematics
  and artificial intelligence, Alpöge's proof of the Riemann hypothesis, List of mathematical discoveries made with
  artificial intelligence, Navier–Stokes priority controversy, Millennium Prize Problems). Documenti: 244 riferimenti
  distinti, 29 anche nostri; noi 297 documenti, 273 assenti dalle voci. Affermazioni: delle 127 delle voci il nodo ne
  sostiene 54, in parte 31, ne contraddice 4, non ne copre 37; delle nostre 150 scoperte 123 non sono nelle voci.
  Le assenze: le reazioni nominate alla disputa su Navier-Stokes (Clay Institute, AMS, Sarnak, Córdoba, Yau,
  matematici tedeschi), quelle su Riemann (Saha, Marcus, LeCun, Nuccio, Bloom), la storia prima del 2026 (AlphaTensor,
  nodi, cap set, AlphaEvolve); tra i riferimenti mancati GitHub 21, X 15 (non raggiungibile), arXiv 15, Clay 11.
  **Fatto**: (1) le persone chiave (`tools/node_people.py`, `reports/nodi/NODO/persone.json`): un modello economico
  legge ogni pagina archiviata e ne elenca le persone con un ruolo; chi è citato da due fonti o ne ha scritte due è una
  persona chiave, e il pianificatore cerca le sue parole più recenti, anche sui suoi canali (prima lettura: 248
  pagine, 188 persone, Tao 54 fonti, Alpöge 53, Buzzard 32; 0,07 $); nella catena prima di ogni giro, con l'archivio
  dopo ogni giro; (2) il dovere del pianificatore di sentire le istituzioni del campo e le reazioni nominate, nelle
  lingue della sua stampa; (3) l'**aggiornamento quotidiano** (`settimana.yml`, ogni giorno alle 05:17 UTC; nodi in
  `registry/nodi-attivi.json` → `quotidiani`, impostazioni in `quotidiano`): un giro, Tavily solo sugli ultimi due
  giorni (`SEARCH_SINCE`, `start_date`), Exa senza finestra per le pagine senza data, le vie del nodo. Prima prova
  ferma al pianificatore: credito OpenRouter esaurito (HTTP 402).
  **Da fare**: le parti come ancore (i canali ufficiali delle istituzioni del nodo seguiti ogni giorno); i termini
  GitHub dalle persone e dai progetti chiave; il controllo di credibilità degli autori; il confronto con un dossier
  scritto alla cieca da un modello avanzato in un'altra chat (`textbench=`); poi la misura ripetuta dopo una settimana
  di aggiornamenti.
  **Stima dei costi per nodo quotidiano** (dai consumi misurati): pianificazione 0,002 $ a giro; persone 0,07 $ la
  prima volta, poi meno di 0,01 al giorno; giudizio circa 0,0003 $ a pagina (120 candidati, 0,04); riferimenti fino a
  0,07; voci circa 0,03; Exa 20 ricerche, circa 0,06 $; Tavily 20 crediti (gratuiti fino a 1.500 al mese, quindi al
  massimo due nodi quotidiani senza pagare). In tutto circa 0,2 $ al giorno, 6 $ al mese per nodo; la misura contro
  Wikipedia 0,06 $; il dossier del modello avanzato, nell'abbonamento della redazione, nulla.
- *28 novembre, tarda mattina: autonomia per tema e registro unico.* Domanda della redazione: le fonti raggiunte dalle
  API sono tutte acquisite? No: 572 pagine giudicate su 5.474 restituite, le liste non conservate per i termini d'uso.
  Strategia decisa e primo codice nella sezione 0.4. Da fare: confermare temi e soglia; i raccoglitori sul registro unico;
  i termini di Exa; le card dei siti poco credibili.
- *28 novembre, mattina: il nodo della matematica riscritto e la misura.* Sezione 0.4. Da fare: le reazioni nominate
  dalle testate chiuse ai programmi arrivano solo da rassegne (Post-Cutoff): cercare le stesse parole in fonti
  leggibili (comunicati delle istituzioni, blog degli autori, agenzie); la storia prima del 2026 come sotto-domanda.
- *28 novembre, mattina: i costi a regime e due tagli.* Domanda della redazione: quanto costeranno (a) un nodo da
  zero con la pipeline, (b) un nodo da zero con la ricerca della pipeline e la scrittura in chat, (c) l'aggiornamento
  quotidiano; correzioni della redazione alle prime stime: i minuti di GitHub vanno contati, il runner proprio non è
  gratuito, nel nodo in chat la ricerca resta alla pipeline, a 2-3 nodi al giorno le quote gratuite non contano.
  Stime e tagli nella sezione 0.4 («Costi»); fatti i tagli 1 (complemento tra i motori, misurato sui dati del
  laboratorio) e 3 (ricerche adattive). Scoperto: Exa senza credito dalla notte, senza allarme (corretto il bilancio).
  La misura contro Wikipedia, bloccata alle 03:20 dal limite di GitHub, rilanciata a mano dopo la ricarica.
- *Fare un nodo in chat (idea della redazione, 26 novembre: usare l'abbonamento per i passaggi di giudizio).* La
  pipeline fa ricerca, giudizio, nuclei, estrazione delle cifre e controlli (pochi decimi di dollaro); in chat si
  scrivono i moduli. Procedura provata: (1) catena con `bootstrap` da `runs/domande/NODO.txt`; (2) `runs/judge.request`
  con `moduli=NODO nuclei_auto con_stime lacune` (o il solo modello economico); (3) in chat, per ogni nucleo, il
  materiale compatto (`reports/nodi/delega-conoscenza/chat/build.py` mostra come si assemblano fonti S, cifre E e
  voci V come fa `tools/node_modules.py`); (4) i moduli in `moduli.py` nel formato della pipeline; (5) `build.py`
  esegue `check()` e `chosen_box()` e scrive `moduli-auto/chat-claude.json`; (6) la pagina e l'artefatto. Da fare: un
  registro dei nodi generato dalla pipeline.
- *Credito OpenRouter (25 novembre).* Era finito (49,70 $ usati su 50; consumo della chiave nel mese 36,79 $); la
  redazione ha ricaricato. Il saldo si legge con `saldo_openrouter` in `runs/judge.request`.
- *Aperto con la redazione.* Un indirizzo email di contatto per lo User-Agent di SEC EDGAR (la via delle istituzioni
  riceve 403 senza), da salvare come segreto; se mettere `bolla-ia` tra i nodi attivi del giro settimanale.

**Fatto di recente**

- 22-24 novembre: **il nodo sulla bolla, dalla domanda allo studio** (`ubik-corpus`):
  - *forma descrittiva* della bozza (`tools/light_node.py`, `forma=descrittiva` in `runs/light.request` o
    `UBIK_FORMA`): punti con citazioni a favore e contro, tipo di fonte, interesse, peso, un giudizio solo per i tipi
    che giudicano; previsioni attribuite, raggruppate per posizione, con l'orizzonte solo se dichiarato; controllo sì/no
    di ogni citazione; un passaggio finale riscrive peso e stato sulle citazioni sopravvissute;
  - *sotto-domande*: a parità di spesa 8 sotto-domande danno 61 affermazioni di Wikipedia su 93 (37 piene), 5 ne
    danno 64 (44): si resta a 3-5 e si investe nel seguire le fonti (`UBIK_SUBQ`, `subq=`);
  - *la data di oggi ai planner* (`node_pick.py`, `entity_rounds.py`): le ricerche dicevano 2024 e 2025;
  - *la via delle istituzioni* (`path_istituzioni` in `tools/scout.py`): ultimi 10-K e 10-Q su SEC EDGAR delle società
    nominate in almeno tre pagine, ricerche ristrette a banche centrali, FMI, BIS, OCSE, uffici statistici e
    autorità; EDGAR risponde 403 senza un contatto nello User-Agent (aperto);
  - *ricerca approfondita* come Nord Stream (quattro giri, prima i documenti citati): pagine giudicate da 470 a 841,
    buone da 233 a 386, documenti primari da 26 a 71, 20 pubblicazioni istituzionali (BIS, FMI, BCE, Banca
    d'Inghilterra, Fed, Banca d'Italia, INSEE, BEA, ESMA, ONS, Commissione); circa 0,12 $ di giudizio. 570 pagine
    archiviate in `corpus/targeted/bolla-ia/`, 359 siti nel registro (353 approvati, 96 con feed raccolto ogni giorno),
    132 autori (19 in prova);
  - *strumenti dello studio*: `tools/figures.py` (cifre nel testo), `tools/node_genealogy.py` (genealogia delle cifre
    chiave: valore esatto più contesto), `tools/node_report.py` (resoconto del modello forte con controllo per codice
    che ogni numero stia nelle fonti citate; versioni A/B/C alla cieca, chiave a parte; forma compatta a blocchi con
    impronta, per aggiornare solo i blocchi le cui fonti cambiano; `resoconto=` in `runs/judge.request`);
  - *elenco di riferimento automatico*: `tools/competence.py` (seguito e citazioni da parte delle voci, citazioni nei
    nodi, OpenAlex, pagine verificate, ruolo dichiarato; l'attenzione a parte; `reports/bacino/competenza-ia.json`);
    da correggere: distinguere esperto, parte e cronista, misurare le relazioni tra voci, il peso di Bluesky;
  - *banco dei modelli* (`tools/model_bench.py`) e fornitore di DeepSeek con ripiego (sopra);
  - *workflow*: quando il rebase fallisce sui registri condivisi, l'ultimo tentativo tiene le righe di `main`
    (23 novembre: una catena aveva perso il nodo per un conflitto).

**Fatto di recente**

- 21 novembre: **bilancio delle fonti in prova dopo due settimane** (attività programmata del 7 novembre;
  `ubik-corpus/reports/fonti/bilancio-prova-2026-11-21.md`, gratuito). 101 fonti dei tre registri in prova: per ciascuna
  raccolti dal 7 novembre, testi, pertinenza all'IA per codice, ingresso nelle Matrici della settimana del 2 novembre
  (l'unica con tutte le fonti), uso nei nodi. Proposte: 20 da promuovere (BBC, Scientific American, Semafor, CNBC,
  Futurism, Pew, Authors Alliance, FAI, Publishing Perspectives, CCIA; i Studiosi dei nodi, arXiv cs.AI e cs.LG; EUR-Lex,
  Press corner, AI Security Institute, Hugging Face, DeepMind, NVIDIA, Google) perché hanno dato contributi ai nodi o
  pezzi alle Matrici; 2 da correggere (Microsoft AI blog senza voci; OpenAI notizie con 1.200 voci e nessun testo); le
  altre 79 in prova. Promuovere il feed conta perché il giornale legge solo gli approvati: nella settimana del 9
  novembre nessuna di queste fonti vi è entrata, anche quando il sito era già approvato in `siti.json`. La misura non
  dice ancora nulla delle testate italiane e dei feed di tutto il sito, arrivati dopo la settimana del 2 novembre. La
  misura di Brave prevista con il bilancio non si ripete: Brave è accantonato dal 13 novembre. In attesa: l'applicazione
  delle promozioni (delega a Claude) e, per misurare le fonti nuove, un giornale di confronto con tutte le fonti su una
  settimana (circa 1 dollaro, decisione della redazione).
- 15 novembre: **giornale della settimana dal 9 novembre** (936 articoli, 23 Matrici, 1,09 dollari: regole 7, data
  center ed energia 9, economia 5, lavoro e diritto d'autore 1 ciascuno) e **prova pulita di Nord Stream** (sezione 8):
  dalla sola domanda, in quattro giri, 54 affermazioni di Wikipedia su 93 (a mano 69, Fable 52). Correzioni: il primo
  giudizio di un nodo nuovo ha un tetto suo (`first=`, 0,50 dollari: il primo lancio era stato rifiutato a 0,37 su
  0,30); un nodo avviato dalla domanda riceve anche le ricerche per Telegram.
- 15 novembre: **quello che si è fatto a mano su Nord Stream, ora per ogni nodo attivo, ogni settimana**. Già
  automatici: la catena con i doveri nuovi (tutta la storia, testo integrale), le strade verso i tribunali UE, Telegram
  e gli articoli segnalati dalle testate, le voci da Bluesky, Mastodon e Telegram con l'altra parte, l'archivio. Aggiunti
  oggi all'aggiornamento settimanale: i documenti su cui poggiano le fonti (`node_refs.py`: sentenze, rapporti, leggi,
  CourtListener, link nel testo) e le novità della settimana nella bozza del nodo (`light_node.py update`). Tetto della
  settimana portato a 4 dollari (massimo teorico 3,5 per quattro nodi a due giri; la prima settimana reale è costata
  0,66). Restano fuori dall'automatico: la misura contro Wikipedia e Fable (è un banco di prova, non serve a ogni
  nodo), la nascita dei nodi nuovi (rinviata ai criteri nuovi di scelta), le decisioni sulle novità (Claude, nelle
  sessioni, per delega) e l'accensione del calendario (redazione).
- 14 novembre: **delega della redazione a Claude**. Le fonti da esaminare sono troppe per la redazione: Claude decide
  in autonomia su fonti, documenti, novità dei nodi, canali e voci, e porta alla redazione solo i casi più dubbi.
  Confermate e registrate nei nodi le 140 decisioni provvisorie di Claude sui documenti (fair use, data center,
  Maidan, coinvolgimento americano, weight space); restano alla redazione le 17 proposte di nodo dalle Matrici, perché
  la scelta dei nodi è rinviata allo studio sui criteri e sul linguaggio. La redazione può ribaltare ogni decisione
  nell'esploratore.
- 14 novembre: **voci più equilibrate, voci da Telegram, novità nei nodi**. (1) Le voci dai social cercano l'altra
  parte: dopo il primo passaggio una chiamata legge le posizioni tenute, nomina le parti non ancora sentite e scrive le
  ricerche brevi per trovarle; i loro post passano dagli stessi filtri, il giudice sa quale parte si cerca (40% del
  budget riservato; le stesse ricerche vanno alla ricerca a testo di Mastodon). Data center: 5 voci nuove da economisti,
  legislatori e proponenti (Hicks, Newsom, Dingell, Samaras, Zandi), prima quasi tutte contrarie. (2) Voci da Telegram
  (`tools/telegram_voices.py`): solo canali approvati di giornalisti, analisti, OSINT e testimoni; testate come fonti,
  istituzioni e canali di Stato come documenti di parte, propaganda fuori; almeno 40 parole, 5.000 visualizzazioni e 50
  reazioni dall'anteprima pubblica. Su Nord Stream ancora nessuna: i due canali adatti non ne parlano. (3) Errore
  corretto: la classificazione dei canali scambiava il paese per un legame di Stato, e le testate russe in esilio o di
  opposizione (Astra, The Insider, Glasnaya, Agentstvo) risultavano media di Stato; ora il legame vale solo per enti
  ufficiali, media di Stato e propaganda statale; 33 canali riclassificati (2 centesimi). (4) Bozze aggiornate con le
  novità da rivedere: data center 40, fair use, uso dei contenuti e Nord Stream 8 ciascuno.
- 13 novembre: **Mastodon, strutturale** (`tools/mastodon.py`, `tools/mastodon_voices.py`, `registry/mastodon-istanze.json`,
  `registry/mastodon-canali.json`). Niente ricerca centrale e niente ricerca libera senza account: si usano le interfacce
  pubbliche (profili, feed RSS, hashtag, elenco degli account di un'istanza, contesto di un filo), con robots.txt e con
  la scelta degli utenti (un account `noindex` o non ricercabile resta fuori). Tre parti, automatiche: (1) istituzioni:
  gli account delle istanze governative (social.bund.de, social.overheid.nl), garantiti dall'istanza e quindi
  primari; attivi negli ultimi 90 giorni e con almeno 20 post: 81 in prova (Bundesgerichtshof, ministero del digitale,
  Bundesverwaltungsgericht, garante di Berlino, CBS, Logius…), 1.614 post alla prima raccolta, ogni giorno dopo;
  (2) autori: l'account Mastodon di un autore approvato, dalla biografia di Bluesky, da un ponte Bluesky-Mastodon o
  cercandolo per nome (stesse regole di Bluesky; i casi dubbi alla revisione del modello): Schrems, Koomey, Radsch;
  (3) voci per hashtag scelti dal modello dalla domanda del nodo (salvati nella scheda del nodo), letti su 12 istanze,
  con gli stessi filtri di Bluesky (seguito più basso: 10, 30 senza competenza dichiarata): prima prova 5 voci
  sull'uso dei contenuti e 6 sul fair use (Peter Suber, heise online…), 3 centesimi. Lo scout legge i post raccolti;
  nell'esploratore ogni voce dice la sua rete. Gira ogni giorno con siti e autori e ogni settimana con i nodi. Con un
  account Mastodon nostro si potrebbe usare anche la ricerca nei post che gli autori hanno reso ricercabili (pronta:
  parte quando esistono i segreti MASTODON_TOKEN e MASTODON_INSTANCE). Decisione della redazione, stesso giorno: le
  testate tra le voci contano come fonti (il giudice dice chi parla: persona, testata, istituzione; il post di una
  testata manda il suo articolo allo scout, strada `segnalati`, `reports/scout/NODO/segnalati.json`); tolta una voce
  fuori tema (i termini d'uso di X nel nodo sul fair use) e detto al giudice che un argomento vicino non basta.
- 13 novembre: **canali Telegram approvati in automatico** (`tools/telegram_channels.py`, `registry/telegram-canali.json`),
  istituzionali e non (decisione della redazione: su una guerra video, testimonianze e geolocalizzazioni stanno spesso
  solo lì; il rumore è alto, quindi soglie strette e etichette, non esclusioni). Candidati: i canali che i canali seguiti
  inoltrano o citano (letti a ogni raccolta e a ogni ricerca, `registry/telegram-candidati.json`), i link t.me delle
  pagine del corpus, i post giudicati contributo. Si esamina un canale citato da almeno 2 fonti distinte: anteprima
  pubblica (robots.txt e riserva TDM), almeno 1.000 iscritti e 10 post, poi una chiamata sul titolo, la descrizione e
  gli ultimi post (istituzione, testata, giornalista, analista, osint, testimone, aggregatore, propaganda, spam; di chi;
  Stato; se porta materiale verificabile): spam e aggregatori fuori, il resto «in prova» con le etichette. «Primario»:
  un'istituzione il cui canale è citato da un sito governativo; i post dei canali primari, osint e testimoni diventano
  candidati essi stessi (il giudice li legge; dei video il sistema legge solo il testo intorno). I canali approvati
  entrano nella raccolta ogni 12 ore e nella ricerca dei nodi. Prima Telegram cercava solo nel primo scout di un nodo:
  ora anche nei giri della catena e in quelli settimanali (Nord Stream, primo scout: 330 candidati, 9 contributi, tra
  cui il comunicato della Procura federale tedesca). Primo giro: 112 canali citati dai 12 seguiti, 14 sopra la soglia,
  12 in prova (ministero della Difesa russo, Comitato investigativo, amministrazione di Volgograd, polizia della regione
  di Kyiv, 1° corpo «Azov» della Guardia nazionale, Zakharova, Astra, Baza, Shot, Rybar, Milinfolive), 2 aggregatori
  anonimi esclusi; 0,7 centesimi. «Primario» solo quando l'istituzione garantisce il canale: un sito governativo lo cita,
  la descrizione nomina un dominio governativo, o il sito dell'istituzione rimanda al canale (non basta dirsi
  «ufficiale»; il link al registro di Roskomnadzor non conta): per ora la sola polizia di Kyiv. Squilibrio da seguire:
  i canali seguiti sono per un quarto russi di Stato, e inoltrano soprattutto canali russi. Da fare: voci da Telegram
  con visualizzazioni e reazioni, come per Bluesky.
- 13 novembre: **controllo dell'acquisizione automatica, tre difetti corretti**. (1) Lo scout non leggeva i feed dei
  siti e degli autori approvati (circa 14.000 voci, salvate una per riga, che la strada del corpus saltava): la raccolta
  funzionava ma nessuno la usava; ora le legge (fair use: voci dal corpus da 44 a 284, 17 dai feed; uso dei contenuti
  da 0 a 31). (2) Nei nodi avviati in automatico i termini sono frasi lunghe che non comparivano mai alla lettera: ora
  una frase di tre o più parole vale quando tutte le parole sono nel testo. (3) Il confronto con Fable cercava le sue
  affermazioni nei nostri documenti con le sole parole italiane (quelle di Wikipedia avevano le parole in più lingue):
  rifatto alla pari, le affermazioni di Fable coperte dal nodo passano da 53 a 70 su 90 (20 assenti; 17 solo sue,
  prima 32); su Wikipedia noi 69, Fable 52, almeno uno dei due 74 su 93. La decisione del BGH era nel nodo per intero
  (testo tedesco e traduzione inglese), la misura non la trovava. Le assenze vere: i primi mesi (2022-2023: procura
  svedese, Säpo, lettera all'ONU, accuse russe al Regno Unito), le udienze di Amburgo, le conseguenze (sanzioni UE,
  ricorsi di Nord Stream 2 AG, governo tedesco). Per queste: il piano della catena ha due doveri nuovi (coprire tutta la
  storia della questione, fase per fase; cercare il testo integrale dei documenti che il nodo ha solo come comunicato o
  riassunto) e lo scout una strada nuova, `atti`: i numeri di causa nei documenti del nodo, risolti nelle banche dati
  ufficiali (Corte di giustizia UE: EUR-Lex dal numero CELEX; tribunali federali tedeschi: rechtsinformationen.bund.de,
  spento perché il suo robots.txt rifiuta i programmi). Prova su Nord Stream con i doveri nuovi (un giro, solo Exa):
  24 contributi nuovi (il giro settimanale ne aveva dati 13), quasi tutti nelle lacune: la chiusura dell'indagine
  svedese, il rapporto di Nord Stream AG sui crateri, gli studi sismici, il voto ONU sulla bozza russa, la sentenza
  inglese sull'assicurazione, le risposte del governo tedesco al Bundestag, le testimonianze al processo di Amburgo
  (BKA, sommozzatore della Bundeswehr), le foto della marina danese.
  Voci dai social: una voce non può ripetere una posizione già tenuta; chi non dichiara una competenza entra con criteri
  più stretti (decisione della redazione: deve dimostrare di più): il post deve portare qualcosa di verificabile (un
  documento, cifre, date, nomi, un racconto di prima mano con dettagli) e avere un seguito almeno triplo (60);
  nell'esploratore è segnato «senza competenza dichiarata». Da fare:
  l'equilibrio delle voci (sui data center quasi tutte contrarie: il pubblico di Bluesky pende da una parte; cercare con
  i termini e gli attori dell'altra parte).
- 13 novembre: **confronto dei motori e proiezione dei costi** (sezione 7): Exa principale, Tavily nella quota gratuita,
  Brave accantonato; stima delle due fasi, anche con 100 topic.
- 13 novembre: **l'aggiornamento settimanale dei nodi d'attualità, senza mano** (`tools/weekly.py`,
  `.github/workflows/settimana.yml`, `registry/nodi-attivi.json`). Le ricerche che Claude lanciava nelle sessioni le
  lancia il sistema, con gli stessi strumenti. Per ogni nodo attivo (fair use, data center, uso dei contenuti, Nord
  Stream; i nodi storici restano fuori, si costruiscono meglio con un modello avanzato): la catena in modalità
  settimanale (il piano cerca prima ciò che è successo dall'ultimo giro, poi ciò che è ancora scarno; Exa e Tavily nei
  tetti mensili; si ferma quando un giro porta meno di 5 contributi), le voci dai social, l'archivio delle pagine buone.
  Poi una volta: siti e autori approvati per criterio, canali dei nuovi autori, revisione dei canali quasi trovati fatta
  dal modello come la facevo io (sì: seguito; no: scartato; incerto: resta per Claude, 8 alla volta), feed dei nuovi
  siti. Regola nuova sugli autori: un controllo per autore approvato, ancora vivo e attivo? «no» lo rende «storico»,
  tenuto ma non seguito (Lighthill). Le voci dai social ricompongono i fili: un post seguito da risposte dello stesso
  autore diventa un testo solo, e i filtri si applicano al filo intero. Spesa: prima di partire si confronta il massimo
  possibile della settimana con un tetto (3 $; oggi al più 2,6 $ per quattro nodi a due giri); se non ci sta, resta fuori
  il nodo aggiornato più di recente. Il calendario (sabato) parte solo con `automatico: true` nel registro, che spetta
  alla redazione accendere: finora le esecuzioni a pagamento partivano solo da una richiesta. Le voci dai social sono
  nell'esploratore, sezione separata da resoconti e documenti; entrano anche i due nodi sperimentali (uso dei contenuti,
  Nord Stream, quest'ultimo come «banco di prova»).
  Prima settimana (13 novembre, a mano, un giro per nodo, solo Exa perché Tavily è quasi al tetto di novembre):
  contributi nuovi 36 fair use, 46 data center, 37 uso dei contenuti, 13 Nord Stream; voci dai social 11, 32, 10, 4,
  di cui 37 su 57 sono fili di più post; 68 siti approvati; Lighthill passato a «storico»; costo circa 0,66 $. La
  revisione dei canali fatta dal modello, provata sulle 18 voci già riviste da Claude: 16 uguali, 2 «incerte» (restano
  a Claude), nessun canale scartato da Claude accettato dal modello. La prima esecuzione aveva perso tutto al
  salvataggio (una cartella mancante): corretto, e le ricerche perse aggiunte al contatore dei motori. Le voci ora si
  sommano di settimana in settimana. Da fare: rifare la bozza leggera dei nodi quando la settimana porta molti
  contributi (oggi i contributi entrano nell'archivio e nel giudizio, non nel testo del nodo); accendere il calendario.
- 12-13 novembre: **un nodo scelto dalle Matrici e avviato senza intervento** (`tools/node_pick.py`, `nodepick` in
  `runs/week-refs.request`): per le prime 10 storie della graduatoria che non sono già nodi, il modello giudica se
  dietro l'evento c'è un dibattito che i documenti possono decidere, e ne scrive la domanda a quel livello; si sceglie
  profondità × punteggio. Scelta: i termini di Meta sull'uso dei contenuti per l'IA, riportati alla domanda sulla
  liceità dell'addestramento senza consenso (GDPR, autorità, tribunali). Domanda, sotto-domande, lingue e prime
  ricerche scritte dal modello; scout senza Wikipedia, catena con il solo Tavily: 51, poi 207 contributi in tre giri;
  bozza leggera su fonti primarie (EDPB, noyb, DPC, ANPD, tribunale tedesco).
- 13 novembre: **le pagine e i siti raggiunti dalle ricerche si tengono** (`tools/archive_node.py`, `tools/sites.py`,
  `.github/workflows/sites.yml`). Ogni pagina giudicata contributo o copertura è archiviata con il testo (recuperate
  1.273 pagine degli otto nodi, 54 non più leggibili). Approvazione automatica dei siti (criterio della redazione:
  almeno un fatto nuovo verificato per un nodo; rimozione più avanti, un sito rimosso non torna): 628 approvati, 92
  candidati; 372 con un feed, 122 con la sola sitemap. Le voci dei feed (11.976 alla prima raccolta, poi ogni giorno)
  vanno nell'indice del corpus che lo scout interroga per primo; nel giornale entrano con un criterio rigido e
  provvisorio (sito con almeno due fatti verificati, termine dell'IA nel titolo, al più 40 a settimana), mai escluse
  per sempre. Exa e Tavily al posto di Brave; tetti mensili 3.000 e 900.
- 13 novembre: **autori approvati in automatico e i loro canali** (`tools/authors.py`, `tools/author_channels.py`).
  Criterio stretto e modificabile: una persona (nome e cognome) con almeno 2 pagine che portano un fatto nuovo
  verificato, su 2 nodi o in 3 pagine, entra «in prova» (23 al primo giro); istituzioni e redazioni passano dai siti.
  Canali cercati da soli: OpenAlex per gli studiosi, Bluesky (cognome nel nome del profilo, ente nella biografia per i
  nomi comuni), pagine d'autore con feed, Substack con il cognome nell'indirizzo (una ricerca Tavily per autore): 17
  canali seguiti in automatico. Quello che serve una mano (newsletter solo email, pagine senza feed) va in
  `reports/fonti/autori-da-aggiungere.md` con il link esatto (3 voci). X e LinkedIn annotati, non chiesti: non li
  possiamo leggere. Da rivedere: autori storici (Lighthill) e qualche canale vero perso per prudenza (Schrems su
  Bluesky).
- 13 novembre: **canali quasi trovati rivisti a mano** (`reports/fonti/canali-da-rivedere.md`, 8 alla volta, da Claude
  nelle sessioni: accettati Schrems, Atkinson, Michal; scartati gli omonimi) e **voci dai social da qualsiasi account**
  (`tools/social_voices.py`, `voci=NODO` in `runs/sites.request`): ricerche brevi su Bluesky (termini del nodo, ricerche
  della catena tagliate a quattro parole, altre lingue), poi quattro filtri: almeno 25 parole proprie (un post ne tiene
  circa 50), seguito di almeno 20 (mi piace + 2×condivisioni + 2×citazioni), account con nome, biografia, 6 mesi, 50 post,
  100 follower e follower almeno metà dei seguiti, e il giudice (aggiunge una posizione, un argomento o una competenza?).
  Primo giro utile: Nord Stream 641 post, 5 voci (CORRECTIV, Brian Finucane di Crisis Group, David Puente di Open, Notes
  from Poland); nodo delle Matrici 476 post, 11 voci (Johnny Ryan di ICCL, Abeba Birhane, Nitasha Tiku del Washington
  Post, Simon McGarr, Nieman Lab); 6 centesimi. Per i post degli autori approvati il seguito si misura sulla media
  dell'autore. Fili di post e voci nell'esploratore: fatti (sopra).
- 12 novembre: **confronto con Wikipedia** (`tools/wiki_bench.py`, `bench=NODO` in `runs/week-refs.request`). Nodo
  nuovo sul sabotaggio Nord Stream costruito da zero, senza Wikipedia, senza ancore scelte a mano; solo alla fine letti i
  riferimenti delle voci in cinque lingue (en, it, de, sv, da: 429 distinti). Noi: 197 documenti, 20 in comune per
  indirizzo o titolo, 45 testate in comune. Wikipedia ha molta più stampa (401 contro 163) e le inchieste che hanno
  aperto la pista ucraina (Zeit, WSJ, Spiegel), che noi troviamo ma non possiamo leggere (robots.txt, 403), più i
  documenti dell'ONU, della NATO e del Bundestag. Noi abbiamo gli studi (18 contro 2: sismica, metano, infrasuoni) e i
  comunicati di chiusura delle indagini svedese e danese del 2024, che le voci non linkano. Costo circa 1,6 dollari
  (204 ricerche Brave, di cui 85 sprecate da un giro fallito). Limite del confronto: conta i documenti, non le risposte.
  Poi il **confronto per risposte** (`tools/wiki_claims.py`, `claims=NODO`; 15 centesimi): delle 93 affermazioni delle
  voci inglese, tedesca e italiana, i nostri documenti ne sostengono 35, in parte 18, ne contraddicono 1, non ne
  coprono 39 (stima per eccesso: la ricerca dei passaggi tra otto lingue manca ancora alcune cose che abbiamo).
  Mancano soprattutto le inchieste giornalistiche sulle tesi (navi russe e americane, Červins'kyj, CIA, Hersh dopo il
  2023), le prese di posizione istituzionali (NATO, ONU, Putin) e le conseguenze (riparazioni, forza maggiore).
  Al contrario, 59 delle nostre 89 scoperte verificate non sono nelle voci: 20 da studi, 13 da analisi, 21 da stampa.
  Lacune viste dal nodo da solo (`tools/node_gaps.py`: attori senza voce, affermazioni senza fonte propria,
  sotto-domande povere; 38 lacune, 76 ricerche): 31 contributi in più, ma copertura delle stesse 93 affermazioni
  invariata (50 contro 53: dentro il rumore della misura, che con più documenti in gara cambia i passaggi scelti).
  Terzo termine, il dossier di Fable (modello avanzato con ricerca, stesso prompt di domande;
  `tools/text_bench.py`): copre 48 affermazioni di Wikipedia contro le nostre 50, insieme 66 su 93; delle sue 90
  affermazioni noi ne copriamo 40, Wikipedia 33, 39 sono solo sue (soprattutto il processo di Amburgo e la parte
  giudiziaria); dei suoi 97 link, 7 sono anche nostri e 8 di Wikipedia. Tre strade quasi indipendenti.
  Correzione: i confronti «a affermazioni fisse» del mattino riestraevano l'elenco (il percorso del file era tagliato
  nel comando); i numeri dentro lo stesso giro restano validi, quelli tra giri no. Diagnosi delle fonti di Fable: 90
  delle sue 97 non erano mai arrivate tra i nostri candidati (61 da siti mai visti). Da qui la **ricerca a catena per
  nomi e numeri** (`tools/entity_rounds.py`, `runs/catena.request`): a ogni giro il modello legge i contributi e scrive
  le ricerche successive (persone, tribunali, numeri di causa, atti, nella lingua dei documenti); scout su Brave e web,
  giudizio delle sole pagine nuove, stop sotto 5 contributi nuovi. Nord Stream, quattro giri da 30 ricerche: contributi
  da 120 a 212 (13, 30, 30, 19 a giro; non ancora a saturazione), circa 1,2 dollari. Sulle stesse 93 affermazioni
  (davvero fisse): copertura da 53 a 62; Fable 45; insieme 69 su 93. Delle 90 di Fable ne copriamo 46 (prima 40).
  Ancora mia la partenza del nodo (domanda, sotto-domande, primo piano di ricerca) e gli esempi nelle istruzioni del
  giro: da rendere neutri e automatici prima di una prova pulita.
  Brave esaurito (402) il 12 novembre: 10 dollari in due giorni, quasi tutti per un errore (a ogni giro si aggiungevano
  le traduzioni dei vecchi piani, circa 280 ricerche in più). Corretto (`SCOUT_OWN_GAPS`, `SCOUT_OUTLETS`), e un
  contatore mensile con tetto per motore (`data/search-usage.json`). Motori nuovi: **Exa** (ricerca per significato) e
  **Tavily**, scelti con `engines=` nella richiesta della catena, anche insieme. Confronto sulle stesse 118 ricerche:
  contributi nuovi Exa 101 (77 solo suoi), Tavily 64 (40), in comune 24; ritrovati dei 212 già nel nodo: 78 e 61.
  Catena migliorata (istruzioni neutre, metà delle ricerche alle sotto-domande povere, riprese delle pagine non
  leggibili): 454 contributi, conseguenze da 40 a 67, saturazione al terzo giro. Copertura delle 93 affermazioni: 65
  dopo Exa e Tavily, 64 dopo la catena (la misura perde precisione con quasi 600 documenti: dà per assenti cose che il
  nodo ha, come le chiusure delle indagini svedese e danese); Fable 44; insieme 72. Delle 90 di Fable ne copriamo 50.
  **Misura più precisa** (`tools/wiki_claims.py`): parole pesate per rarità, copie offerte una volta, 16 passaggi
  letti prima di dire «assente», campione di 150 scoperte per la direzione inversa; e il **richiamo della misura**: 40
  frasi che sappiamo nel nodo ritrovate 40 su 40 (prova facile: frasi originali, non parafrasi). Con la misura nuova,
  stesse 93 affermazioni: noi 68 (73%), Fable 51, insieme 74 (80%); delle 90 di Fable noi 53, Wikipedia 35, 32 solo sue.
  I numeri delle misure precedenti non si confrontano con questi (la misura nuova alza tutti).
- 11 novembre: **i link dentro le fonti e la ricerca web come ultima strada.** Il registro teneva solo i link del
  riassunto del feed: metà degli articoli recenti, e tutte le pagine prese dalle citazioni, ne erano senza. Ora ogni
  pagina scaricata tiene i link del testo con le parole su cui stanno (`tools/body_links.py`), e un riferimento descritto
  prova prima il link che gli corrisponde (autore, ente, titolo, cifre nelle parole o nell'indirizzo), qualunque sito sia.
  Ultima strada, solo con indizi forti (chi l'ha pubblicato più un titolo o una cifra): una ricerca Brave, di cui si
  tiene solo il documento scelto (`web=N` nella richiesta). Prova su data center e fair use, fonti rilette: proposte da
  20 a 92 e da 32 a 93; 102 ricerche web (circa mezzo centesimo l'una) hanno trovato il documento in 70 casi. Restano
  errori da decidere: pagine che riassumono l'originale prese per l'originale (il sondaggio NBC, alcuni articoli di
  giornale) e lo stesso documento proposto per più riferimenti.
- 11 novembre: **sentenze citate e riferimenti di passaggio.** Le sentenze citate dalle fonti si cercano anche in
  CourtListener (per numero di citazione, altrimenti per nome delle parti) e, trovate, si leggono per intero: prima
  passavano solo dagli indici accademici, che non le contengono (Google v. Oracle, citata da due fonti del fair use, non
  era stata trovata; 29 sentenze su 34 «non trovate»). Nella stessa chiamata che conferma il documento, il modello dice
  se la fonte lo usa sulla questione del nodo o lo nomina di passaggio (esempio, sfondo, altro tema): quelli di passaggio
  restano registrati ma non diventano proposte. La redazione: un articolo divulgativo non si esclude in quanto tale;
  si esclude ciò che è fuori tema. Nella nota catalogata, `natura`: primaria, secondaria o mista (lettura del modello,
  non verificabile nel testo).
- 11 novembre: **atti scelti dai fascicoli delle cause** (`tools/dockets.py`, `dockets=NODO` in
  `runs/week-refs.request`): per ogni fascicolo citato nel nodo, una ricerca RECAP per tipo d'atto (pareri e sentenze,
  ordinanze, dichiarazioni e perizie di esperti, trascrizioni, memorie di terzi, citazioni, giudizio sommario); tenuti
  solo i testi di almeno 80 parole che non sono atti di procedura (sigilli, ammissioni, proroghe, cause collegate...).
  Fair use, due fascicoli: 51 chiamate, 37 documenti, 13 sostanziali (il parere sulla deposizione, le dichiarazioni di
  Feamster, Waehrer, Malhotra, Gratz, memorie e risposte alle citazioni). Gratis, ma lento: una chiamata ogni 12,5
  secondi, 125 al giorno. Solo cause americane; nell'esploratore, pagina del nodo, «Atti delle cause del nodo».
- 11 novembre: **graduatoria delle storie candidate a nodo** (`tools/node_ranking.py`, `mode=graduatoria` in
  `runs/matrix-nodes.request`): le Matrici delle settimane raggruppate in 55 storie, ciascuna misurata gratis
  (persistenza, testate indipendenti tolte le riprese, documenti, voci, lingue, divergenza) e, per le prime 15, giudicata
  dal modello (posta in gioco, valore aggiunto di un nodo; 0,6 centesimi). Pesi modificabili nel file. Nell'esploratore,
  pagina del Topic, con la decisione provvisoria di Claude per le 11 che non sono già un nodo: aprire al livello 1 le
  regole sull'IA negli Stati Uniti dopo le midterm, le conclusioni Szpunar sugli editori, l'opt-out dall'addestramento
  (con dentro il caso dei termini di Meta), i licenziamenti attribuiti all'IA (Microsoft, Canva); non ora le altre.
- 11 novembre: **schede discordi**: 14, di due tipi. Strutturale (11): il nodo nomina chi parla (l'autore, l'ente, la
  parte), il feed chi pubblica; ora la scheda ha `autore` e `testata` distinti, e le date diverse di un giorno o meno
  precise e le sezioni della stessa testata non contano come discordanze. Descrizioni diverse dello stesso autore (5):
  corrette con `tools/schede.py`. Restano 0. La nota catalogata è adottata dalle settimane dal 9 novembre.
- 11 novembre: **newsletter nei riferimenti descritti**: tutte quelle della settimana, anche fuori dalla selezione,
  lette più a fondo. Rendono poco: 26 newsletter nelle due settimane, 23 riferimenti, uno trovato; i testi raccolti
  dalla casella non sono tagliati, ma molte sono anteprime brevi (mediana 380 parole, sette su 32 sono di Politico).
- 11 novembre: **audizioni** (`tools/hearings.py`): trascrizioni e testimonianze da GovInfo per i riferimenti ad
  audizioni del Congresso; salta finché manca la chiave gratuita (api.data.gov, segreto `GOVINFO_API_KEY`). Pochi casi
  nelle due settimane (16 riferimenti che nominano commissioni o audizioni, non tutti audizioni).
- 11 novembre: **nota catalogata** (in prova, `NOTE_EXTRA=1`, `prompts/daily-v5/nota-extra.txt`): nella stessa chiamata
  della nota, i riferimenti descritti, le cifre chiave, i nomi di persone e organizzazioni e le testate a cui l'articolo
  attribuisce la notizia, ciascuno con il segno «nel testo» messo dal codice. Due prove su 50 articoli della settimana
  del 2 novembre (11 centesimi in tutto): la versione estesa costava il 70% in più della nota; quella asciutta il 31%
  (0,02 centesimi ad articolo, circa 0,30 dollari a settimana), con cifre ritrovate nel testo 124 su 134, nomi 364 su
  367, testate 30 su 31, riferimenti 37 contro i 46 della lettura separata. Sostituisce la lettura separata dei
  riferimenti (circa 0,43 dollari a settimana): il saldo è un piccolo risparmio, con cifre, nomi e testate in più per ogni
  articolo. `tools/week_refs.py` prende i riferimenti dalla nota quando ci sono. Da adottare per le settimane nuove
  (non si rifanno le vecchie): si lancia con `nota-ricca` nella richiesta del giornale.
- 11 novembre, notte: **altre strade verso le fonti**, ciascuna provata su una settimana o su due nodi.
  - **Originali delle riprese** (`tools/originals.py`): un articolo che attribuisce la storia a un'altra testata
    («secondo Bloomberg», «laut The Verge»), l'originale cercato tra le pagine di quella testata nei quattro giorni
    prima, confermato dal modello. Settimana del 2 novembre: 273 attribuzioni, 79 con candidati, 22 originali trovati (anche
    tra lingue: un articolo tedesco che riprende The Verge, uno italiano la BBC), 2 centesimi; nell'esploratore
    «Riprende:», e 7 Matrici dicono quante loro fonti riprendono un'altra fonte della stessa Matrice. Gli originali che
    mancano sono soprattutto di Bloomberg, New York Times, Reuters, Wall Street Journal, Financial Times.
  - **Documenti su cui poggiano le fonti dei nodi** (`tools/node_refs.py`). Fair use: 143 documenti
    descritti dalle sue fonti, 8 già nel nodo, 17 documenti nuovi trovati e confermati (sentenze e atti delle cause, amicus di EFF e
    Wikimedia, i paper di Creative Commons e Open Future); 20 febbraio: 92 descritti, 23 già nel nodo (un buon controllo
    del nodo), 4 trovati (tre versioni accademiche di Katchanovski e un lavoro su Odesa). 13 centesimi per i tre nodi. Le
    proposte sono nella pagina del nodo, con la decisione provvisoria di Claude (10 da far entrare, 11 da lasciare fuori).
    Poi altri tre nodi, leggendo prima le fonti senza testo nel corpus (restano in `corpus/targeted/NODO/fonti/`): data
    center 16 documenti nuovi (i due rapporti del Lawrence Berkeley National Laboratory, l'atlante del Dipartimento
    dell'Energia, i sondaggi Gallup e Heatmap, il rapporto E3, il tracker dei referendum, il white paper di Koomey
    sull'acqua), spazio dei pesi 4 (i log degli autori, uno studio su arXiv), coinvolgimento americano 2 fuori tema. In
    tutto 43 decisioni provvisorie di Claude (21 da far entrare, 22 da lasciare fuori), circa 0,35 dollari.
  - **La catena intera** per una settimana con una richiesta (`mode=tutto`): sulla settimana del 26 ottobre, 7 centesimi
    (i riferimenti erano già letti): 44 documenti in più dallo scout dei riferimenti, 5 originali, 8 lavori di sfondo; gli
    studi e documenti discussi passano da 26 a 71, quelli nelle Matrici da 4 a 8.
  - **Bibliografia dei documenti trovati** (`tools/biblio.py`, OpenAlex, gratuito): settimana del 2 novembre, 75
    documenti, 28 in OpenAlex, 746 riferimenti, 32 lavori citati da almeno due documenti (co-citati: agenti, rischi,
    benchmark), 19 documenti con citanti recenti. Da decidere come usarla: le co-citazioni come fonti di sfondo dei nodi,
    i citanti come repliche.
  - **Istituzioni e siti citati dalle fonti** (`reports/fonti/istituzioni-candidate.md`): i siti dei documenti
    confermati non ancora nei registri e le istituzioni nominate da almeno tre testate (Goldman Sachs, Gartner, Apollo,
    McKinsey, Wood Mackenzie, Öko-Institut, Tech Oversight Project…). Nessuna fonte aggiunta: l'elenco va alla redazione,
    con il bilancio delle fonti in prova del 21 novembre (fatto: `reports/fonti/bilancio-prova-2026-11-21.md`).
- 10 novembre: **segnalazioni** (`tools/segnalazione.py`, workflow `segnalazione.yml`: un testo in
  `runs/segnalazioni/`). Il testo non diventa una fonte (se ne tiene l'impronta): il modello elenca i riferimenti che
  descrive, il codice li cerca nell'indice del corpus e dice dove sono usati, poi in OpenAlex e arXiv. «Trovato» solo con
  un segno forte (cifra, titolo, nome inventato), altrimenti «possibile». Prima prova (un post su Facebook): 3 trovati, 4
  possibili, 0,2 centesimi; l'«epistemia» (Quattrociocchi e altri, arXiv 2512.19466) non arriva: serve lo scout. Il cuore
  (`analyze`) è separato dall'ingresso, per il riquadro dell'esploratore e poi del sito.
- 10 novembre: **studi discussi** (gratuito, nel modello): uno studio del corpus della ricerca, o una pagina di studio tra
  le pagine citate, linkato, citato per numero arXiv o per titolo dagli articoli, newsletter, post e canali della
  settimana; nell'esploratore per settimana e nelle Matrici che lo citano. Resa: 8 e 23 studi nelle due settimane, quasi
  tutti con una sola fonte e fuori dalle Matrici. Gli articoli citano gli studi descrivendoli più che linkandoli: da qui
  i **riferimenti descritti** (`tools/week_refs.py`, workflow `week-refs.yml`), un passo a parte per non toccare le note
  e le Matrici già fatte. Si leggono solo gli articoli che nominano uno studio, un rapporto, un sondaggio (417 e 721
  nelle due settimane); il modello elenca i riferimenti (814 e 1.311), il codice cerca il documento tra gli studi e le
  fonti primarie del corpus (non tra gli altri articoli, che lo riprendono), un secondo passo del modello conferma che
  il candidato è proprio quel documento. Senza la conferma, la gran parte dei «trovati» erano pagine con la stessa cifra o
  lo stesso benchmark. Risultato: 33 e 57 documenti confermati; gli studi discussi passano da 8 e 23 a 26 e 55, quelli
  nelle Matrici da 2 a 4 e 7 (le conclusioni dell'avvocato generale della Corte di giustizia, citate da cinque fonti; la
  citazione dei quotidiani contro OpenAI). Costo: 0,71 dollari per leggere, 0,15 per confermare, più 0,5 persi in un
  primo giro fermato prima di salvare (corretto: ora si salva prima). D'ora in poi, circa 0,3-0,5 dollari a settimana.
  Restano «solo riprese» i riferimenti il cui documento non è nel corpus. Lo **scout dei riferimenti**
  (`tools/ref_scout.py`, workflow `ref-scout.yml`) li cerca dal gratuito al più caro: i link dell'articolo che li
  descrive, poi OpenAlex e arXiv per studi e benchmark; il modello conferma il candidato. Prova sulla settimana del 2
  novembre: 528 riferimenti presi in esame, 304 senza alcun candidato, 224 confermati o respinti, 43 trovati (34 dai link
  degli articoli, 9 da OpenAlex), 6 centesimi. Il terzo passo, Brave per i rapporti senza titolo né link degli
  articoli nelle Matrici, era da decidere dopo il bilancio di Brave del 21 novembre, che non si è fatto perché Brave è accantonato: resta da decidere se usare Exa per quel passo.
- 10 novembre: **dalle Matrici ai nodi** (`tools/matrix_nodes.py`, workflow `matrix-nodes.yml`, su richiesta). Una
  chiamata per Matrice (almeno tre pezzi da due testate) chiede se le fonti si dividono su qualcosa che un nodo
  deciderebbe o mapperebbe; il codice tiene un lato solo se le sue citazioni sono quelle verificate dei pezzi. Prime due
  settimane: 41 Matrici lette, 3 centesimi, 17 divergenze, raggruppate per domanda in 15; 6 proposte di nodo (forza 4-5,
  non già un nodo), con la decisione provvisoria di Claude nell'esploratore (aprire il nodo o no): un punto per il nodo
  dei data center (i conti discordi delle misure locali alle midterm), un nodo unico sui licenziamenti attribuiti all'IA
  (Proton, Microsoft, Canva), un nodo sull'opt-out dall'addestramento (il token, robots.txt, il codice dell'UE); no al
  rinvio dei termini di Meta. Le altre divergenze restano sulla loro Matrice (spesso cifre riportate in modo diverso:
  utili anche a correggere le card).
- 10 novembre: **un documento, un pezzo** (primo passo del formato comune). Il modello unisce le copie dello stesso
  documento a indirizzi diversi (14: stesso articolo con un titolo nuovo nell'indirizzo, la stessa pagina in un'altra
  lingua, arXiv v1); ogni pezzo sa dove è usato (`usato_in`) e l'esploratore lo mostra accanto a ogni fonte («anche in»
  un nodo o una Matrice, «stesso documento»), con i nodi collegati tra loro (il 20 febbraio e il coinvolgimento
  americano condividono la nota dell'ONU, l'USAID e il coinvolgimento tre fonti). La selezione settimanale prende un
  articolo per documento (15 copie nella settimana del 2 novembre, quasi tutte di t3n). `tools/doc_ids.py` è comune a
  giudizio, proposte, modello e selezione.
- 10 novembre: **Telegram**, approvato dalla redazione: 12 canali pubblici ucraini e russi in prova
  (`registry/telegram-probation.json`), letti dall'anteprima pubblica `t.me/s/` (robots.txt assente, nessuna riserva TDM),
  fino a 160 post per canale a giro; si tengono solo i post dei gruppi Euromaidan e IA, cercati in ucraino e russo.
  Prima raccolta: 1.650 post letti, 22 tenuti. «майдан» è anche il nome comune della piazza: il gruppo Euromaidan chiede
  il contesto (2013-2014, nomi propri, Nuland, Janukovyč). RT in russo non ha l'anteprima pubblica: esclusa.
  Telegram è anche un **percorso dello scout** per ogni nodo: i canali approvati nelle lingue del nodo, cercati con la
  ricerca interna del canale e le parole del nodo (`telegram_terms`, scritte per il 20 febbraio e il coinvolgimento
  americano). Due giri (circa 0,7 dollari): i post sono quasi tutti notizie brevi (271 giudicati, un contributo), gli
  articoli che linkano rendono di più (5 contributi, tra cui l'inchiesta di hromadske «Кулі»). Di norma entrano solo gli
  articoli linkati; i post dove il nodo li chiede (`telegram_posts`, per i nodi d'affermazione come l'USAID).
- 10 novembre: **Press corner della Commissione**, approvato con EUR-Lex: il feed (50 voci) filtrato su IA e digitale; il
  testo intero viene dal servizio che la pagina stessa legge. La sala stampa del Parlamento risponde con un controllo
  anti-robot: esclusa, non si aggira; i testi approvati arrivano già dall'avviso EUR-Lex (101 documenti).
- 10 novembre: le **12 decisioni sui punti** dei nodi leggeri confermate dalla redazione e registrate.
- 10 novembre: **sotto-topic Economia dell'IA** nel giornale (investimenti, ricavi, valutazioni, chip, concorrenza,
  produttività; non il singolo round o il singolo prodotto). Cambia il prompt della nota: al giro successivo le note si
  rifanno (circa 0,6 dollari per una settimana).
- 10 novembre: le **seconde copie** (pagine sparite cercate nell'Internet Archive) anche nello scaricamento dello scout,
  non solo nel giudizio; il **grafo delle citazioni** cerca per titolo quando la pagina non ha DOI (sul primo inverno
  non aveva fatto consultazioni perché nessuna pagina aveva DOI): da verificare alla prossima esecuzione.
- 10 novembre: **feed fermi**: nessuno rotto. La raccolta riesce; i blog personali pubblicano di rado.
- 10 novembre: **minuti di GitHub.** Il repository privato aveva usato il 90% dei 2.000 minuti mensili; la redazione ha
  messo un budget di 10 dollari con lo stop. Tagli: raccolta ogni 12 ore invece di 6; il controllo delle fonti in prova
  parte solo quando cambiano i file dei candidati; il giudizio fa le chiamate al modello in parallelo (4 alla volta, una
  pagina scaricata alla volta: `JUDGE_PARALLEL=calls`). Prova sulle stesse 100 pagine: 145 secondi contro 319-339 in
  sequenza, voti entro il rumore del giudizio ripetuto, nessun blocco in più dai siti; scaricare in parallelo guadagna
  solo un altro 8% e resta spento.
- 10 novembre: **le decisioni nell'esploratore.** Ogni proposta e ogni novità si accetta o si rifiuta con il motivo
  (registro condiviso della pagina, scrive solo chi la modifica); Claude propone una decisione provvisoria, anche con
  correzioni (catena, posto, testo, autore, data), e la redazione la conferma o la ribalta con il proprio motivo; nel nodo
  entrano solo quelle confermate o ribaltate (`tools/record_decisions.py`, che le scrive in `decisioni.json` e nel nodo).
  Primo passaggio sui quattro nodi: 75 proposte e novità, 28 da accettare (lette le pagine prima), 47 da rifiutare. La
  lettura ha corretto 4 delle 28 sintesi (una su sette): il codice verifica che la citazione esista, non che dica ciò che
  la sintesi le fa dire.
- 10 novembre: copie a indirizzi diversi (lo stesso documento in un'altra lingua, con lo stesso DOI, arXiv o numero
  d'articolo, o lo stesso percorso senza la lingua): 48 copie in più sui quattro nodi; le proposte saltano i documenti già
  nel nodo, anche per ISBN. Al massimo 6 proposte per catena, solo dalla fascia contributo.
- 9-10 novembre: le testate del nodo nelle sue lingue, cercate con `site:` (fino a 6: due nominate nella scheda, le altre
  dal punteggio degli autori distinti pesato sul voto del giudice, due a rotazione; escluse le testate di una sola voce
  ripresa altrove). Sul 20 febbraio: scelte a mano trovate da 2 a 7 su 9, contributi da 48 a 61 (18 da quei siti).
- 9-10 novembre: nodo leggero con i gruppi di fonti che si contraddicono (ogni gruppo coperto da un punto) e la misura di
  stabilità (fair use: 4-5 punti su 6 uguali tra due esecuzioni, 5 esiti uguali); CourtListener dà la precedenza ai
  fascicoli del nodo (da misurare); InoSMI tra i media di Stato.
- 9 novembre: il nodo dei data center e le comunità (leggero, rivisto, nell'esploratore); credito OpenRouter esaurito e
  ricaricato; il nuovo nodo «Il presunto coinvolgimento americano» (Euromaidan), primo scout: 26 contributi, 0,19 dollari.

**In ordine** (piano di consolidamento deciso il 15 novembre: niente strade nuove, portare quello che c'è alla
forma definitiva e automatica)

1. **Chiudere i sospesi.** Fatto il 15 novembre:
   - decisioni nei nodi: i 23 documenti di Nord Stream decisi (11 dentro: atti della Procura federale, chiusure delle
     indagini svedese e danese, studi sismici e sul metano, sentenza assicurativa di Londra, resoconto ONU; fuori copie,
     articoli, Wikipedia); le 5 affermazioni trovate solo dal nodo nato dalla domanda entrate come novità nel nodo; negli
     altri nodi non restava nulla di aperto;
   - fonti: 5 canali rivisti (2 seguiti, 3 omonimi scartati), 8 azioni sugli autori chiuse con il motivo, l'elenco delle
     istituzioni candidate chiuso (Öko-Institut e SEC approvati come siti); i candidati restanti (90 siti, 420 autori)
     non aspettano una decisione: entrano quando passano il criterio;
   - anagrafe unica delle fonti (`tools/anagrafe.py`, `registry/anagrafe.json`, `reports/fonti/anagrafe.md`): 1.869
     fonti di tutti i registri, una volta ciascuna con uno stato, rifatta ogni giorno con i siti;
   - nodi di prova in archivio (`archivio` in `registry/nodi-attivi.json`): weight space, USAID, il nodo nato dalla
     domanda; nell'esploratore in un gruppo a parte.
   Resta: il rapporto preliminare di Nord Stream AG sui crateri, oggi solo da un sito bielorusso (proposta alla redazione).
2. **Il ciclo automatico completo.** Fatto il 15 novembre, resta il rodaggio:
   - il giornale in calendario ogni lunedì alle 5:23 sulla settimana chiusa (`daily.yml`, solo fonti approvate);
   - nell'aggiornamento del sabato (`settimana.yml`), a ogni giro, i link e i documenti citati dalle fonti (strade
     `fonti` e `riferimenti`, `node_refs.py` con due budget, lettura e ricerca);
   - dopo i giri, per ogni nodo: le novità della settimana (`light_node.py update`), le decisioni automatiche
     (`tools/auto_decide.py`: novità e documenti decisi con i criteri delle decisioni registrate, le dubbie in
     `reports/nodi/NODO/da-decidere.json` per Claude) e l'integrazione nel testo (`tools/integrate.py`: ogni novità
     accettata collocata in un punto, o in un punto nuovo; i documenti accettati tra i documenti cardine; lo stato della
     questione riscritto quando cambia). Prima prova sulla coda: 28 novità collocate, un punto nuovo (moratoria sui data
     center), 95 documenti cardine, quattro stati riscritti, meno di un centesimo;
   - budget per nodo nel registro (`budget_riferimenti_usd`, `budget_ricerca_riferimenti_usd`, `budget_decisioni_usd`,
     `budget_integrazione_usd`); il massimo teorico di quattro nodi a due giri resta sotto il tetto di 4 dollari;
   - l'esploratore ripubblicato ogni lunedì alle 9:41 da un'attività programmata di Claude, dopo il giornale;
   - 15 workflow di esperimenti chiusi in `.github/workflows-archivio/` (ne restano 16).
   - (sera del 15 novembre) le testate seguite per sezione ora anche con il feed di tutto il sito, filtrato con le
     parole dei Topic (`tools/feed_wide.py`, `registry/parole-topic.json`, ogni giorno con i siti; 15 testate su 22,
     mancano The Verge, MIT Technology Review, Politico Europe, New York Times, Financial Times, senza un feed generale
     raggiungibile); il giornale tiene le grandi storie (almeno 10 testate) nel sotto-topic dove almeno un quarto degli
     articoli è principalmente a tema, e mostra negli altri sotto-topic i rimandi alle Matrici che li riguardano;
     un sotto-topic fallito non sovrascrive più quello buono.
   Resta: il rodaggio, cioè un sabato sorvegliato con il ciclo intero, e poi l'accensione del calendario
   (`automatico: true`, decisione della redazione).
3. **L'esploratore nella forma finale.** Fatto il 15 novembre:
   - una sola pagina per ogni nodo, a strati: lo stato della questione; cosa è cambiato nelle ultime due settimane
     (novità collocate, punti nuovi, documenti aggiunti); i punti del contendere con le due parti, su che cosa poggia
     l'esito e, per i nodi approfonditi, la catena di fonti che lo dimostra, sotto il punto; i documenti cardine; le
     voci; i collegamenti con Matrici e nodi; le fonti per approfondire; in fondo, chiuso, il cantiere (novità e documenti
     da decidere, proposte, atti, sotto-domande, scheda di lavoro), aperto solo quando c'è qualcosa da decidere;
   - la profondità è il lavoro fatto sul nodo, non un formato: fair use e Maidan («nodi approfonditi») hanno ora stato e
     punti in testa (per Maidan scritti da Claude dalle sue quattro catene), con le catene agganciate ai punti;
     `build_model.py` unisce la bozza (`light.json`, i punti con `chains`) e le catene; i prototipi in archivio restano
     nella forma di allora;
   - una ricerca testuale su Matrici, nodi e fonti, nel menù;
   - i codici interni delle fonti (S1, S2…) tolti dal testo mostrato.
4. **Lo studio sul linguaggio** (indicazioni della redazione del 13 novembre): un banco di 30 titoli e sintesi reali con
   varianti in registri diversi, le scelte a coppie della redazione salvate, una guida di stile ricavata dalle scelte e
   messa nei prompt; lo stesso metodo per i criteri di scelta dei nodi, sulle 17 proposte delle Matrici.
5. **I costi**, tarati su due settimane vere: il prefiltro del giornale (158 articoli su 936 senza sotto-topic annotati
   lo stesso) e il riuso delle note; il prezzo vero di Exa e la prova 10 contro 20 risultati; i minuti di GitHub (raccolta
   in parallelo e controllo di copertura settimanale già fatti il 15 novembre; resta l'indice del corpus in cache); un
   riepilogo settimanale dei costi.

22 novembre. Dal 20 sera al 22 mattina non è partito nulla: GitHub Actions aveva raggiunto il tetto di spesa di 10 $,
alzato dalla redazione a 20 $. Rilanciati raccolta, siti e aggiornamento settimanale. Lo stesso giorno: Nebius non serve
più DeepSeek V4.1 Flash e ogni chiamata riceveva 404 (anche l'aggiornamento del 21, rimasto vuoto); ora Nebius resta il
primo fornitore e gli altri seguono (`ingestion/ubik_extraction_pilot.py`, `tools/judge_candidates.py`). Prova alla
cieca dei modelli economici sulle decisioni registrate (`tools/model_bench.py`, modo `bench=` di `runs/judge.request`;
`reports/bench/`): su 180 decisioni con 40 esempi DeepSeek V4.1 Flash concorda al 77,6%, Qwen3.8 Flash al 76,2%, Claude
Haiku 5.5 al 70,7% (con 40 dubbie), Gemini 3.1 Flash Lite al 67%; GPT-5 Mini consuma la risposta nel ragionamento. Il
modello resta DeepSeek; la prova sulla scrittura (punto 4) è da fare a parte, giudicata dalla redazione. Avviato il nodo
`bolla-ia` dalla sola domanda (tipo previsione: dati separati dalle previsioni attribuite).

Fuori da questa fase: strade di ricerca nuove, nuovi tipi di fonti, il modello locale, la crescita verso molti topic, il
sito pubblico. Restano annotati per dopo: la visibilità e la parte gratuita, il diritto degli editori sugli estratti
prima del lancio, gli originali a pagamento, le newsletter per le fonti bloccate, Common Crawl, Wikidata, Substack.
