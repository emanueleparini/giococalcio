<div align="center">

# Sfida ai Rigori

**Il gioco dei rigori da fare in due sullo stesso schermo.**<br>
Trascina il pallone, batti il portiere, vinci la sfida.

### [▶ Gioca subito](https://emanueleparini.github.io/giococalcio/)

<img src="docs/gol.jpg" alt="Un gol appena segnato: il pallone è in rete, sul tabellone Giulia è avanti 1 a 0 su Leo" width="840">

</div>

## Come si gioca

1. Scegli se giocare **in due** o **da solo** e quanto è bravo il portiere.
2. Trascina il pallone verso la porta e lascia.
3. Il pallone va dove finisce il gesto. Il portiere prova a leggerlo e si tuffa, e a ogni tiro diventa più veloce.

Funziona con il dito su telefono e tablet e con il mouse su PC, in verticale e in orizzontale.

| Il gesto | Il tiro |
|---|---|
| Lungo, fino dentro la porta | Il pallone va nel punto in cui lasci |
| Corto | Rasoterra in quella direzione |
| Rapido | Tiro forte: il portiere ha meno tempo, ma la mira è meno precisa |
| Lento | Tiro preciso, ma più facile da parare |
| Troppo lungo | Alto sopra la traversa |

<div align="center">
<img src="docs/menu.jpg" alt="Il menu: modalità, nomi dei giocatori e livello del portiere" width="250">
&nbsp;
<img src="docs/mira.jpg" alt="La mira: una scia di puntini segue il dito dal pallone verso l'angolo della porta" width="250">
&nbsp;
<img src="docs/parata.jpg" alt="Una parata: il portiere si tuffa e devia il tiro all'angolo basso" width="250">
</div>

## Modalità

**In due.** Cinque rigori a testa, un tiro per uno, con i nomi sul tabellone. La partita finisce appena il risultato è deciso; in parità si va a oltranza. Il portiere indossa la maglia dell'avversario. Nella rivincita tira per primo chi aveva tirato per secondo.

**Da solo.** Si segna finché si può: al terzo errore la partita finisce. Il record resta salvato nel browser.

## Il portiere

Parte dal livello scelto e **diventa più veloce a ogni tiro**: reagisce prima, si tuffa più in fretta e legge meglio la direzione. In due la progressione è la stessa per entrambi i giocatori, tiro per tiro.

| Livello | Come gioca | Para al primo tiro | Al quinto | Al massimo |
|---|---|---|---|---|
| Facile | Reagisce tardi e sbaglia spesso lato | 15% | 20% | 35% |
| Medio | Legge quasi un tiro su due e cresce in fretta | 45% | 60% | 75% |
| Forte | Parte subito e copre anche gli angoli | 60% | 70% | 85% |

Le percentuali sono stime arrotondate, ottenute simulando migliaia di tiri in porta; palo, traversa e tiri fuori non sono contati.

## Giocare dal telefono

Apri il [link del gioco](https://emanueleparini.github.io/giococalcio/) nel browser. Per averlo sempre a portata di mano, aggiungilo alla schermata Home dal menu del browser.

## Provarlo in locale

Non c'è niente da installare: scarica `index.html` e aprilo in un browser. In alternativa, dalla cartella del progetto:

```bash
python3 -m http.server 8000
# poi apri http://localhost:8000
```

## Com'è fatto

- **Un solo file**, `index.html`: HTML, CSS e JavaScript insieme, senza librerie e senza build. L'unico caricamento esterno sono due font da Google Fonts; senza rete il gioco usa i font di sistema.
- **Campo in prospettiva su canvas 2D.** Porta, rete, portiere e pallone vivono in uno spazio 3D misurato in metri (porta regolamentare 7,32 × 2,44 m, dischetto a 11 m) e vengono proiettati sullo schermo a ogni fotogramma.
- **L'esito lo decide la geometria.** Al momento del tiro si calcola dove sarà il portiere quando il pallone gli passa accanto: se lo tocca è parata, altrimenti palo, traversa, gol o fuori.
- **Audio sintetizzato** con Web Audio: fischio, calcio, palo e tifo, senza file audio.
- **Niente server e niente account.** Nomi, livello, audio e record restano nel browser (`localStorage`).

## Pubblicazione

Il sito è servito da GitHub Pages direttamente da questo repository: ogni modifica a `index.html` arriva online in circa un minuto.
