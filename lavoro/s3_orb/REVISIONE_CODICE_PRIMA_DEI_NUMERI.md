# S3 — revisione cieca del codice congelato (commit c0bd51e), PRIMA dei risultati
*20/10/2026. Due revisori avversari, senza calcolare R fuori da US100. Il revisore «fedeltà all'EA e statistica» ha concluso; il revisore «fusi, calendari e dati» si è interrotto per un limite d'uso e va rifatto.*

## Esito del revisore «fedeltà»
Il motore ORB è fedele all'EA e al protocollo (candela 1, filtri, ATR, verso, finestra d'ingresso, bid/ask, stop prima del target, fine sessione, costi, stress, statistiche). Le decisioni (trade/skip, verso, minuto d'ingresso), riscritte da zero, coincidono al 100% su GER40, UK100, JP225, US500 e US30. Le aperture nelle settimane disallineate (14/03 e 31/10/2022) e quelle di JP225 (02:00 server d'inverno, 03:00 d'estate) sono corrette. Anche i calendari sono corretti.

Difetti trovati (solo nei cancelli, non nel motore):
1. **Bloccante — concordanza** (`orb_s3.py`, blocco concordanza in `test()`): confronta i giorni e non le coppie (strumento, giorno), mentre §4 chiede «stessi strumenti e stessi giorni». Esempio: EUROPA dal 14/09 al 27/12/2021, quando GER40 FTMO non c'è ancora. Il 17% dei giorni in comune ha insiemi di strumenti diversi. Correzione: unire per (strumento, giorno), poi fare la media per giorno. Va anche dichiarata la misura usata (R dopo lo spread).
2. **Minore — quota G6 «insieme nello stesso verso»** (`g6()`): il denominatore include i trade anteriori all'inizio delle liste del tester (ORB P1 dal 15/09/2021, IM G dal 28/09/2021), e conta per trade invece che per giorno. La quota risulta sottostimata di circa la metà su EUROPA. Correzione: limitare la quota alla finestra delle liste e calcolarla per giorno.
3. **Minore — variante «EUROPA senza GER40»** (§0): il codice non la calcola. Correzione: aggiungerla come riga con i suoi cancelli e una BH alternativa su {EUROPA senza GER40, ASIA}, più il campo `valido_S3_se_GER40_gia_provato`.

## Prossimi passi (nessun risultato S3 è stato ancora calcolato)
1. Correggere 1-3 come **addendum «prima dei numeri»**, poi rieseguire l'equivalenza US100 e fare commit.
2. Rifare il revisore «fusi, calendari e dati».
3. Eseguire `python3 -I orb_s3.py test`, fare il controllo a mano dei giorni campione (§6), scrivere `RAPPORTO_S3.md` e fare commit.
4. Domande per Manu:
   - ha già provato l'ORB su GER40? (regola §0);
   - nota: l'EA tiene Xetra chiusa il lunedì di Pentecoste, mentre i dati la mostrano aperta.

Per ricreare i dati sigillati dopo un cambio di container:
- estrarre gli archivi della radice in `~/dati_m1`;
- lanciare gli script `sigilla_*.sh` (`h1_dollaro`, `s1_s2`) e la copia JP225 descritta in `SIGILLO_dati_s3.txt`;
- verificare gli SHA256 registrati.
