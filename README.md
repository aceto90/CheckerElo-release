# CheckerElo

**CheckerElo aiuta l'arbitro a controllare la lista dei giocatori di un torneo prima del primo turno.**

Carichi gli iscritti da VESUS o dal file di VEGA. CheckerElo confronta ogni giocatore con le liste ufficiali della Federazione Scacchistica Italiana e della FIDE. Ti segnala tesseramenti mancanti, Elo sbagliati, ID FSI errati, doppioni e giocatori fuori fascia. Poi prepara il file corretto da caricare in VEGA o VESUS, gli archivi per il CIG e la lista da stampare.

---

## Scaricare e installare

Gli installer sono nella pagina [Releases](https://github.com/aceto90/CheckerElo-release/releases). Scegli il file adatto al tuo computer:

| Computer | File da scaricare |
|---|---|
| Windows | `CheckerElo.exe` |
| Mac con processore Apple (M1, M2, M3, M4…) | `CheckerElo-arm64.dmg` |
| Mac con processore Intel | `CheckerElo-x64.dmg` |
| Linux | `CheckerElo.AppImage`, oppure `CheckerElo.deb` per Ubuntu e Debian |

Non sai che processore ha il tuo Mac? Apri il menu con la mela in alto a sinistra e scegli *Informazioni su questo Mac*. Se leggi "Chip Apple" scarica `arm64`, se leggi "Processore Intel" scarica `x64`.

Su Linux, prima di aprire l'AppImage, abilitala dalle sue proprietà ("Consenti l'esecuzione come programma").

---

## Le liste ufficiali

CheckerElo lavora con tre liste:

- l'**elenco dei tesserati FSI**: nome, data di nascita, categoria, tipo di tessera, cittadinanza e circolo;
- la **lista Elo Italia**: l'Elo Italia di ogni tesserato e il suo codice FIDE;
- la **lista FIDE**: l'Elo FIDE Standard, Rapid e Blitz.

All'apertura CheckerElo controlla se sono uscite liste nuove e le scarica da solo. Dopo il primo scaricamento funziona anche **senza internet**, con le ultime liste scaricate. Per controllare un torneo in sala gioco non serve la connessione.

In **Opzioni** vedi la data delle liste che stai usando e quella della lista più recente disponibile, in arancione se è più nuova. Con il pulsante **Aggiorna** scarichi subito la versione più recente.

---

## Tornei ed eventi

Nella pagina iniziale trovi due sezioni:

- **Tornei singoli**: un torneo a sé, fino a 10.
- **Eventi**: un gruppo di tornei giocati insieme, per esempio un festival con Open A, B e C, oppure una fase del CIG. Fino a 5 eventi, ciascuno con un massimo di 10 tornei, 12 se è un evento CIG.

I colori ti dicono subito cosa stai guardando: **verde petrolio** per lo Standard, **marrone noce** per il Rapid, **prugna** per il Blitz e **blu** per gli eventi.

### Creare un torneo o un evento

Il modo più rapido è incollare il **link del torneo su VESUS**: CheckerElo scarica da solo la lista degli iscritti. Per un evento incolla il link dell'evento, e CheckerElo trova tutti i suoi tornei. Se lo stesso torneo è già stato caricato, CheckerElo te lo dice e non lo duplica.

In alternativa puoi caricare un file:

- l'**elenco giocatori esportato da VEGA**;
- la **lista iscritti in PDF scaricata da VESUS**.

Per ogni torneo scegli la cadenza (Standard, Rapid o Blitz). Puoi anche indicare una **soglia Elo**, minima e massima, e il numero di **wild card** disponibili.

### Eventi CIG

Spunta "CIG" e scegli le fasce d'età: Under 8, 10, 12, 14, 16 e 18. Per ogni fascia CheckerElo prepara il torneo Assoluto e quello Femminile, che puoi togliere se non serve. Ogni torneo prende la sua lista giocatori.

---

## Il controllo della lista

Quando apri un torneo vedi la tabella dei giocatori. Accanto a ogni giocatore ci sono i dati dichiarati nel file e quelli presi dalle liste ufficiali. Quando l'Elo del file coincide con quello ufficiale compare una **spunta verde**.

Le righe con un problema sono colorate in base alla gravità:

- **rosso**: problema grave, da risolvere prima di iniziare;
- **arancione**: problema importante;
- **giallo**: avviso da verificare.

Il pulsante **"!"** in alto apre l'elenco completo delle anomalie, raggruppate per tipo.

### Le anomalie segnalate

**Gravi (rosso)**

- **Tesseramento non trovato**: il giocatore ha un ID FSI ma non risulta tesserato.
- **Giocatore duplicato**: lo stesso giocatore compare due volte.
- **ID FSI non corrispondente**: l'ID FSI appartiene a un'altra persona.
- **Fascia d'età errata** (CIG): l'anno di nascita non corrisponde alla fascia del torneo, oppure c'è un ragazzo in un torneo Femminile.
- **Straniero senza codice FIDE**: un giocatore straniero non ha il codice FIDE.

**Importanti (arancione)**

- **ID FSI mancante**: un giocatore italiano non ha l'ID FSI.
- **Fuori soglia Elo**: il giocatore ha un Elo sopra o sotto i limiti del torneo. Chi non ha nessun Elo vale 1399, l'Elo di ingresso.

**Avvisi (giallo)**

- **Tessera non valida per lo Standard**: una tessera ordinaria (TO) o ridotta (TR) in un torneo a cadenza Standard.
- **Cittadinanza straniera** in un torneo CIG.
- **Elo non corrispondente**: l'Elo del file è diverso da quello ufficiale. CheckerElo ti mostra quello corretto.
- **Elo della cadenza sbagliata**: in un Rapid o in un Blitz è stato usato l'Elo Standard o l'Elo Italia, ma il giocatore ha l'Elo FIDE di quella cadenza.

### Le correzioni

Molte anomalie si risolvono direttamente dall'elenco:

- **Inserisci o correggi ID FSI**: CheckerElo propone i tesserati con nome simile, con data di nascita e tessera. Puoi cercare anche per nome e cognome, in qualsiasi ordine. Con **Correggi ID FSI** sistemi più giocatori in una volta.
- **Rimuovi duplicato**.
- **Assegna wild card** al giocatore fuori soglia. Quando le wild card sono finite CheckerElo propone la **Wild Card RTF (art. 6.9.5)**. Una wild card assegnata si può revocare.

---

## La scheda del giocatore

Clicca su un giocatore per aprire la sua scheda, con:

- l'Elo dichiarato nel file e gli Elo ufficiali Standard, Rapid, Blitz e Italia;
- data di nascita, categoria, cittadinanza, tipo di tessera, provincia e circolo;
- le anomalie che lo riguardano, con le correzioni;
- uno spazio per le **note**, che vengono riportate anche nella lista in Excel e in PDF;
- lo storico delle sue modifiche.

Con le frecce in alto passi al giocatore precedente o successivo senza chiudere la scheda.

---

## Lista aggiornata e storico

Se arrivano nuove iscrizioni o dei ritiri, aggiorna la lista con il pulsante delle frecce circolari. Puoi caricare un file nuovo, oppure, per i tornei collegati a VESUS, rileggere gli iscritti da VESUS. Prima di confermare vedi un **riepilogo**: chi entra, chi esce e di chi è cambiato l'Elo. Niente viene modificato finché non premi **Applica**.

Se dal file sparisce una parte consistente dei giocatori, CheckerElo ti chiede se hai scelto il file giusto.

Ogni volta che riapri un torneo, CheckerElo ricontrolla i giocatori con le liste più recenti. Se è cambiato il tipo di tessera, la categoria o l'Elo FIDE, lo annota nello **storico**, il pulsante con l'orologio. Lì trovi anche i giocatori aggiunti o tolti e le wild card, giorno per giorno.

Puoi scegliere **un torneo o un evento da tenere sotto controllo**. Quando apri CheckerElo, ti avvisa se su VESUS sono cambiati gli iscritti o se le liste ufficiali hanno modificato qualcuno dei suoi giocatori.

---

## Le presenze dal telefono

Puoi fare l'appello con il telefono, anche in più arbitri.

1. Avvia la registrazione delle presenze dal torneo o dall'evento.
2. Collega il telefono alla stessa rete Wi-Fi del computer. Se in sala non c'è il Wi-Fi, puoi usare l'hotspot di un telefono.
3. Inquadra il **codice QR** che compare sul computer e inserisci il **PIN**.
4. Segna ogni giocatore come **presente**, **ritardatario**, **entra al 2° turno** o **entra al 3° turno**. Chi non è segnato risulta assente.

La tabella sul computer si colora in tempo reale. Nella pagina dell'evento un grafico per ogni torneo mostra quanti giocatori sono arrivati.

---

## Gli eventi in pratica

Nella pagina di un evento trovi:

- i **giocatori iscritti a più tornei** dello stesso evento;
- lo **storico dell'evento**;
- il pulsante per **accorpare due tornei** in uno solo, quando ci sono pochi iscritti. I doppioni vengono tolti in automatico.

---

## Esportare

Dal pulsante di esportazione del torneo puoi creare:

- il **file per VEGA** o **per VESUS**, con i dati corretti;
- l'**archivio CIG**, con un file per ogni fascia d'età (vedi sotto);
- la **lista in Excel** o **in PDF** da stampare o inviare, con le sole colonne visibili e le note.

Anche l'elenco delle anomalie e lo storico si esportano in PDF o in Excel, dai pulsanti in alto nei rispettivi elenchi.

### Come è diviso l'archivio CIG

- Ogni giocatore va nella fascia del suo anno di nascita. Per un torneo che inizia da agosto in poi vale la stagione successiva, come nel calendario federale.
- Se una fascia ha almeno 6 ragazze, c'è anche un file Femminile. Altrimenti le ragazze restano nell'Assoluto.
- Una fascia con meno di 6 giocatori viene unita alla fascia superiore. L'ultima, se resta con meno di 6, viene unita a quella sotto.
- I giocatori fuori dalle fasce CIG non entrano nell'archivio.

---

## Portare i tornei su un altro computer

In **Opzioni** trovi due possibilità.

**Esporta e importa tornei.** Scegli eventi e tornei da salvare in un file. Puoi inviarlo per email o copiarlo su una chiavetta, e aprirlo con CheckerElo su un altro computer. Un evento viaggia sempre con tutti i suoi tornei. Se un torneo c'è già, viene sostituito. Se quello presente sul computer è più recente, CheckerElo ti chiede conferma.

**Sincronizzazione.** Scegli una cartella condivisa, per esempio di Google Drive, OneDrive o iCloud Drive. CheckerElo ci salva automaticamente tutti i tornei a ogni modifica. Collega la stessa cartella su un altro computer e ritrovi tutto aggiornato.

---

## Problemi frequenti

**Un giocatore risulta senza tessera, ma si è appena tesserato.**
L'elenco dei tesserati potrebbe non essere ancora aggiornato. Vai in Opzioni e premi Aggiorna sull'elenco dei tesserati.

**Non c'è internet in sala gioco.**
CheckerElo usa le ultime liste scaricate. Gli unici a non funzionare sono il collegamento a VESUS e lo scaricamento di liste nuove.

**Ho sbagliato file nell'aggiornamento della lista.**
Nel riepilogo premi Annulla: il torneo resta com'era.
