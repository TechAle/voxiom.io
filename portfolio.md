---
name: "Voxiom: analisi del client"
tagline: Analisi di un client JavaScript su richiesta dello sviluppatore
description: Analisi di un client 3D nel browser fatta su richiesta dello sviluppatore, leggendo i bundle JavaScript e indicando dove il client gestisce mira, rinculo e rendering e quali punti correggere.
highlight: Bundle webpack · 2 MB letti · segnalazione
stack:
  linguaggi: [JavaScript]
types: [tool, game, reverse-engineering, sicurezza]
priority: 5
status: finished
start_date: 2021-04
end_date: 2021-08
---

L'analisi di un client 3D nel browser fatta con lo sviluppatore, per trovare e chiudere i punti modificabili.

## Contesto

Voxiom è un gioco di costruzione e combattimento che gira interamente nel browser. Non c'è un client da installare: c'è una pagina che scarica qualche megabyte di JavaScript e lo esegue.

È il caso più comodo per capire come funziona un gioco: il codice è lì, in chiaro, e basta leggerlo.

Questo lavoro l'ho fatto **per conto dello sviluppatore di Voxiom**: cercare i punti in cui il client si può modificare, dimostrare che era possibile e indicare cosa andava corretto. Non un attacco a un gioco, quindi, ma un controllo fatto con chi il gioco lo mantiene.

## Il mio ruolo

Lavoro mio dall'inizio alla fine: la lettura dei bundle, le modifiche alle funzioni, il menu per attivarle e il confronto con lo sviluppatore su cosa correggere.

## Cosa ho toccato

- **Bundle del gioco**: tre file JavaScript da circa due megabyte in totale, letti e modificati a mano, funzione per funzione.
- **Mira e armi**: rinculo, dispersione, ricarica e tempi di rottura dei blocchi.
- **Rendering**: visibilità dei giocatori, traccianti, aggiornamento dei blocchi, chat e kill feed.
- **Movimento**: collisioni, velocità in acqua, un paio di comportamenti legati al salto.
- **Menu**: un pannello in HTML sovrapposto al gioco, con le opzioni divise in quattro categorie.

## Architettura

Il gioco è impacchettato in bundle webpack con l'hash nel nome del file (`0.fc4f152e...js`). Le modifiche sono dirette a quei file: si individua la funzione, si cambia il valore o la condizione, e si ricarica la pagina.

Il menu è un file HTML separato, iniettato nella pagina, con pannello trascinabile e toggle. Ogni opzione corrisponde a una modifica nel bundle, tenuta separata dall'interfaccia.

## Scelte tecniche

- **Modificare il bundle invece di intercettare a runtime**: più semplice e più leggibile, perché si lavora sul codice vero del gioco. Il costo è che ogni aggiornamento rompe tutto, visto che il nome del file contiene un hash.
- **Menu separato dal codice del gioco**: le modifiche restano una serie di punti precisi, e l'interfaccia si può cambiare senza toccarle.
- **Ogni modifica nasce da una lettura, non da un tentativo**: prima si capisce cosa fa la funzione, poi si cambia. È la differenza tra modificare il codice e indovinare, ed è il motivo per cui il progetto mi ha insegnato più di quanto sembri.

## Stato e limiti

Ha funzionato fino a maggio 2021, poi il gioco è stato aggiornato e le modifiche hanno smesso di valere. Non è mantenuto e non è più utilizzabile.

Una cosa va detta, perché cambia il senso del progetto: dal punto di vista dei termini d'uso, modificare il client di un gioco online non è ammesso. Qui però il lavoro è stato fatto con il consenso dello sviluppatore e con lo scopo di chiudere quei punti, non di sfruttarli: è la differenza tra una segnalazione e un cheat.
