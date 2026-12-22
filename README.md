# Ethamira Beauty Luxe | case study

> Il codice è privato: è il sistema di un'attività reale. Qui racconto cosa ho costruito e come.

**Ethamira Beauty Luxe** è un centro estetico a Sesto San Giovanni (Milano): epilazione laser, fotobiostimolazione, nails, piedi, corsi di formazione ed eventi. Ho progettato e sviluppato tutto il suo sistema: il sito [ethamirabeautyluxe.it](https://ethamirabeautyluxe.it) con le prenotazioni online, il **gestionale** che usa lo staff ogni giorno e un **assistente WhatsApp con AI** sul numero dello studio.

**Stack:** monorepo TypeScript (npm workspaces) · Astro 7 (sito) · Vite 8 (gestionale, senza framework UI) · Firebase (Auth, Firestore, Storage, Hosting, Cloud Functions su Node 24, Secret Manager, Scheduler) · Stripe · Brevo · WhatsApp Cloud API · OpenRouter · Sentry · Vitest · GitHub Actions

**In numeri:** 211 commit da novembre a dicembre 2026, online sul dominio dal 13 novembre, 67 Cloud Functions, circa 470 test automatici.

---

## Il gestionale

Ogni sezione si accende per persona, su tre livelli (nascosta, vede, modifica), e i permessi sono applicati dal server e dalle regole di sicurezza, non solo nascosti nella pagina. I ruoli sono tre: direzione, staff, tecnico.

| Sezione | Cosa fa |
|---|---|
| **Oggi** | La giornata in una schermata: appuntamenti, appuntamenti da chiudere, notifiche, chat WhatsApp da prendere in mano |
| **Agenda** | Giorno, settimana e mese, un'agenda per operatrice. Si crea, sposta, annulla e chiude un appuntamento con l'incasso. Disponibilità e fasce orarie, festività chiuse da sole, il laser come postazione unica che non si sovrappone |
| **Prenotazioni** | Elenco con filtri e ricerca |
| **Clienti** | Scheda con contatti, consensi, storico, percorsi laser e note. Le clienti riservate le vede solo la direzione |
| **Listino** | Trattamenti, prezzi, durate, extra e pacchetti con ricalcolo dei percorsi. Al salvataggio il sito si ricostruisce da solo |
| **Corsi di formazione** | Corsi di gruppo e individuali, iscritte, acconti, link di pagamento e rimborsi con Stripe. I giorni di corso occupano l'agenda |
| **Eventi** | Eventi gratuiti o a pagamento, posti, lista d'attesa, rimborsi |
| **Incassi** | Entrate mese per mese, per giorno e per operatrice, con export CSV. Solo per la direzione |
| **Compensi** | Compenso a percentuale fissato alla chiusura dell'appuntamento. Ogni operatrice vede solo il proprio |
| **Comunicazioni** | Email automatiche, newsletter solo a chi ha dato il consenso, modelli per le festività |
| **WhatsApp** | Le conversazioni dell'assistente AI, il pulsante "prendo io", avvisi in tempo reale con suono e notifica |
| **Il sito** | Testi, foto, video e recensioni modificabili dal vivo, con anteprima, Pubblica e Ripristina. I video si rielaborano sul server con ffmpeg |
| **Impostazioni e utenti** | Orari, regole di caparra e annullamento, pause, team, account e permessi dello staff |

In più un **calendario privato per il telefono** (feed iCal) che mostra solo il minimo indispensabile della cliente.

## Il sito

- Pagine dei trattamenti, con un calcolatore del percorso laser, listino, corsi, eventi.
- Prenotazione in quattro passi: trattamento, operatrice, giorno e ora, caparra con carta, Apple Pay o Google Pay.
- Area personale per annullare e spostare secondo le regole, vedere i percorsi e i consensi.
- Installabile come app (PWA).

## Le scelte tecniche che contano

1. **Il server decide tutto.** Prezzi, durate e posti liberi li calcola solo il server, con transazioni Firestore. Le regole partono da "tutto chiuso" e un test controlla che coincidano con la mappa dei permessi del codice.
2. **Pagamenti sicuri.** Il webhook Stripe verifica la firma di ogni chiamata; un lavoro ogni 5 minuti libera i posti con la caparra non pagata entro 15 minuti; i rimborsi partono dal gestionale.
3. **Errori senza dati personali.** Gli eventi per Sentry vengono ricostruiti da una lista di campi ammessi; email, telefoni, codice fiscale, IBAN e token sono mascherati, e gli errori del browser passano da un tunnel nostro che li ripulisce di nuovo.
4. **Una verifica sola prima di tutto.** `npm run verifica` fa controllo dei testi, formato, lint, tipi, test unitari, test delle regole e delle funzioni sugli emulatori. GitHub la esegue a ogni push.
5. **Il sito si aggiorna da solo, senza chiavi salvate.** Quando la titolare salva dal gestionale, GitHub Actions ricostruisce il sito statico e si autentica a Google Cloud con Workload Identity. Firestore ha protezione dalla cancellazione, recupero degli ultimi 7 giorni e copie settimanali.

---

### In English

Ethamira Beauty Luxe is a beauty clinic near Milan. I designed and built its whole system: an Astro website with online booking and Stripe deposits, a staff back office (daily overview, per-operator calendar, bookings, clients, price list, training courses, events, revenue, staff commissions, email, WhatsApp inbox, live site editor, users and per-section permissions) and an AI WhatsApp assistant. TypeScript monorepo on Firebase with 67 Cloud Functions and about 470 automated tests, including security-rule tests on emulators and CI on every push. Code is private.
