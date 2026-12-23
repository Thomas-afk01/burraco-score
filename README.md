# Burraco — Segnapunti

Segnapunti mobile-first per il **Burraco**: segna i punti di ogni mano dividendo **punti base** (burraco e chiusura) e **punti carte** (conteggio delle carte), salva più partite e lascia che i totali si calcolino da soli.

**App online:** https://thomas-afk01.github.io/burraco-score/

È una web app in un solo file HTML, senza dipendenze e senza build: funziona offline e si può installare sulla schermata Home del telefono (PWA).

## Funzioni

- **Più partite salvate** in locale sul dispositivo (localStorage), con nome, squadre e data dell'ultimo aggiornamento.
- **Punti calcolati in automatico**: ogni mano ha *punti base* e *punti carte* per ciascuna squadra; totale mano e totale partita sono sempre aggiornati.
- **Victory Points a fine partita**: quando qualcuno supera l'obiettivo (o si termina la partita) l'app calcola la differenza punti e la converte automaticamente in Victory Points con la tabella del formato scelto (2, 3, 4 smazzate o a squadre); in modalità Auto la tabella si ricava dal numero di mani giocate.
- **Punti base** con scorciatoie: burraco pulito +200, semipulito +150, sporco +100, chiusura +100 (i campi restano comunque editabili per qualsiasi variante).
- **Punti carte** inseribili a mano (anche negativi, con il tasto `±`) oppure con il **conteggio carte** guidato: jolly 30, pinella 20, asso 15, figure e carte alte 10, carte basse 5, carte calate in positivo, carte rimaste in mano in negativo e pozzetto non preso −100.
- **Obiettivo partita** configurabile (1000, 2000 o nessuno) con avviso di chi lo ha raggiunto.
- **Mani modificabili ed eliminabili**, azzeramento mani, rinomina ed eliminazione partita.
- **Backup**: esporta/importa tutte le partite in un file JSON.
- **Offline / installabile**: manifest + service worker; su GitHub Pages è servita in HTTPS.

## Come si usa

1. Apri l'app sul telefono e tocca **＋ Nuova partita**: scegli i nomi delle squadre, un nome (opzionale), il formato (Auto, 2, 3, 4 smazzate o A squadre) e l'obiettivo.
2. Tocca **＋ Aggiungi mano**: per ogni squadra inserisci i **punti base** (usa le scorciatoie o scrivi il numero) e i **punti carte** (a mano o con **🧮 Conteggio carte**).
3. **Salva mano**: i totali si aggiornano subito, con chi è avanti e l'eventuale obiettivo raggiunto.
4. Quando una squadra supera l'obiettivo la partita è conclusa: compare il riquadro **Partita conclusa** con la differenza punti e i **Victory Points** delle due squadre. Se giochi senza obiettivo, dal menu `⋯` puoi usare **Termina partita**; il formato della tabella si può cambiare in qualsiasi momento dal riquadro o dal menu.
5. Tocca una mano nell'elenco per modificarla o eliminarla; `⋯` apre anche rinomina / azzera mani / elimina partita.
6. Per installarla sul telefono: dal menu del browser scegli **Aggiungi alla schermata Home** (su Android, in Chrome) oppure **Condividi → Aggiungi a Home** (iOS, Safari).

## Regole di punteggio

Valori standard usati dal conteggio carte:

| Carta | Punti |
| --- | --- |
| Jolly (mattacchione) | 30 |
| Pinella (2) | 20 |
| Asso | 15 |
| Figure e carte alte (8, 9, 10, J, Q, K) | 10 |
| Carte basse (3, 4, 5, 6, 7) | 5 |

Bonus dei punti base: burraco **pulito 200**, **semipulito 150**, **sporco 100**, **chiusura 100**. Penalità facoltativa: pozzetto non preso **−100**. Totale mano = punti base + punti carte. Se giochi con valori diversi, scrivili direttamente nei campi: l'app somma quello che inserisci.

### Victory Points a fine partita

A partita conclusa (obiettivo superato o **Termina partita**) l'app prende la **differenza punti** tra le due squadre e la converte in Victory Points con la tabella del formato; la squadra avanti prende il primo numero, l'altra il secondo.

| Victory Points | 2 smazzate | 3 smazzate | 4 smazzate | A squadre |
| --- | --- | --- | --- | --- |
| 10–10 | 0–40 | 0–50 | 0–100 | 0–150 |
| 11–9 | 45–120 | 55–150 | 105–300 | 155–350 |
| 12–8 | 125–200 | 155–250 | 305–500 | 355–550 |
| 13–7 | 205–300 | 255–350 | 505–700 | 555–800 |
| 14–6 | 305–400 | 355–500 | 705–900 | 805–1050 |
| 15–5 | 405–500 | 505–650 | 905–1100 | 1055–1300 |
| 16–4 | 505–620 | 655–800 | 1105–1300 | 1305–1600 |
| 17–3 | 625–740 | 805–1000 | 1305–1500 | 1605–1900 |
| 18–2 | 745–870 | 1005–1250 | 1505–1700 | 1905–2200 |
| 19–1 | 875–1000 | 1255–1500 | 1705–2000 | 2205–2500 |
| 20–0 | oltre 1000 | oltre 1500 | oltre 2000 | oltre 2500 |

Con formato **Auto** la tabella si sceglie dal numero di mani giocate (2 → 2 smazzate, 3 → 3 smazzate, 4 → 4 smazzate); con altri numeri di mani l'app chiede di scegliere il formato. La scelta del formato resta salvata con la partita e si può cambiare dal riquadro del risultato o dal menu.

## Dati e privacy

Tutto resta nel browser del dispositivo (`localStorage`), nessun dato viene inviato a server. Usa **Esporta backup** per salvare un file JSON e **Importa backup** per ripristinarlo su un altro telefono o dopo aver cambiato browser.

## Sviluppo

Nessuna dipendenza, nessuna build:

```bash
python3 -m http.server 8000
# poi apri http://localhost:8000
```

File:

- `index.html` — app completa (HTML, CSS e JS in un unico file)
- `manifest.webmanifest` — metadati PWA
- `sw.js` — service worker per l'uso offline
- `icons/` — icone 192/512 e maskable

## Licenza

MIT — vedi [LICENSE](LICENSE).
