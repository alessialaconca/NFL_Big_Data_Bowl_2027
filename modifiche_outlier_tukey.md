# Registro delle modifiche: outlier con la regola di Tukey (k = 3)

Data: 11/12/2026. Questo file elenca, notebook per notebook, che cosa è stato **rimosso** (il metodo del "quantile ottimale") e che cosa è stato **aggiunto** (la regola di Tukey con k = 3 al posto di 1,5). In fondo c'è il testo completo delle celle rimosse e di quelle nuove, per poter tornare indietro.

## Cosa cambia nel metodo

- **Rimosso**: il metodo dei quantili. Per ogni colonna si calcolavano i quantili 5%, 2,5%, 1%, 0,5% e 0,1% (e i simmetrici), si sceglieva un "quantile ottimale" quando il passo tra due quantili superava 0,5 IQR per punto percentuale, e la soglia era quel quantile. Funzioni rimosse: `quantile_ottimali` (01c, 01d, 04, 05), `quantile_ottimali_pd` (01a), `optimal_quantile_outliers` (01e, 01f, 01g). Nel 05 è stata rimossa anche la scelta di un quantile unico `P_OUT` (il più frequente fra i lati con coda rada).
- **Aggiunto**: la regola di Tukey. Un valore è outlier se è fuori da [Q1 − 3·IQR, Q3 + 3·IQR]. Funzioni nuove: `tukey_outlier` (01c, 01d, 04, 05), `tukey_outlier_pd` (01a, pandas), `tukey_outliers` (01e, 01f, 01g, in inglese come il resto di quei notebook). Tutte usano la costante `K_TUKEY = 3.0`.
- **Non toccato**: i controlli con limiti fisici (12 yd/s, 15 yd/s²), il controllo su `pass_length` < −15 in 01c, i percentili descrittivi di 01f (p99,9) e di 01g (p90/p99 degli snap), e tutte le celle fuori dalle sezioni sugli outlier.

## Esecuzione

Le celle modificate sono state eseguite in locale (ambiente conda `ddam`, PySpark 4.2, Java 17) e i loro output sono salvati nei notebook. Per i notebook 01 e 04 è stata rieseguita solo la parte iniziale necessaria a creare i DataFrame, poi la cella nuova; gli output delle altre celle non sono cambiati. Il notebook 05 è stato eseguito per intero, perché il training senza outlier cambia i modelli a valle; sono stati aggiornati gli output delle celle 8, 14, 17, 31 e 34.

## Modifiche per notebook

### `notebooks/01_data_understanding/01a_players.ipynb`

- Cella 10 (markdown): **rimossa** la spiegazione del metodo dei quantili; **aggiunta** la spiegazione della regola di Tukey con k = 3.
- Cella 11 (codice): **rimossa** `quantile_ottimali_pd`; **aggiunta** `tukey_outlier_pd` (pandas). Stesse tre colonne di prima: età al draft, `draft_overall_pick`, `draft_pick_within_round`.
- Cella 12 (markdown): risultati riscritti. Nessun outlier in nessuna colonna, come prima.

### `notebooks/01_data_understanding/01c_player_play.ipynb`

- Cella 21 (markdown): **rimossa** la spiegazione del metodo dei quantili; **aggiunta** quella della regola di Tukey. Il paragrafo "Due livelli diversi" (per giocata / per giocatore) è rimasto.
- Cella 22 (codice): **rimossa** `quantile_ottimali`; **aggiunta** `tukey_outlier`. Stesse colonne e stessi due livelli; il controllo di `pass_length` < −15 è rimasto.
- Cella 23 (markdown): risultati riscritti con i nuovi numeri, ad esempio 601 giocate con `yards_to_go` > 22 e un solo `pass_length` sotto il limite basso (−70).

### `notebooks/01_data_understanding/01d_game_tracking.ipynb`

- Cella 15 (markdown): **rimossa** la spiegazione del metodo dei quantili; **aggiunta** quella della regola di Tukey (errore relativo di `approxQuantile` 0,0001 per i 22,6 milioni di righe).
- Cella 16 (codice): **rimossa** `quantile_ottimali`; **aggiunta** `tukey_outlier`. Il confronto con i limiti fisici (12 yd/s, 15 yd/s²) è rimasto.
- Cella 17 (markdown): risultati riscritti. Con k = 3 il limite di `s` (12,46 yd/s) coincide quasi con il limite fisico: 88 rilevazioni contro 98.

### `notebooks/01_data_understanding/01e_combine_results.ipynb`

- Cella 18 (markdown): **rimossa** la spiegazione del metodo dei quantili e del parametro `min_obs=1`; **aggiunta** la regola di Tukey, calcolata dentro ogni gruppo di posizione.
- Cella 19 (codice): **rimossa** `optimal_quantile_outliers`; **aggiunta** `tukey_outliers`, applicata a ogni `combine_position`.
- Cella 20 (markdown): risultati riscritti. Un solo outlier su 60 coppie posizione–misura (un OL da 374 lb); prima erano segnalati anche i 3 DB più pesanti.

### `notebooks/01_data_understanding/01f_combine_tracking.ipynb`

- Cella 15 (markdown): **rimossa** la spiegazione del metodo dei quantili; **aggiunta** quella della regola di Tukey.
- Cella 16 (codice): **rimossa** `optimal_quantile_outliers`; **aggiunta** `tukey_outliers` sulle sole righe `PLAYER`.
- Cella 17 (markdown): risultati riscritti. Nessun outlier; prima era segnalato lo 0,5% più alto di `a`.

### `notebooks/01_data_understanding/01g_career_successes.ipynb`

- Cella 15 (markdown): **rimossa** la spiegazione del metodo dei quantili; **aggiunta** quella della regola di Tukey.
- Cella 16 (codice): **rimossa** `optimal_quantile_outliers`; **aggiunta** `tukey_outliers`.
- Cella 17 (markdown): risultati riscritti (37 e 51 giocatori segnalati per gli snap d'attacco e di difesa, 13 per gli special team, 4 per le partenze da titolare), con il limite della regola sulle variabili con molti zeri.

### `notebooks/04_unsupervised_question.ipynb`

- Cella 3 (markdown): **rimossa** la sezione "Quale quantile"; **aggiunta** la spiegazione della regola di Tukey.
- Cella 4 (codice): **rimossa** `quantile_ottimali`; **aggiunta** `tukey_outlier`. Stesse misure (`vel_max`, `vel_media`, `t_throw`) e stesso confronto con il limite fisico di 12 yd/s.
- Cella 5 (markdown): risultati riscritti. Ora Tukey trova 4 delle 6 traiettorie impossibili (prima il metodo dei quantili non ne trovava nessuna) e 540 lanci dopo 6,6 s. La decisione è la stessa: non si toglie nulla.

### `notebooks/05_supervised_question.ipynb`

- Cella 8 (codice): box plot delle feature del tracking con i baffi a **3 × IQR** invece di 1,5 × IQR (nuova costante `K_TUKEY = 3.0`, anche nel titolo del grafico). Outlier su `pp` (9.395 righe, prima dello split): 0 per `speed_at_throw`, 67 per `time_to_throw`, 7 per `depth_at_throw`.
- Cella 12 (markdown): **rimosso** il paragrafo "Metodo: i quantili, come nel Lab 2"; **aggiunto** "Metodo: la regola di Tukey con k = 3". Il resto della cella non è cambiato.
- Cella 13 (markdown): **rimossa** la sezione "Quale quantile? Lo sceglie l'analisi delle code" (passo di 0,5 IQR per punto percentuale, quantile unico più frequente); **aggiunta** la sezione "La regola: Tukey con k = 3".
- Cella 14 (codice): **rimossi** `quantile_ottimali` e la scelta di `P_OUT`; **aggiunta** `tukey_outlier`, applicata al solo training sulle stesse 9 feature continue. Il risultato è `tab_out`, con i limiti per colonna.
- Cella 15 (markdown): risultati riscritti.
- Cella 16 (markdown): "soglie" → "limiti di Tukey"; la logica (eliminare nel training, *capping* nel test, stesso training per A e B, limite dichiarato sulla CV) non è cambiata.
- Cella 17 (codice): **rimossi** i limiti al quantile `P_OUT` e la tabella `soglia_bassa`/`soglia_alta` con i lati vuoti; **aggiunti** i limiti presi da `tab_out` su entrambi i lati di ogni feature. Training: **124 righe eliminate (1,7%)** invece di 532 (7,1%). Test: 28 azioni con almeno un valore riportato al limite.
- Celle 31 e 34 (codice): codice invariato, output aggiornati perché `train_lr` e `test_lr` sono cambiati.
- Cella 35 (markdown): risultati riscritti. ROC-AUC sul test: logistica A 0,733 → 0,733 (prima 0,733 → 0,734), logistica B 0,748 → 0,747 (prima 0,748 → 0,746). Il coefficiente di `time_to_throw` nella B si dimezza (0,066 → 0,034) invece di andare a 0 come nella versione con i quantili.

### `notebooks/01_data_understanding/01b_games.ipynb`

- Cella 12 (markdown): solo il riferimento "metodo dei quantili usato negli altri notebook" è diventato "regola di Tukey usata negli altri notebook". Nessun codice cambiato.

## Appendice: testo delle celle prima e dopo

### `01_data_understanding/01a_players.ipynb`

<details><summary>Cella 10 (markdown): prima (rimosso)</summary>

````markdown
### Outlier (metodo dei quantili)

Usiamo il metodo dei quantili del Lab 2 (notebook 02, *Data Quality Assessment and Cleaning*): `approxQuantile` per vedere dove cadono i valori nelle code della distribuzione. La regola per decidere da quale quantile un valore è outlier è la stessa in tutti i notebook del progetto:

1. per ogni colonna e per ogni lato si calcolano i quantili 5%, 2,5%, 1%, 0,5% e 0,1% (e i simmetrici 95%…99,9%);
2. per ogni passo verso l'estremo si misura di quanto cambia il valore per ogni punto percentuale, in unità di IQR (nel corpo della distribuzione un punto percentuale vale circa 0,02 IQR);
3. il **quantile ottimale** è il primo livello oltre il quale il passo supera 0,5 IQR: da lì in poi i valori sono pochi e isolati. In una distribuzione normale questo succede solo oltre lo 0,5%, quindi un quantile ottimale all'1% o più indica una coda più lunga del normale;
4. se una coda non supera mai la soglia, quel lato non ha outlier.

Un valore oltre la soglia viene solo **segnalato**. Come nel Lab, prima di chiamarlo errore controlliamo se è impossibile o soltanto raro. In questo notebook **non modifichiamo nessun dato**.

Il notebook usa pandas (510 righe), quindi la funzione è la versione pandas dello stesso metodo. Le colonne numeriche con un significato di misura sono l'età al draft (ricavata da `birth_date`, solo per questo controllo: non viene aggiunta a `players`) e le due posizioni di scelta. `nfl_id`, `draft_year` e `draft_round` sono identificativi o categorie con pochi valori, già controllati sopra rispetto agli intervalli ammessi.
````
</details>

<details><summary>Cella 10 (markdown): dopo (aggiunto)</summary>

````markdown
### Outlier (regola di Tukey, k = 3)

Usiamo la **regola di Tukey** (Slides 05, *fences*): con Q1 e Q3 il primo e il terzo quartile e IQR = Q3 − Q1, un valore è outlier se cade fuori dall'intervallo

$$[\,Q1 - k \cdot IQR,\; Q3 + k \cdot IQR\,]$$

Nel box plot classico k = 1,5. Noi usiamo **k = 3**, il limite che Tukey chiama *far out* (outlier estremi):
- con k = 1,5 in una distribuzione normale cade fuori circa lo 0,7% dei valori, e in distribuzioni asimmetriche come le nostre (yard, tempi, velocità) molti di più: quasi tutti sarebbero giocate rare ma reali;
- con k = 3 in una normale cade fuori circa 1 valore su 400.000 (i limiti sono a ±4,7 deviazioni standard dalla media): restano segnalati solo i valori davvero lontani dal resto.

La regola usa solo i quartili, che gli stessi outlier non spostano. Il limite di un lato può cadere oltre il minimo o il massimo possibile della variabile: in quel caso da quel lato non ci sono outlier.

Un valore oltre i limiti viene solo **segnalato**: prima di chiamarlo errore controlliamo se è impossibile o soltanto raro. In questo notebook **non modifichiamo nessun dato**.

Il notebook usa pandas (510 righe), quindi la funzione è la versione pandas della stessa regola. Le colonne numeriche con un significato di misura sono l'età al draft (ricavata da `birth_date`, solo per questo controllo: non viene aggiunta a `players`) e le due posizioni di scelta. `nfl_id`, `draft_year` e `draft_round` sono identificativi o categorie con pochi valori, già controllati sopra rispetto agli intervalli ammessi.
````
</details>

<details><summary>Cella 11 (code): prima (rimosso)</summary>

````python
def quantile_ottimali_pd(df, colonne, livelli=(0.05, 0.025, 0.01, 0.005, 0.001),
                         soglia_iqr=0.5, min_oss=5):
    """Stesso metodo dei quantili dei notebook Spark, in pandas (players.csv ha 510 righe)."""
    livelli = sorted(livelli, reverse=True)
    righe = []
    for c in colonne:
        x = df[c].dropna()
        n = len(x)
        q = lambda p: float(x.quantile(p, interpolation="lower"))
        iqr = q(0.75) - q(0.25)
        scala = iqr if iqr > 0 else q(1 - livelli[0]) - q(livelli[0])
        riga = {"colonna": c, "n": n, "min": x.min(), "p1": q(0.01), "mediana": q(0.5),
                "p99": q(0.99), "max": x.max(), "IQR": iqr}
        for lato in ("basso", "alto"):
            ottimo = None
            usabili = [p for p in livelli if p * n >= min_oss]
            for p, p_next in zip(usabili, usabili[1:]):
                a, b = (q(p), q(p_next)) if lato == "basso" else (q(1 - p), q(1 - p_next))
                passo = abs(b - a) / (100 * (p - p_next)) / scala if scala > 0 else 0.0
                if passo > soglia_iqr:
                    ottimo = p
                    break
            soglia = None if ottimo is None else (q(ottimo) if lato == "basso" else q(1 - ottimo))
            riga[f"q_ottimale_{lato}"] = ottimo
            riga[f"soglia_{lato}"] = soglia
            riga[f"n_{'sotto' if lato == 'basso' else 'sopra'}"] = (
                0 if soglia is None else int(((x < soglia) if lato == "basso" else (x > soglia)).sum()))
        righe.append(riga)
    tab = pd.DataFrame(righe)
    tab["outlier_%"] = (100 * (tab.n_sotto + tab.n_sopra) / tab.n).round(2)
    return tab


# età approssimata al draft (fine aprile dell'anno del draft): solo per il controllo, players non cambia
eta_al_draft = (pd.to_datetime(players["draft_year"].astype(str) + "-04-25") - players["birth_date"]).dt.days / 365.25
valori_numerici = pd.DataFrame({
    "eta_al_draft": eta_al_draft,
    "draft_overall_pick": players["draft_overall_pick"],
    "draft_pick_within_round": players["draft_pick_within_round"],
})
display(quantile_ottimali_pd(valori_numerici, list(valori_numerici.columns)).round(3))
````
</details>

<details><summary>Cella 11 (code): dopo (aggiunto)</summary>

````python
K_TUKEY = 3.0   # regola di Tukey: 1,5 = box plot classico, 3 = outlier estremi ("far out")

def tukey_outlier_pd(df, colonne, k=K_TUKEY):
    """Regola di Tukey in pandas (players.csv ha 510 righe): outlier fuori da [Q1 - k*IQR, Q3 + k*IQR]."""
    righe = []
    for c in colonne:
        x = df[c].dropna()
        q1, med, q3 = x.quantile([0.25, 0.5, 0.75])
        iqr = q3 - q1
        lo, hi = q1 - k * iqr, q3 + k * iqr
        righe.append({"colonna": c, "n": len(x), "min": x.min(), "Q1": q1, "mediana": med, "Q3": q3,
                      "max": x.max(), "IQR": iqr, "limite_basso": lo, "limite_alto": hi,
                      "n_sotto": int((x < lo).sum()), "n_sopra": int((x > hi).sum())})
    tab = pd.DataFrame(righe)
    tab["outlier_%"] = (100 * (tab.n_sotto + tab.n_sopra) / tab.n).round(2)
    return tab


# età approssimata al draft (fine aprile dell'anno del draft): solo per il controllo, players non cambia
eta_al_draft = (pd.to_datetime(players["draft_year"].astype(str) + "-04-25") - players["birth_date"]).dt.days / 365.25
valori_numerici = pd.DataFrame({
    "eta_al_draft": eta_al_draft,
    "draft_overall_pick": players["draft_overall_pick"],
    "draft_pick_within_round": players["draft_pick_within_round"],
})
display(tukey_outlier_pd(valori_numerici, list(valori_numerici.columns)).round(3))
````
</details>

<details><summary>Cella 12 (markdown): prima (rimosso)</summary>

````markdown
**Risultato: nessun outlier.** Nessuna delle tre colonne ha una coda rada:
- l'età al draft va da circa 20,6 a 26,4 anni, con mediana 23: tutti valori normali per un giocatore che entra nella NFL;
- le scelte vanno da 3 a 257 in totale e da 1 a 43 dentro il round, entro i limiti del draft (le scelte oltre la 224 esistono grazie alle compensatorie).

Non c'è niente da correggere.
````
</details>

<details><summary>Cella 12 (markdown): dopo (aggiunto)</summary>

````markdown
**Risultato: nessun outlier.** Per tutte e tre le colonne i limiti di Tukey (k = 3) cadono fuori dall'intervallo dei valori osservati:
- **età al draft**: limiti 18,4 – 27,4 anni, valori osservati da 20,6 a 26,4 (mediana 23,0). Sono tutte età normali per un giocatore che entra nella NFL;
- **`draft_overall_pick`**: limiti −304 – 553,5, valori da 3 a 257. Con un IQR di 122,5 scelte i limiti sono più larghi di tutto il draft, quindi nessun valore può essere outlier. Le scelte oltre la 224 (7 round × 32 squadre) esistono grazie alle scelte compensatorie;
- **`draft_pick_within_round`**: limiti −45,5 – 84, valori da 1 a 43.

Non c'è niente da correggere. Per le due colonne di scelta il controllo che conta è quello sugli intervalli ammessi, fatto sopra; la regola di Tukey conferma solo che la distribuzione non ha code anomale.
````
</details>

### `01_data_understanding/01c_player_play.ipynb`

<details><summary>Cella 21 (markdown): prima (rimosso)</summary>

````markdown
### 5.1 Outlier (metodo dei quantili)

Usiamo il metodo dei quantili del Lab 2 (notebook 02, *Data Quality Assessment and Cleaning*): `approxQuantile` per vedere dove cadono i valori nelle code della distribuzione. La regola per decidere da quale quantile un valore è outlier è la stessa in tutti i notebook del progetto:

1. per ogni colonna e per ogni lato si calcolano i quantili 5%, 2,5%, 1%, 0,5% e 0,1% (e i simmetrici 95%…99,9%);
2. per ogni passo verso l'estremo si misura di quanto cambia il valore per ogni punto percentuale, in unità di IQR (nel corpo della distribuzione un punto percentuale vale circa 0,02 IQR);
3. il **quantile ottimale** è il primo livello oltre il quale il passo supera 0,5 IQR: da lì in poi i valori sono pochi e isolati. In una distribuzione normale questo succede solo oltre lo 0,5%, quindi un quantile ottimale all'1% o più indica una coda più lunga del normale;
4. se una coda non supera mai la soglia, quel lato non ha outlier.

Un valore oltre la soglia viene solo **segnalato**. Come nel Lab, prima di chiamarlo errore controlliamo se è impossibile o soltanto raro. In questo notebook **non modifichiamo nessun dato**.

**Due livelli diversi.** I campi della giocata (`yards_to_go`, `yards_gained`, `expected_points_added`, `pass_length`, `dropback_duration`) sono ripetuti su più giocatori della stessa giocata: se li contassimo per riga, le giocate con più giocatori della coorte peserebbero di più. Per questi campi si usa una riga per giocata, con il valore della giocata (dentro una giocata il valore è sempre lo stesso; `dropback_duration` è presente solo sulle righe dei giocatori d'attacco, per questo si prende il massimo, che ignora i null). I campi del singolo giocatore si controllano invece riga per riga.
````
</details>

<details><summary>Cella 21 (markdown): dopo (aggiunto)</summary>

````markdown
### 5.1 Outlier (regola di Tukey, k = 3)

Usiamo la **regola di Tukey** (Slides 05, *fences*): con Q1 e Q3 il primo e il terzo quartile e IQR = Q3 − Q1, un valore è outlier se cade fuori dall'intervallo

$$[\,Q1 - k \cdot IQR,\; Q3 + k \cdot IQR\,]$$

Nel box plot classico k = 1,5. Noi usiamo **k = 3**, il limite che Tukey chiama *far out* (outlier estremi):
- con k = 1,5 in una distribuzione normale cade fuori circa lo 0,7% dei valori, e in distribuzioni asimmetriche come le nostre (yard, tempi, velocità) molti di più: quasi tutti sarebbero giocate rare ma reali;
- con k = 3 in una normale cade fuori circa 1 valore su 400.000 (i limiti sono a ±4,7 deviazioni standard dalla media): restano segnalati solo i valori davvero lontani dal resto.

La regola usa solo i quartili, che gli stessi outlier non spostano. Il limite di un lato può cadere oltre il minimo o il massimo possibile della variabile: in quel caso da quel lato non ci sono outlier.

Un valore oltre i limiti viene solo **segnalato**: prima di chiamarlo errore controlliamo se è impossibile o soltanto raro. In questo notebook **non modifichiamo nessun dato**.

**Due livelli diversi.** I campi della giocata (`yards_to_go`, `yards_gained`, `expected_points_added`, `pass_length`, `dropback_duration`) sono ripetuti su più giocatori della stessa giocata: se li contassimo per riga, le giocate con più giocatori della coorte peserebbero di più. Per questi campi si usa una riga per giocata, con il valore della giocata (dentro una giocata il valore è sempre lo stesso; `dropback_duration` è presente solo sulle righe dei giocatori d'attacco, per questo si prende il massimo, che ignora i null). I campi del singolo giocatore si controllano invece riga per riga.
````
</details>

<details><summary>Cella 22 (code): prima (rimosso)</summary>

````python
import pandas as pd

def quantile_ottimali(df, colonne, livelli=(0.05, 0.025, 0.01, 0.005, 0.001),
                      soglia_iqr=0.5, errore=0.0001, min_oss=5):
    """Metodo dei quantili (Lab 2, notebook 02): approxQuantile sulle code della distribuzione.
    Per ogni colonna e per ogni lato cerca il quantile 'ottimale', cioè il primo livello oltre il
    quale la coda diventa rada: spostarsi di un punto percentuale verso l'estremo cambia il valore
    di più di `soglia_iqr` volte l'IQR. Restituisce soglie e conteggi; non modifica i dati."""
    livelli = sorted(livelli, reverse=True)                  # dal meno estremo al più estremo
    probs = sorted({0.0, 0.25, 0.5, 0.75, 1.0, *livelli, *[1 - p for p in livelli]})
    tutti = df.approxQuantile(list(colonne), probs, errore)  # una sola passata per tutte le colonne
    n_oss = df.agg(*[F.count(c).alias(c) for c in colonne]).first().asDict()

    righe = []
    for c, valori in zip(colonne, tutti):
        if not valori:                       # colonna tutta nulla: niente da controllare
            continue
        q = dict(zip(probs, valori))
        n = n_oss[c]
        iqr = q[0.75] - q[0.25]
        scala = iqr if iqr > 0 else q[1 - livelli[0]] - q[livelli[0]]   # IQR nullo: uso p95 - p5
        riga = {"colonna": c, "n": n, "min": q[0.0], "p1": q[0.01], "mediana": q[0.5],
                "p99": q[0.99], "max": q[1.0], "IQR": iqr}
        for lato in ("basso", "alto"):
            ottimo = None
            usabili = [p for p in livelli if p * n >= min_oss]   # livelli con almeno min_oss valori oltre
            for p, p_next in zip(usabili, usabili[1:]):
                a, b = (q[p], q[p_next]) if lato == "basso" else (q[1 - p], q[1 - p_next])
                passo = abs(b - a) / (100 * (p - p_next)) / scala if scala > 0 else 0.0
                if passo > soglia_iqr:
                    ottimo = p
                    break
            riga[f"q_ottimale_{lato}"] = ottimo
            riga[f"soglia_{lato}"] = None if ottimo is None else (q[ottimo] if lato == "basso" else q[1 - ottimo])
        righe.append(riga)
    tab = pd.DataFrame(righe)
    if tab.empty:
        return tab

    # quanti valori cadono oltre le soglie trovate (una sola passata)
    conta = []
    for _, r in tab.iterrows():
        c = r["colonna"]
        conta.append(F.sum((F.col(c) < r["soglia_basso"]).cast("int")).alias(c + "__basso")
                     if pd.notna(r["soglia_basso"]) else F.lit(0).alias(c + "__basso"))
        conta.append(F.sum((F.col(c) > r["soglia_alto"]).cast("int")).alias(c + "__alto")
                     if pd.notna(r["soglia_alto"]) else F.lit(0).alias(c + "__alto"))
    cnt = df.agg(*conta).first().asDict()
    tab["n_sotto"] = [cnt[c + "__basso"] for c in tab.colonna]
    tab["n_sopra"] = [cnt[c + "__alto"] for c in tab.colonna]
    tab["outlier_%"] = (100 * (tab.n_sotto + tab.n_sopra) / tab.n).round(2)
    return tab


campi_giocata = ["yards_to_go", "yards_gained", "expected_points_added", "pass_length", "dropback_duration"]
campi_giocatore = ["separation_at_pass_forward", "cushion", "rec_yards", "yards_after_catch",
                   "player_get_off", "time_to_pressure"]

# una riga per giocata: dentro la giocata il valore è sempre lo stesso; max ignora i null
# (dropback_duration è registrato solo sulle righe dei giocatori d'attacco)
per_giocata = typed.groupBy(*play_cols).agg(*[F.max(c + "_num").alias(c) for c in campi_giocata])
# una riga per giocatore-giocata; player_play è tutto stringa, quindi si converte qui
per_giocatore = player_play.select(*[F.expr(f"try_cast(`{c}` as double)").alias(c) for c in campi_giocatore])

print("Campi della giocata (una riga per giocata)")
display(quantile_ottimali(per_giocata, campi_giocata).round(3))
print("Campi del giocatore (una riga per giocatore-giocata)")
display(quantile_ottimali(per_giocatore, campi_giocatore).round(3))

# i valori più strani: lanci registrati più di 15 yard dietro la linea di scrimmage
(typed.dropDuplicates(play_cols)
      .filter(F.col("pass_length_num") < -15)
      .select("game_id", "play_id", "pass_length", "yards_gained", "pass_result",
              F.substring("play_description", 1, 110).alias("descrizione"))
      .show(truncate=False))
````
</details>

<details><summary>Cella 22 (code): dopo (aggiunto)</summary>

````python
import pandas as pd

K_TUKEY = 3.0   # regola di Tukey: 1,5 = box plot classico, 3 = outlier estremi ("far out")

def tukey_outlier(df, colonne, k=K_TUKEY, errore=0.0):
    """Regola di Tukey: un valore è outlier se è fuori da [Q1 - k*IQR, Q3 + k*IQR].
    Q1, mediana e Q3 con approxQuantile (errore 0 = quantili esatti); minimo, massimo e
    conteggi oltre i limiti in una sola passata. Restituisce una tabella, i dati non cambiano."""
    colonne = list(colonne)
    quartili = df.approxQuantile(colonne, [0.25, 0.5, 0.75], errore)   # una passata per tutte le colonne
    limiti = {}
    for c, q in zip(colonne, quartili):
        if q:                                   # colonna tutta nulla: niente da controllare
            iqr = q[2] - q[0]
            limiti[c] = (q[0], q[1], q[2], iqr, q[0] - k * iqr, q[2] + k * iqr)
    if not limiti:
        return pd.DataFrame()

    aggregati = []
    for c, (_, _, _, _, lo, hi) in limiti.items():
        aggregati += [F.count(c).alias(c + "__n"), F.min(c).alias(c + "__min"), F.max(c).alias(c + "__max"),
                      F.sum((F.col(c) < lo).cast("long")).alias(c + "__sotto"),
                      F.sum((F.col(c) > hi).cast("long")).alias(c + "__sopra")]
    r = df.agg(*aggregati).first().asDict()

    tab = pd.DataFrame([{"colonna": c, "n": r[c + "__n"], "min": r[c + "__min"], "Q1": q1, "mediana": med,
                         "Q3": q3, "max": r[c + "__max"], "IQR": iqr,
                         "limite_basso": lo, "limite_alto": hi,
                         "n_sotto": r[c + "__sotto"], "n_sopra": r[c + "__sopra"]}
                        for c, (q1, med, q3, iqr, lo, hi) in limiti.items()])
    tab["outlier_%"] = (100 * (tab.n_sotto + tab.n_sopra) / tab.n).round(2)
    return tab


campi_giocata = ["yards_to_go", "yards_gained", "expected_points_added", "pass_length", "dropback_duration"]
campi_giocatore = ["separation_at_pass_forward", "cushion", "rec_yards", "yards_after_catch",
                   "player_get_off", "time_to_pressure"]

# una riga per giocata: dentro la giocata il valore è sempre lo stesso; max ignora i null
# (dropback_duration è registrato solo sulle righe dei giocatori d'attacco)
per_giocata = typed.groupBy(*play_cols).agg(*[F.max(c + "_num").alias(c) for c in campi_giocata])
# una riga per giocatore-giocata; player_play è tutto stringa, quindi si converte qui
per_giocatore = player_play.select(*[F.expr(f"try_cast(`{c}` as double)").alias(c) for c in campi_giocatore])

print("Campi della giocata (una riga per giocata)")
display(tukey_outlier(per_giocata, campi_giocata).round(3))
print("Campi del giocatore (una riga per giocatore-giocata)")
display(tukey_outlier(per_giocatore, campi_giocatore).round(3))

# i valori più strani: lanci registrati più di 15 yard dietro la linea di scrimmage
(typed.dropDuplicates(play_cols)
      .filter(F.col("pass_length_num") < -15)
      .select("game_id", "play_id", "pass_length", "yards_gained", "pass_result",
              F.substring("play_description", 1, 110).alias("descrizione"))
      .show(truncate=False))
````
</details>

<details><summary>Cella 23 (markdown): prima (rimosso)</summary>

````markdown
**Che cosa dicono le tabelle.**

Campi della giocata:
- `yards_to_go`: la coda alta diventa rada all'1% (oltre 20 yard: situazioni dopo penalità o sack). La coda bassa contiene solo gli zeri delle giocate con `down = 0` (kickoff e trasformazioni), coerenti con il tipo di giocata;
- `yards_gained`: coda alta rada già al 2,5% (oltre 28 yard) e coda bassa allo 0,5% (sotto −12 yard). Sono le grandi giocate e i fumble recuperati dalla difesa: il minimo di −99 yard è un fumble riportato dalla difesa per tutto il campo. Eventi rari ma reali;
- `expected_points_added`: coda bassa rada al 2,5% (sotto circa −2,8) e alta all'1% (sopra circa 3,7): palle perse e grandi giocate, che pesano molto sul punteggio atteso. Reali;
- `dropback_duration`: coda alta all'1% (oltre circa 7 s, azioni lunghe in cui il quarterback scappa) e bassa allo 0,5% (sotto circa 1 s, lanci immediati). Reali;
- `pass_length`: la coda alta (oltre circa 43 yard) sono i lanci lunghi, reali. Il valore minimo di −70 invece non è plausibile: l'ultima tabella mostra le poche giocate con un lancio di oltre 15 yard dietro la linea, e in alcune la lunghezza non è coerente con la descrizione (per esempio −30 yard per un passaggio completato da 18). Sono probabili errori di registrazione.

Campi del giocatore:
- `separation_at_pass_forward` (oltre circa 10 yard, massimo circa 23), `cushion` (oltre circa 13 yard), `rec_yards` e `yards_after_catch` (code al 2,5%): ricevitori completamente liberi, difensori schierati lontano, grandi guadagni. Reali;
- `player_get_off`: nessun outlier in alto perché il campo è **tagliato a 2,0 s** (il massimo è esattamente 2,0). La coda bassa (sotto circa 0,45 s) sono partenze molto rapide, ancora plausibili;
- `time_to_pressure`: coda alta al 2,5% (oltre 5,7 s, pressione che arriva tardi in azioni lunghe). Reale.

**Decisione.** Non correggiamo nulla in questa tabella: quasi tutti gli estremi sono giocate rare ma vere. L'unico caso sospetto è `pass_length` molto negativo, che riguarda pochissime giocate e una colonna che le nostre analisi non usano. La gestione degli outlier per i modelli si fa nel notebook 05, sulle sole feature usate e con le soglie calcolate sul training.
````
</details>

<details><summary>Cella 23 (markdown): dopo (aggiunto)</summary>

````markdown
**Che cosa dicono le tabelle** (regola di Tukey, k = 3).

Campi della giocata (114.954 giocate):
- `yards_to_go`: nessun outlier in basso; in alto 601 giocate (0,52%) oltre 22 yard da fare, fino a 40. Sono situazioni dopo penalità o sack. Gli zeri sono le giocate con `down = 0` (kickoff e trasformazioni), dentro i limiti;
- `yards_gained`: 65 giocate sotto −24 yard e 1.850 sopra 32 yard (1,67% in tutto). Sono le grandi giocate e i fumble recuperati dalla difesa: il minimo di −99 yard è un fumble riportato dalla difesa per tutto il campo. Eventi rari ma reali;
- `expected_points_added`: 1.061 giocate sotto −4,97 e 285 sopra 4,93 (1,17%). Sono palle perse e grandi giocate, che pesano molto sul punteggio atteso. La coda bassa è più lunga perché una palla persa costa più punti attesi di quanti ne faccia guadagnare una grande giocata. Reali;
- `dropback_duration`: 323 giocate (0,72%) oltre 7,5 s, fino a 14,2 s: azioni lunghe in cui il quarterback scappa. Nessun outlier in basso. Reali;
- `pass_length`: 309 lanci oltre 46 yard, cioè i lanci lunghi, reali. In basso c'è **un solo** outlier, il valore −70. L'ultima tabella mostra le giocate con un lancio registrato più di 15 yard dietro la linea: −70 è un sack con fumble, quindi senza un vero lancio, e −30 è un passaggio completato da 18 yard. Sono probabili errori di registrazione; gli altri tre (−16, −17, −19) restano dentro il limite di −31 e sono giocate particolari: un *intentional grounding*, un intercetto e un fumble.

Campi del giocatore:
- `separation_at_pass_forward`: 76 righe (0,16%) oltre 13,1 yard, fino a 22,8: ricevitori completamente liberi. Reali;
- `rec_yards` (74 oltre 49 yard) e `yards_after_catch` (67 oltre 28 yard): grandi guadagni. Reali;
- `time_to_pressure`: 35 righe (0,92%) oltre 6,7 s, pressione che arriva tardi in azioni lunghe. Reale;
- `cushion` e `player_get_off`: nessun outlier. Per `player_get_off` il limite alto (2,24 s) è sopra il massimo, che vale esattamente 2,0 s perché **il campo è tagliato a 2,0 s**.

**Decisione.** Non correggiamo nulla in questa tabella: quasi tutti gli estremi sono giocate rare ma vere. L'unico caso sospetto è `pass_length` molto negativo, che riguarda pochissime giocate e una colonna che le nostre analisi non usano. La gestione degli outlier per i modelli si fa nel notebook 05, sulle sole feature usate e con i limiti calcolati sul training.
````
</details>

### `01_data_understanding/01d_game_tracking.ipynb`

<details><summary>Cella 15 (markdown): prima (rimosso)</summary>

````markdown
### Outlier (metodo dei quantili)

Usiamo il metodo dei quantili del Lab 2 (notebook 02, *Data Quality Assessment and Cleaning*): `approxQuantile` per vedere dove cadono i valori nelle code della distribuzione. La regola per decidere da quale quantile un valore è outlier è la stessa in tutti i notebook del progetto:

1. per ogni colonna e per ogni lato si calcolano i quantili 5%, 2,5%, 1%, 0,5% e 0,1% (e i simmetrici 95%…99,9%);
2. per ogni passo verso l'estremo si misura di quanto cambia il valore per ogni punto percentuale, in unità di IQR (nel corpo della distribuzione un punto percentuale vale circa 0,02 IQR);
3. il **quantile ottimale** è il primo livello oltre il quale il passo supera 0,5 IQR: da lì in poi i valori sono pochi e isolati. In una distribuzione normale questo succede solo oltre lo 0,5%, quindi un quantile ottimale all'1% o più indica una coda più lunga del normale;
4. se una coda non supera mai la soglia, quel lato non ha outlier.

Un valore oltre la soglia viene solo **segnalato**. Come nel Lab, prima di chiamarlo errore controlliamo se è impossibile o soltanto raro. In questo notebook **non modifichiamo nessun dato**.

Le colonne controllate sono `s`, `a` e `dis`. Restano fuori `x` e `y`, già confrontati con i limiti del campo nella cella 10, e `o` e `dir`, che sono angoli: 0° e 360° sono lo stesso valore, quindi non esistono valori estremi. `approxQuantile` calcola i quantili di tutte le colonne con una sola passata sulle 22,6 milioni di rilevazioni.
````
</details>

<details><summary>Cella 15 (markdown): dopo (aggiunto)</summary>

````markdown
### Outlier (regola di Tukey, k = 3)

Usiamo la **regola di Tukey** (Slides 05, *fences*): con Q1 e Q3 il primo e il terzo quartile e IQR = Q3 − Q1, un valore è outlier se cade fuori dall'intervallo

$$[\,Q1 - k \cdot IQR,\; Q3 + k \cdot IQR\,]$$

Nel box plot classico k = 1,5. Noi usiamo **k = 3**, il limite che Tukey chiama *far out* (outlier estremi):
- con k = 1,5 in una distribuzione normale cade fuori circa lo 0,7% dei valori, e in distribuzioni asimmetriche come le nostre (yard, tempi, velocità) molti di più: quasi tutti sarebbero giocate rare ma reali;
- con k = 3 in una normale cade fuori circa 1 valore su 400.000 (i limiti sono a ±4,7 deviazioni standard dalla media): restano segnalati solo i valori davvero lontani dal resto.

La regola usa solo i quartili, che gli stessi outlier non spostano. Il limite di un lato può cadere oltre il minimo o il massimo possibile della variabile: in quel caso da quel lato non ci sono outlier.

Un valore oltre i limiti viene solo **segnalato**: prima di chiamarlo errore controlliamo se è impossibile o soltanto raro. In questo notebook **non modifichiamo nessun dato**.

Le colonne controllate sono `s`, `a` e `dis`. Restano fuori `x` e `y`, già confrontati con i limiti del campo nella cella 10, e `o` e `dir`, che sono angoli: 0° e 360° sono lo stesso valore, quindi non esistono valori estremi. `approxQuantile` calcola i quartili di tutte le colonne con una sola passata sulle 22,6 milioni di rilevazioni; con questo volume usiamo un errore relativo di 0,0001 invece dei quartili esatti.
````
</details>

<details><summary>Cella 16 (code): prima (rimosso)</summary>

````python
def quantile_ottimali(df, colonne, livelli=(0.05, 0.025, 0.01, 0.005, 0.001),
                      soglia_iqr=0.5, errore=0.0001, min_oss=5):
    """Metodo dei quantili (Lab 2, notebook 02): approxQuantile sulle code della distribuzione.
    Per ogni colonna e per ogni lato cerca il quantile 'ottimale', cioè il primo livello oltre il
    quale la coda diventa rada: spostarsi di un punto percentuale verso l'estremo cambia il valore
    di più di `soglia_iqr` volte l'IQR. Restituisce soglie e conteggi; non modifica i dati."""
    livelli = sorted(livelli, reverse=True)                  # dal meno estremo al più estremo
    probs = sorted({0.0, 0.25, 0.5, 0.75, 1.0, *livelli, *[1 - p for p in livelli]})
    tutti = df.approxQuantile(list(colonne), probs, errore)  # una sola passata per tutte le colonne
    n_oss = df.agg(*[F.count(c).alias(c) for c in colonne]).first().asDict()

    righe = []
    for c, valori in zip(colonne, tutti):
        if not valori:                       # colonna tutta nulla: niente da controllare
            continue
        q = dict(zip(probs, valori))
        n = n_oss[c]
        iqr = q[0.75] - q[0.25]
        scala = iqr if iqr > 0 else q[1 - livelli[0]] - q[livelli[0]]   # IQR nullo: uso p95 - p5
        riga = {"colonna": c, "n": n, "min": q[0.0], "p1": q[0.01], "mediana": q[0.5],
                "p99": q[0.99], "max": q[1.0], "IQR": iqr}
        for lato in ("basso", "alto"):
            ottimo = None
            usabili = [p for p in livelli if p * n >= min_oss]   # livelli con almeno min_oss valori oltre
            for p, p_next in zip(usabili, usabili[1:]):
                a, b = (q[p], q[p_next]) if lato == "basso" else (q[1 - p], q[1 - p_next])
                passo = abs(b - a) / (100 * (p - p_next)) / scala if scala > 0 else 0.0
                if passo > soglia_iqr:
                    ottimo = p
                    break
            riga[f"q_ottimale_{lato}"] = ottimo
            riga[f"soglia_{lato}"] = None if ottimo is None else (q[ottimo] if lato == "basso" else q[1 - ottimo])
        righe.append(riga)
    tab = pd.DataFrame(righe)
    if tab.empty:
        return tab

    # quanti valori cadono oltre le soglie trovate (una sola passata)
    conta = []
    for _, r in tab.iterrows():
        c = r["colonna"]
        conta.append(F.sum((F.col(c) < r["soglia_basso"]).cast("int")).alias(c + "__basso")
                     if pd.notna(r["soglia_basso"]) else F.lit(0).alias(c + "__basso"))
        conta.append(F.sum((F.col(c) > r["soglia_alto"]).cast("int")).alias(c + "__alto")
                     if pd.notna(r["soglia_alto"]) else F.lit(0).alias(c + "__alto"))
    cnt = df.agg(*conta).first().asDict()
    tab["n_sotto"] = [cnt[c + "__basso"] for c in tab.colonna]
    tab["n_sopra"] = [cnt[c + "__alto"] for c in tab.colonna]
    tab["outlier_%"] = (100 * (tab.n_sotto + tab.n_sopra) / tab.n).round(2)
    return tab


display(quantile_ottimali(tracking, ["s", "a", "dis"]).round(3))

# confronto con i limiti fisici (stesse soglie del notebook 01f)
SPEED_MAX, ACC_MAX = 12.0, 15.0   # yd/s e yd/s²: oltre, il movimento di un giocatore non è plausibile
tracking.agg(
    F.count("*").alias("rilevazioni"),
    F.sum((F.col("s") > SPEED_MAX).cast("long")).alias("s_oltre_12"),
    F.sum((F.col("a") > ACC_MAX).cast("long")).alias("a_oltre_15"),
    F.countDistinct(F.when(F.col("s") > SPEED_MAX, F.concat_ws("-", *key_cols))).alias("traiettorie_con_s_oltre_12"),
).show(truncate=False)
````
</details>

<details><summary>Cella 16 (code): dopo (aggiunto)</summary>

````python
import pandas as pd

K_TUKEY = 3.0   # regola di Tukey: 1,5 = box plot classico, 3 = outlier estremi ("far out")

def tukey_outlier(df, colonne, k=K_TUKEY, errore=0.0):
    """Regola di Tukey: un valore è outlier se è fuori da [Q1 - k*IQR, Q3 + k*IQR].
    Q1, mediana e Q3 con approxQuantile (errore 0 = quantili esatti); minimo, massimo e
    conteggi oltre i limiti in una sola passata. Restituisce una tabella, i dati non cambiano."""
    colonne = list(colonne)
    quartili = df.approxQuantile(colonne, [0.25, 0.5, 0.75], errore)   # una passata per tutte le colonne
    limiti = {}
    for c, q in zip(colonne, quartili):
        if q:                                   # colonna tutta nulla: niente da controllare
            iqr = q[2] - q[0]
            limiti[c] = (q[0], q[1], q[2], iqr, q[0] - k * iqr, q[2] + k * iqr)
    if not limiti:
        return pd.DataFrame()

    aggregati = []
    for c, (_, _, _, _, lo, hi) in limiti.items():
        aggregati += [F.count(c).alias(c + "__n"), F.min(c).alias(c + "__min"), F.max(c).alias(c + "__max"),
                      F.sum((F.col(c) < lo).cast("long")).alias(c + "__sotto"),
                      F.sum((F.col(c) > hi).cast("long")).alias(c + "__sopra")]
    r = df.agg(*aggregati).first().asDict()

    tab = pd.DataFrame([{"colonna": c, "n": r[c + "__n"], "min": r[c + "__min"], "Q1": q1, "mediana": med,
                         "Q3": q3, "max": r[c + "__max"], "IQR": iqr,
                         "limite_basso": lo, "limite_alto": hi,
                         "n_sotto": r[c + "__sotto"], "n_sopra": r[c + "__sopra"]}
                        for c, (q1, med, q3, iqr, lo, hi) in limiti.items()])
    tab["outlier_%"] = (100 * (tab.n_sotto + tab.n_sopra) / tab.n).round(2)
    return tab


display(tukey_outlier(tracking, ["s", "a", "dis"], errore=0.0001).round(3))

# confronto con i limiti fisici (stesse soglie del notebook 01f)
SPEED_MAX, ACC_MAX = 12.0, 15.0   # yd/s e yd/s²: oltre, il movimento di un giocatore non è plausibile
tracking.agg(
    F.count("*").alias("rilevazioni"),
    F.sum((F.col("s") > SPEED_MAX).cast("long")).alias("s_oltre_12"),
    F.sum((F.col("a") > ACC_MAX).cast("long")).alias("a_oltre_15"),
    F.countDistinct(F.when(F.col("s") > SPEED_MAX, F.concat_ws("-", *key_cols))).alias("traiettorie_con_s_oltre_12"),
).show(truncate=False)
````
</details>

<details><summary>Cella 17 (markdown): prima (rimosso)</summary>

````markdown
**Che cosa dice il controllo.** La coda alta di `s` diventa rada intorno allo 0,5% (sopra circa 8,6 yd/s) e quella di `a` intorno all'1% (sopra circa 5,2 yd/s²): centinaia di migliaia di rilevazioni. Sono però normali scatti e accelerazioni di giocatori NFL, non errori. È l'esempio di come un outlier statistico non sia per forza un dato sbagliato.

Gli errori veri si riconoscono con i limiti fisici: le rilevazioni sopra 12 yd/s o 15 yd/s² sono pochissime (vedi la seconda tabella) e si concentrano in poche traiettorie. Le accelerazioni negative, invece, sono già state trovate sopra e vengono rimosse in 02b.

**Decisione.** Qui non modifichiamo nulla. Le velocità impossibili riguardano una quota trascurabile delle rilevazioni e vengono controllate dove i dati si usano: nel notebook 05 sulle feature del tracking (`speed_at_throw` ha massimo 10,16 yd/s, nessun valore impossibile) e nel notebook 04 sulle traiettorie dei motif.
````
</details>

<details><summary>Cella 17 (markdown): dopo (aggiunto)</summary>

````markdown
**Che cosa dice il controllo** (regola di Tukey, k = 3, su 22.654.290 rilevazioni).

- `s` (velocità): limite alto 12,46 yd/s, superato da **88 rilevazioni**. Il limite statistico cade quasi esattamente sul limite fisico di 12 yd/s (98 rilevazioni, in 9 traiettorie, nella seconda tabella): oltre questa velocità nessun giocatore NFL corre, quindi questi valori sono errori di rilevazione. Il massimo è 16,9 yd/s.
- `dis` (distanza percorsa in 0,1 s): limite alto 1,28 yd, superato da **530 rilevazioni**. 1,28 yd in un decimo di secondo equivalgono a 12,8 yd/s, quindi anche questi sono per lo più salti di posizione, non movimenti reali (massimo 16,9 yd in 0,1 s).
- `a` (accelerazione): limite alto 7,09 yd/s², superato da **8.985 rilevazioni** (0,04%), e limite basso −4,18 yd/s², superato da **24** delle accelerazioni negative trovate sopra. La maggior parte dei valori alti, tra 7 e 15 yd/s², sono partenze esplosive reali; solo le 18 rilevazioni oltre 15 yd/s² (massimo 33,8) sono fisicamente impossibili.

In tutto gli outlier sono meno dello 0,05% delle rilevazioni di ogni colonna. Con k = 3 la regola di Tukey trova quasi solo i valori impossibili. L'eccezione è `a`, dove segnala anche partenze molto rapide ma vere: un outlier statistico non è per forza un dato sbagliato.

**Decisione.** Qui non modifichiamo nulla. I valori impossibili riguardano una quota trascurabile delle rilevazioni e poche traiettorie. Vengono controllati dove i dati si usano: nel notebook 05 sulle feature del tracking (`speed_at_throw` ha massimo 10,16 yd/s, nessun valore impossibile) e nel notebook 04 sulle traiettorie dei motif. Le accelerazioni negative vengono rimosse in 02b.
````
</details>

### `01_data_understanding/01e_combine_results.ipynb`

<details><summary>Cella 18 (markdown): prima (rimosso)</summary>

````markdown
## Outliers (quantile method)

We use the quantile method from Lab 2 (notebook 02, *Data Quality Assessment and Cleaning*): `approxQuantile` shows where the values fall in the tails of each distribution. The rule that decides from which quantile a value is an outlier is the same in every notebook of the project:

1. for each column and each side we compute the 5%, 2.5%, 1%, 0.5% and 0.1% quantiles (and the symmetric 95%…99.9%);
2. for each step towards the extreme we measure how much the value changes per percentage point, in IQR units (in the body of a distribution one percentage point is about 0.02 IQR);
3. the **optimal quantile** is the first level beyond which the step exceeds 0.5 IQR: from there on the values are few and isolated. In a normal distribution this happens only beyond 0.5%, so an optimal quantile at 1% or more means a tail longer than normal;
4. if a tail never exceeds the threshold, that side has no outliers.

A value beyond the threshold is only **flagged**. As in the Lab, before calling it an error we check whether it is impossible or just rare. This notebook **does not modify any data**.

**Within each position group.** Combine measurements depend strongly on the position: a 330-lb offensive lineman is normal, a 330-lb receiver is not. The quantiles are therefore computed separately for each `combine_position`. The groups are small (from about ten to 122 players with a result, depending on the drill), so the function accepts quantile levels with at least one value beyond them (`min_obs=1`).

The results were read without `nullValue="NA"`, so the measurements are strings: they are cast to numbers in a local copy for this check. `combine_results` is not changed.
````
</details>

<details><summary>Cella 18 (markdown): dopo (aggiunto)</summary>

````markdown
## Outliers (Tukey's rule, k = 3)

We use **Tukey's rule** (Slides 05, *fences*): with Q1 and Q3 the first and third quartile and IQR = Q3 − Q1, a value is an outlier if it lies outside the interval

$$[\,Q1 - k \cdot IQR,\; Q3 + k \cdot IQR\,]$$

The classic box plot uses k = 1.5. We use **k = 3**, the fence Tukey calls *far out* (extreme outliers):
- with k = 1.5, about 0.7% of the values of a normal distribution fall outside, and many more in skewed distributions like ours (times, speeds, counts): almost all of them would be rare but real values;
- with k = 3, about 1 value in 400,000 of a normal distribution falls outside (the fences are at ±4.7 standard deviations from the mean): only values really far from the rest are flagged.

The rule uses only the quartiles, which the outliers themselves do not move. A fence can lie beyond the smallest or largest possible value of the variable: then that side has no outliers.

A value beyond the fences is only **flagged**: before calling it an error we check whether it is impossible or just rare. This notebook **does not modify any data**.

**Within each position group.** Combine measurements depend strongly on the position: a 330-lb offensive lineman is normal, a 330-lb receiver is not. The quartiles and fences are therefore computed separately for each `combine_position`, with exact quartiles (the groups are small).

The results were read without `nullValue="NA"`, so the measurements are strings: they are cast to numbers in a local copy for this check. `combine_results` is not changed.
````
</details>

<details><summary>Cella 19 (code): prima (rimosso)</summary>

````python
def optimal_quantile_outliers(df, columns, levels=(0.05, 0.025, 0.01, 0.005, 0.001),
                              iqr_step=0.5, rel_error=0.0001, min_obs=5):
    """Quantile method (Lab 2, notebook 02): approxQuantile on the tails of each distribution.
    For each column and each side, the 'optimal' quantile is the first level beyond which the
    tail becomes sparse: moving one percentage point further out changes the value by more than
    `iqr_step` times the IQR. Returns thresholds and counts; the data are not modified."""
    levels = sorted(levels, reverse=True)                     # from least to most extreme
    probs = sorted({0.0, 0.25, 0.5, 0.75, 1.0, *levels, *[1 - p for p in levels]})
    all_q = df.approxQuantile(list(columns), probs, rel_error)  # one pass for all columns
    n_obs = df.agg(*[F.count(c).alias(c) for c in columns]).first().asDict()

    rows = []
    for c, values in zip(columns, all_q):
        if not values:                       # all-null column: nothing to check
            continue
        q = dict(zip(probs, values))
        n = n_obs[c]
        iqr = q[0.75] - q[0.25]
        scale = iqr if iqr > 0 else q[1 - levels[0]] - q[levels[0]]   # zero IQR: use p95 - p5
        row = {"column": c, "n": n, "min": q[0.0], "p1": q[0.01], "median": q[0.5],
               "p99": q[0.99], "max": q[1.0], "IQR": iqr}
        for side in ("low", "high"):
            optimum = None
            usable = [p for p in levels if p * n >= min_obs]       # levels with at least min_obs values beyond
            for p, p_next in zip(usable, usable[1:]):
                a, b = (q[p], q[p_next]) if side == "low" else (q[1 - p], q[1 - p_next])
                step = abs(b - a) / (100 * (p - p_next)) / scale if scale > 0 else 0.0
                if step > iqr_step:
                    optimum = p
                    break
            row[f"optimal_q_{side}"] = optimum
            row[f"threshold_{side}"] = None if optimum is None else (q[optimum] if side == "low" else q[1 - optimum])
        rows.append(row)
    tab = pd.DataFrame(rows)
    if tab.empty:
        return tab

    # how many values fall beyond the thresholds (one pass)
    counts = []
    for _, r in tab.iterrows():
        c = r["column"]
        counts.append(F.sum((F.col(c) < r["threshold_low"]).cast("int")).alias(c + "__low")
                      if pd.notna(r["threshold_low"]) else F.lit(0).alias(c + "__low"))
        counts.append(F.sum((F.col(c) > r["threshold_high"]).cast("int")).alias(c + "__high")
                      if pd.notna(r["threshold_high"]) else F.lit(0).alias(c + "__high"))
    cnt = df.agg(*counts).first().asDict()
    tab["n_below"] = [cnt[c + "__low"] for c in tab.column]
    tab["n_above"] = [cnt[c + "__high"] for c in tab.column]
    tab["outlier_%"] = (100 * (tab.n_below + tab.n_above) / tab.n).round(2)
    return tab


measures = ["combine_height", "combine_weight", "hand_size", "arm_length", "wing_span",
            "ten_yd_split", "forty", "vertical", "broad_jump", "three_cone", "short_shuttle", "bench_reps"]
numeric = combine_results.select("combine_position",
                                 *[F.expr(f"try_cast({c} as double)").alias(c) for c in measures])

per_position = []
for pos in sorted(r[0] for r in numeric.select("combine_position").distinct().collect()):
    t = optimal_quantile_outliers(numeric.filter(F.col("combine_position") == pos), measures, min_obs=1)
    per_position.append(t.assign(position=pos))
per_position = pd.concat(per_position)[["position", "column", "n", "min", "p1", "median", "p99", "max",
                                         "optimal_q_low", "threshold_low", "n_below",
                                         "optimal_q_high", "threshold_high", "n_above"]]

flagged = per_position[(per_position.n_below + per_position.n_above) > 0]
print(f"position-measure pairs checked: {len(per_position)}, with a sparse tail: {len(flagged)}")
display(flagged.round(2))
````
</details>

<details><summary>Cella 19 (code): dopo (aggiunto)</summary>

````python
import pandas as pd

K_TUKEY = 3.0   # Tukey's rule: 1.5 = classic box plot, 3 = extreme ("far out") outliers

def tukey_outliers(df, columns, k=K_TUKEY, rel_error=0.0):
    """Tukey's rule: a value is an outlier if it lies outside [Q1 - k*IQR, Q3 + k*IQR].
    Q1, median and Q3 with approxQuantile (rel_error 0 = exact quantiles); min, max and the
    counts beyond the fences in one pass. Returns a table; the data are not modified."""
    columns = list(columns)
    quartiles = df.approxQuantile(columns, [0.25, 0.5, 0.75], rel_error)   # one pass for all columns
    fences = {}
    for c, q in zip(columns, quartiles):
        if q:                                   # all-null column: nothing to check
            iqr = q[2] - q[0]
            fences[c] = (q[0], q[1], q[2], iqr, q[0] - k * iqr, q[2] + k * iqr)
    if not fences:
        return pd.DataFrame()

    aggs = []
    for c, (_, _, _, _, lo, hi) in fences.items():
        aggs += [F.count(c).alias(c + "__n"), F.min(c).alias(c + "__min"), F.max(c).alias(c + "__max"),
                 F.sum((F.col(c) < lo).cast("long")).alias(c + "__below"),
                 F.sum((F.col(c) > hi).cast("long")).alias(c + "__above")]
    r = df.agg(*aggs).first().asDict()

    tab = pd.DataFrame([{"column": c, "n": r[c + "__n"], "min": r[c + "__min"], "Q1": q1, "median": med,
                         "Q3": q3, "max": r[c + "__max"], "IQR": iqr,
                         "low_fence": lo, "high_fence": hi,
                         "n_below": r[c + "__below"], "n_above": r[c + "__above"]}
                        for c, (q1, med, q3, iqr, lo, hi) in fences.items()])
    tab["outlier_%"] = (100 * (tab.n_below + tab.n_above) / tab.n).round(2)
    return tab


measures = ["combine_height", "combine_weight", "hand_size", "arm_length", "wing_span",
            "ten_yd_split", "forty", "vertical", "broad_jump", "three_cone", "short_shuttle", "bench_reps"]
numeric = combine_results.select("combine_position",
                                 *[F.expr(f"try_cast({c} as double)").alias(c) for c in measures])

per_position = []
for pos in sorted(r[0] for r in numeric.select("combine_position").distinct().collect()):
    t = tukey_outliers(numeric.filter(F.col("combine_position") == pos), measures)
    per_position.append(t.assign(position=pos))
per_position = pd.concat(per_position)[["position", "column", "n", "min", "Q1", "median", "Q3", "max",
                                         "low_fence", "high_fence", "n_below", "n_above"]]

flagged = per_position[(per_position.n_below + per_position.n_above) > 0]
print(f"position-measure pairs checked: {len(per_position)}, with at least one outlier: {len(flagged)}")
display(flagged.round(2))
````
</details>

<details><summary>Cella 20 (markdown): prima (rimosso)</summary>

````markdown
**Result.** Only `combine_weight` has a sparse tail, in two groups, each time for the 3 heaviest players: defensive backs above about 215 lb (maximum 231) and offensive linemen above about 341 lb (maximum 374). Both are plausible body weights (a heavy safety, a very large tackle), not recording errors. All drill results lie within normal ranges for their position: for example, the 40-yard dash goes from 4.28 s to 5.48 s.

**Decision.** No value is changed or removed.
````
</details>

<details><summary>Cella 20 (markdown): dopo (aggiunto)</summary>

````markdown
**Result** (Tukey's rule, k = 3, within each position group). Of the 60 position–measure pairs checked, only one has an outlier: one **offensive lineman weighing 374 lb**, above the high fence of 366 lb (OL quartiles 306 and 321 lb, median 313). This is a plausible body weight for a very large tackle, not a recording error. Every other measurement, drills included, lies within the fences of its position group.

**Decision.** No value is changed or removed.
````
</details>

### `01_data_understanding/01f_combine_tracking.ipynb`

<details><summary>Cella 15 (markdown): prima (rimosso)</summary>

````markdown
### Outliers (quantile method)

We use the quantile method from Lab 2 (notebook 02, *Data Quality Assessment and Cleaning*): `approxQuantile` shows where the values fall in the tails of each distribution. The rule that decides from which quantile a value is an outlier is the same in every notebook of the project:

1. for each column and each side we compute the 5%, 2.5%, 1%, 0.5% and 0.1% quantiles (and the symmetric 95%…99.9%);
2. for each step towards the extreme we measure how much the value changes per percentage point, in IQR units (in the body of a distribution one percentage point is about 0.02 IQR);
3. the **optimal quantile** is the first level beyond which the step exceeds 0.5 IQR: from there on the values are few and isolated. In a normal distribution this happens only beyond 0.5%, so an optimal quantile at 1% or more means a tail longer than normal;
4. if a tail never exceeds the threshold, that side has no outliers.

A value beyond the threshold is only **flagged**. As in the Lab, before calling it an error we check whether it is impossible or just rare. This notebook **does not modify any data**.

The check uses `PLAYER` rows only: the table above shows that the ball legitimately moves much faster than any athlete, so mixing the two would hide the players' tails. The columns are `s`, `a` and `dis`; `x` and `y` are positions on the drill field and `dir` is an angle, so they have no meaningful extremes.
````
</details>

<details><summary>Cella 15 (markdown): dopo (aggiunto)</summary>

````markdown
### Outliers (Tukey's rule, k = 3)

We use **Tukey's rule** (Slides 05, *fences*): with Q1 and Q3 the first and third quartile and IQR = Q3 − Q1, a value is an outlier if it lies outside the interval

$$[\,Q1 - k \cdot IQR,\; Q3 + k \cdot IQR\,]$$

The classic box plot uses k = 1.5. We use **k = 3**, the fence Tukey calls *far out* (extreme outliers):
- with k = 1.5, about 0.7% of the values of a normal distribution fall outside, and many more in skewed distributions like ours (times, speeds, counts): almost all of them would be rare but real values;
- with k = 3, about 1 value in 400,000 of a normal distribution falls outside (the fences are at ±4.7 standard deviations from the mean): only values really far from the rest are flagged.

The rule uses only the quartiles, which the outliers themselves do not move. A fence can lie beyond the smallest or largest possible value of the variable: then that side has no outliers.

A value beyond the fences is only **flagged**: before calling it an error we check whether it is impossible or just rare. This notebook **does not modify any data**.

The check uses `PLAYER` rows only: the table above shows that the ball legitimately moves much faster than any athlete, so mixing the two would hide the players' tails. The columns are `s`, `a` and `dis`; `x` and `y` are positions on the drill field and `dir` is an angle, so they have no meaningful extremes.
````
</details>

<details><summary>Cella 16 (code): prima (rimosso)</summary>

````python
def optimal_quantile_outliers(df, columns, levels=(0.05, 0.025, 0.01, 0.005, 0.001),
                              iqr_step=0.5, rel_error=0.0001, min_obs=5):
    """Quantile method (Lab 2, notebook 02): approxQuantile on the tails of each distribution.
    For each column and each side, the 'optimal' quantile is the first level beyond which the
    tail becomes sparse: moving one percentage point further out changes the value by more than
    `iqr_step` times the IQR. Returns thresholds and counts; the data are not modified."""
    levels = sorted(levels, reverse=True)                     # from least to most extreme
    probs = sorted({0.0, 0.25, 0.5, 0.75, 1.0, *levels, *[1 - p for p in levels]})
    all_q = df.approxQuantile(list(columns), probs, rel_error)  # one pass for all columns
    n_obs = df.agg(*[F.count(c).alias(c) for c in columns]).first().asDict()

    rows = []
    for c, values in zip(columns, all_q):
        if not values:                       # all-null column: nothing to check
            continue
        q = dict(zip(probs, values))
        n = n_obs[c]
        iqr = q[0.75] - q[0.25]
        scale = iqr if iqr > 0 else q[1 - levels[0]] - q[levels[0]]   # zero IQR: use p95 - p5
        row = {"column": c, "n": n, "min": q[0.0], "p1": q[0.01], "median": q[0.5],
               "p99": q[0.99], "max": q[1.0], "IQR": iqr}
        for side in ("low", "high"):
            optimum = None
            usable = [p for p in levels if p * n >= min_obs]       # levels with at least min_obs values beyond
            for p, p_next in zip(usable, usable[1:]):
                a, b = (q[p], q[p_next]) if side == "low" else (q[1 - p], q[1 - p_next])
                step = abs(b - a) / (100 * (p - p_next)) / scale if scale > 0 else 0.0
                if step > iqr_step:
                    optimum = p
                    break
            row[f"optimal_q_{side}"] = optimum
            row[f"threshold_{side}"] = None if optimum is None else (q[optimum] if side == "low" else q[1 - optimum])
        rows.append(row)
    tab = pd.DataFrame(rows)
    if tab.empty:
        return tab

    # how many values fall beyond the thresholds (one pass)
    counts = []
    for _, r in tab.iterrows():
        c = r["column"]
        counts.append(F.sum((F.col(c) < r["threshold_low"]).cast("int")).alias(c + "__low")
                      if pd.notna(r["threshold_low"]) else F.lit(0).alias(c + "__low"))
        counts.append(F.sum((F.col(c) > r["threshold_high"]).cast("int")).alias(c + "__high")
                      if pd.notna(r["threshold_high"]) else F.lit(0).alias(c + "__high"))
    cnt = df.agg(*counts).first().asDict()
    tab["n_below"] = [cnt[c + "__low"] for c in tab.column]
    tab["n_above"] = [cnt[c + "__high"] for c in tab.column]
    tab["outlier_%"] = (100 * (tab.n_below + tab.n_above) / tab.n).round(2)
    return tab


players_only = tracking.filter(F.col("entity_type") == "PLAYER")
display(optimal_quantile_outliers(players_only, ["s", "a", "dis"]).round(3))
````
</details>

<details><summary>Cella 16 (code): dopo (aggiunto)</summary>

````python
import pandas as pd

K_TUKEY = 3.0   # Tukey's rule: 1.5 = classic box plot, 3 = extreme ("far out") outliers

def tukey_outliers(df, columns, k=K_TUKEY, rel_error=0.0):
    """Tukey's rule: a value is an outlier if it lies outside [Q1 - k*IQR, Q3 + k*IQR].
    Q1, median and Q3 with approxQuantile (rel_error 0 = exact quantiles); min, max and the
    counts beyond the fences in one pass. Returns a table; the data are not modified."""
    columns = list(columns)
    quartiles = df.approxQuantile(columns, [0.25, 0.5, 0.75], rel_error)   # one pass for all columns
    fences = {}
    for c, q in zip(columns, quartiles):
        if q:                                   # all-null column: nothing to check
            iqr = q[2] - q[0]
            fences[c] = (q[0], q[1], q[2], iqr, q[0] - k * iqr, q[2] + k * iqr)
    if not fences:
        return pd.DataFrame()

    aggs = []
    for c, (_, _, _, _, lo, hi) in fences.items():
        aggs += [F.count(c).alias(c + "__n"), F.min(c).alias(c + "__min"), F.max(c).alias(c + "__max"),
                 F.sum((F.col(c) < lo).cast("long")).alias(c + "__below"),
                 F.sum((F.col(c) > hi).cast("long")).alias(c + "__above")]
    r = df.agg(*aggs).first().asDict()

    tab = pd.DataFrame([{"column": c, "n": r[c + "__n"], "min": r[c + "__min"], "Q1": q1, "median": med,
                         "Q3": q3, "max": r[c + "__max"], "IQR": iqr,
                         "low_fence": lo, "high_fence": hi,
                         "n_below": r[c + "__below"], "n_above": r[c + "__above"]}
                        for c, (q1, med, q3, iqr, lo, hi) in fences.items()])
    tab["outlier_%"] = (100 * (tab.n_below + tab.n_above) / tab.n).round(2)
    return tab


players_only = tracking.filter(F.col("entity_type") == "PLAYER")
display(tukey_outliers(players_only, ["s", "a", "dis"], rel_error=0.0001).round(3))
````
</details>

<details><summary>Cella 17 (markdown): prima (rimosso)</summary>

````markdown
**Result.**
- `s` and `dis`: no sparse tail. The fastest speed, about 11.9 yd/s in the 40-yard dash, is what the best sprinters reach.
- `a`: the top 0.5% (above about 7.8 yd/s²) is flagged. These are explosive starts, and no player row exceeds the physical limit of 15 yd/s² (table above).

**Decision.** These are rare but real values. Nothing is changed.
````
</details>

<details><summary>Cella 17 (markdown): dopo (aggiunto)</summary>

````markdown
**Result** (Tukey's rule, k = 3, 431,094 `PLAYER` rows): **no outliers** in `s`, `a` or `dis`.
- `s`: fences −12.1 and 21.9 yd/s. The fastest speed, 11.85 yd/s in the 40-yard dash, is what the best sprinters reach.
- `a`: high fence 12.7 yd/s², maximum 10.7 yd/s². These are explosive starts, all below the physical limit of 15 yd/s² (table above).
- `dis`: high fence 1.80 yd per frame, maximum 1.44.

The Combine data are recorded in controlled drills and have no tracking jumps like the ones in the game data (notebook 01d). The only extreme values are the ball's, which are excluded from this check.

**Decision.** Nothing is changed.
````
</details>

### `01_data_understanding/01g_career_successes.ipynb`

<details><summary>Cella 15 (markdown): prima (rimosso)</summary>

````markdown
## Outliers (quantile method)

We use the quantile method from Lab 2 (notebook 02, *Data Quality Assessment and Cleaning*): `approxQuantile` shows where the values fall in the tails of each distribution. The rule that decides from which quantile a value is an outlier is the same in every notebook of the project:

1. for each column and each side we compute the 5%, 2.5%, 1%, 0.5% and 0.1% quantiles (and the symmetric 95%…99.9%);
2. for each step towards the extreme we measure how much the value changes per percentage point, in IQR units (in the body of a distribution one percentage point is about 0.02 IQR);
3. the **optimal quantile** is the first level beyond which the step exceeds 0.5 IQR: from there on the values are few and isolated. In a normal distribution this happens only beyond 0.5%, so an optimal quantile at 1% or more means a tail longer than normal;
4. if a tail never exceeds the threshold, that side has no outliers.

A value beyond the threshold is only **flagged**. As in the Lab, before calling it an error we check whether it is impossible or just rare. This notebook **does not modify any data**.

The check covers snaps and games. The honours (`ap_all_pro_*`, `pro_bowl_original_ballot`) are counts between 0 and 2 that almost every player has at 0: a non-zero value is a rare event by definition, not an outlier to remove.
````
</details>

<details><summary>Cella 15 (markdown): dopo (aggiunto)</summary>

````markdown
## Outliers (Tukey's rule, k = 3)

We use **Tukey's rule** (Slides 05, *fences*): with Q1 and Q3 the first and third quartile and IQR = Q3 − Q1, a value is an outlier if it lies outside the interval

$$[\,Q1 - k \cdot IQR,\; Q3 + k \cdot IQR\,]$$

The classic box plot uses k = 1.5. We use **k = 3**, the fence Tukey calls *far out* (extreme outliers):
- with k = 1.5, about 0.7% of the values of a normal distribution fall outside, and many more in skewed distributions like ours (times, speeds, counts): almost all of them would be rare but real values;
- with k = 3, about 1 value in 400,000 of a normal distribution falls outside (the fences are at ±4.7 standard deviations from the mean): only values really far from the rest are flagged.

The rule uses only the quartiles, which the outliers themselves do not move. A fence can lie beyond the smallest or largest possible value of the variable: then that side has no outliers.

A value beyond the fences is only **flagged**: before calling it an error we check whether it is impossible or just rare. This notebook **does not modify any data**.

The check covers snaps and games. The honours (`ap_all_pro_*`, `pro_bowl_original_ballot`) are counts between 0 and 2 that almost every player has at 0: a non-zero value is a rare event by definition, not an outlier to remove.
````
</details>

<details><summary>Cella 16 (code): prima (rimosso)</summary>

````python
def optimal_quantile_outliers(df, columns, levels=(0.05, 0.025, 0.01, 0.005, 0.001),
                              iqr_step=0.5, rel_error=0.0001, min_obs=5):
    """Quantile method (Lab 2, notebook 02): approxQuantile on the tails of each distribution.
    For each column and each side, the 'optimal' quantile is the first level beyond which the
    tail becomes sparse: moving one percentage point further out changes the value by more than
    `iqr_step` times the IQR. Returns thresholds and counts; the data are not modified."""
    levels = sorted(levels, reverse=True)                     # from least to most extreme
    probs = sorted({0.0, 0.25, 0.5, 0.75, 1.0, *levels, *[1 - p for p in levels]})
    all_q = df.approxQuantile(list(columns), probs, rel_error)  # one pass for all columns
    n_obs = df.agg(*[F.count(c).alias(c) for c in columns]).first().asDict()

    rows = []
    for c, values in zip(columns, all_q):
        if not values:                       # all-null column: nothing to check
            continue
        q = dict(zip(probs, values))
        n = n_obs[c]
        iqr = q[0.75] - q[0.25]
        scale = iqr if iqr > 0 else q[1 - levels[0]] - q[levels[0]]   # zero IQR: use p95 - p5
        row = {"column": c, "n": n, "min": q[0.0], "p1": q[0.01], "median": q[0.5],
               "p99": q[0.99], "max": q[1.0], "IQR": iqr}
        for side in ("low", "high"):
            optimum = None
            usable = [p for p in levels if p * n >= min_obs]       # levels with at least min_obs values beyond
            for p, p_next in zip(usable, usable[1:]):
                a, b = (q[p], q[p_next]) if side == "low" else (q[1 - p], q[1 - p_next])
                step = abs(b - a) / (100 * (p - p_next)) / scale if scale > 0 else 0.0
                if step > iqr_step:
                    optimum = p
                    break
            row[f"optimal_q_{side}"] = optimum
            row[f"threshold_{side}"] = None if optimum is None else (q[optimum] if side == "low" else q[1 - optimum])
        rows.append(row)
    tab = pd.DataFrame(rows)
    if tab.empty:
        return tab

    # how many values fall beyond the thresholds (one pass)
    counts = []
    for _, r in tab.iterrows():
        c = r["column"]
        counts.append(F.sum((F.col(c) < r["threshold_low"]).cast("int")).alias(c + "__low")
                      if pd.notna(r["threshold_low"]) else F.lit(0).alias(c + "__low"))
        counts.append(F.sum((F.col(c) > r["threshold_high"]).cast("int")).alias(c + "__high")
                      if pd.notna(r["threshold_high"]) else F.lit(0).alias(c + "__high"))
    cnt = df.agg(*counts).first().asDict()
    tab["n_below"] = [cnt[c + "__low"] for c in tab.column]
    tab["n_above"] = [cnt[c + "__high"] for c in tab.column]
    tab["outlier_%"] = (100 * (tab.n_below + tab.n_above) / tab.n).round(2)
    return tab


measures = SNAPS + GAMES + ["total_snaps"]
display(optimal_quantile_outliers(career, measures).round(3))
````
</details>

<details><summary>Cella 16 (code): dopo (aggiunto)</summary>

````python
import pandas as pd

K_TUKEY = 3.0   # Tukey's rule: 1.5 = classic box plot, 3 = extreme ("far out") outliers

def tukey_outliers(df, columns, k=K_TUKEY, rel_error=0.0):
    """Tukey's rule: a value is an outlier if it lies outside [Q1 - k*IQR, Q3 + k*IQR].
    Q1, median and Q3 with approxQuantile (rel_error 0 = exact quantiles); min, max and the
    counts beyond the fences in one pass. Returns a table; the data are not modified."""
    columns = list(columns)
    quartiles = df.approxQuantile(columns, [0.25, 0.5, 0.75], rel_error)   # one pass for all columns
    fences = {}
    for c, q in zip(columns, quartiles):
        if q:                                   # all-null column: nothing to check
            iqr = q[2] - q[0]
            fences[c] = (q[0], q[1], q[2], iqr, q[0] - k * iqr, q[2] + k * iqr)
    if not fences:
        return pd.DataFrame()

    aggs = []
    for c, (_, _, _, _, lo, hi) in fences.items():
        aggs += [F.count(c).alias(c + "__n"), F.min(c).alias(c + "__min"), F.max(c).alias(c + "__max"),
                 F.sum((F.col(c) < lo).cast("long")).alias(c + "__below"),
                 F.sum((F.col(c) > hi).cast("long")).alias(c + "__above")]
    r = df.agg(*aggs).first().asDict()

    tab = pd.DataFrame([{"column": c, "n": r[c + "__n"], "min": r[c + "__min"], "Q1": q1, "median": med,
                         "Q3": q3, "max": r[c + "__max"], "IQR": iqr,
                         "low_fence": lo, "high_fence": hi,
                         "n_below": r[c + "__below"], "n_above": r[c + "__above"]}
                        for c, (q1, med, q3, iqr, lo, hi) in fences.items()])
    tab["outlier_%"] = (100 * (tab.n_below + tab.n_above) / tab.n).round(2)
    return tab


measures = SNAPS + GAMES + ["total_snaps"]
display(tukey_outliers(career, measures).round(3))
````
</details>

<details><summary>Cella 17 (markdown): prima (rimosso)</summary>

````markdown
**Result.**
- `career_offensive_snaps` and `career_defensive_snaps`: the top 5% is flagged (above about 1,880 offensive and 1,500 defensive snaps). The reason is the shape of the data: about half of the players have zero snaps on that side of the ball (defenders have no offensive snaps and the other way round), so the IQR is small and the regular starters look extreme. They are the players who play every week, not errors.
- `career_special_teams_snaps`, `total_snaps`, `career_games_active` and `career_games_started`: no sparse tail. Games cannot exceed 51 (three seasons of 17 games), and the maximum is exactly 51.

**Decision.** Nothing is changed. Totals depend on the draft class (see below), so comparisons between players use values per game, not the raw totals.
````
</details>

<details><summary>Cella 17 (markdown): dopo (aggiunto)</summary>

````markdown
**Result** (Tukey's rule, k = 3, 510 players).
- `career_offensive_snaps`: **37 players** (7.3%) above 1,448 snaps. `career_defensive_snaps`: **51 players** (10.0%) above 888 snaps. These shares are much larger than the "1 in 400,000" of a normal distribution because of the shape of the data. At least half of the players have zero snaps on that side of the ball (defenders have no offensive snaps and the other way round), so Q1 and the median are 0 and the IQR measures only the backups. The regular starters then look extreme. They are the players who play every week, not errors.
- `career_special_teams_snaps`: 13 players (2.6%) above 577 snaps, the special-teams specialists.
- `career_games_started`: 4 players above 48 starts (maximum 50 out of 51 possible games): starters for all three seasons.
- `career_games_active` and `total_snaps`: no outliers. Games cannot exceed 51 (three seasons of 17 games), and the maximum is exactly 51.

The flags on the offensive and defensive snaps show the limit of Tukey's rule on a variable with a mass at zero: the rule assumes one group of values, and here there are two (players who never play on that side and those who do). `total_snaps`, which sums all sides of the ball, has no outliers.

**Decision.** Nothing is changed. Totals depend on the draft class (see below), so comparisons between players use values per game, not the raw totals.
````
</details>

### `04_unsupervised_question.ipynb`

<details><summary>Cella 3 (markdown): prima (rimosso)</summary>

````markdown
### Controllo degli outlier nelle traiettorie (metodo dei quantili)

Prima di cercare i motif controlliamo se tra le traiettorie ci sono valori estremi, con il metodo dei quantili del Lab 2 (notebook 02, *Data Quality Assessment and Cleaning*): `approxQuantile` sulle code della distribuzione. Qui **non modifichiamo i dati**: il controllo serve a sapere quante traiettorie anomale entrano nel clustering e che effetto possono avere.

Le misure controllate sono per traiettoria, nella finestra snap–lancio:
- `vel_max`: velocità massima tra due frame consecutivi, calcolata dalle posizioni come `vx` e `vout`. Un salto di posizione dovuto a un errore di rilevazione produce una velocità enorme in un solo frame, quindi è la misura che rivela gli errori;
- `vel_media`: velocità media nella finestra;
- `t_throw`: secondi tra snap e lancio.

**Quale quantile.** Per ogni misura e per ogni lato calcoliamo i quantili 5%, 2,5%, 1%, 0,5% e 0,1% (e i simmetrici). Il quantile ottimale è il primo livello oltre il quale la coda diventa rada: spostarsi di un punto percentuale verso l'estremo cambia il valore di più di 0,5 IQR. Per confronto, in una distribuzione normale questo succede solo oltre lo 0,5%. È la stessa regola usata nel notebook 05.

Un valore statisticamente estremo non è per forza un errore: lo confrontiamo anche con il limite fisico di 12 yd/s, la stessa soglia usata nei notebook 01f e 05.
````
</details>

<details><summary>Cella 3 (markdown): dopo (aggiunto)</summary>

````markdown
### Controllo degli outlier nelle traiettorie (regola di Tukey, k = 3)

Prima di cercare i motif controlliamo se tra le traiettorie ci sono valori estremi. Qui **non modifichiamo i dati**: il controllo serve a sapere quante traiettorie anomale entrano nel clustering e che effetto possono avere.

Le misure controllate sono per traiettoria, nella finestra snap–lancio:
- `vel_max`: velocità massima tra due frame consecutivi, calcolata dalle posizioni come `vx` e `vout`. Un salto di posizione dovuto a un errore di rilevazione produce una velocità enorme in un solo frame, quindi è la misura che rivela gli errori;
- `vel_media`: velocità media nella finestra;
- `t_throw`: secondi tra snap e lancio.

Usiamo la **regola di Tukey** (Slides 05, *fences*): con Q1 e Q3 il primo e il terzo quartile e IQR = Q3 − Q1, un valore è outlier se cade fuori dall'intervallo

$$[\,Q1 - k \cdot IQR,\; Q3 + k \cdot IQR\,]$$

Nel box plot classico k = 1,5. Noi usiamo **k = 3**, il limite che Tukey chiama *far out* (outlier estremi):
- con k = 1,5 in una distribuzione normale cade fuori circa lo 0,7% dei valori, e in distribuzioni asimmetriche come le nostre (yard, tempi, velocità) molti di più: quasi tutti sarebbero giocate rare ma reali;
- con k = 3 in una normale cade fuori circa 1 valore su 400.000 (i limiti sono a ±4,7 deviazioni standard dalla media): restano segnalati solo i valori davvero lontani dal resto.

La regola usa solo i quartili, che gli stessi outlier non spostano. Il limite di un lato può cadere oltre il minimo o il massimo possibile della variabile: in quel caso da quel lato non ci sono outlier.

È la stessa regola usata negli altri notebook del progetto. Un valore statisticamente estremo non è per forza un errore: lo confrontiamo anche con il limite fisico di 12 yd/s, la stessa soglia usata nei notebook 01f e 05.
````
</details>

<details><summary>Cella 4 (code): prima (rimosso)</summary>

````python
import pandas as pd

def quantile_ottimali(df, colonne, livelli=(0.05, 0.025, 0.01, 0.005, 0.001),
                      soglia_iqr=0.5, errore=0.0001, min_oss=5):
    """Metodo dei quantili (Lab 2, notebook 02): approxQuantile sulle code della distribuzione.
    Per ogni colonna e per ogni lato cerca il quantile 'ottimale', cioè il primo livello oltre il
    quale la coda diventa rada: spostarsi di un punto percentuale verso l'estremo cambia il valore
    di più di `soglia_iqr` volte l'IQR. Restituisce soglie e conteggi; non modifica i dati."""
    livelli = sorted(livelli, reverse=True)                  # dal meno estremo al più estremo
    probs = sorted({0.0, 0.25, 0.5, 0.75, 1.0, *livelli, *[1 - p for p in livelli]})
    tutti = df.approxQuantile(list(colonne), probs, errore)  # una sola passata per tutte le colonne
    n_oss = df.agg(*[F.count(c).alias(c) for c in colonne]).first().asDict()

    righe = []
    for c, valori in zip(colonne, tutti):
        if not valori:                       # colonna tutta nulla: niente da controllare
            continue
        q = dict(zip(probs, valori))
        n = n_oss[c]
        iqr = q[0.75] - q[0.25]
        scala = iqr if iqr > 0 else q[1 - livelli[0]] - q[livelli[0]]   # IQR nullo: uso p95 - p5
        riga = {"colonna": c, "n": n, "min": q[0.0], "p1": q[0.01], "mediana": q[0.5],
                "p99": q[0.99], "max": q[1.0], "IQR": iqr}
        for lato in ("basso", "alto"):
            ottimo = None
            usabili = [p for p in livelli if p * n >= min_oss]   # livelli con almeno min_oss valori oltre
            for p, p_next in zip(usabili, usabili[1:]):
                a, b = (q[p], q[p_next]) if lato == "basso" else (q[1 - p], q[1 - p_next])
                passo = abs(b - a) / (100 * (p - p_next)) / scala if scala > 0 else 0.0
                if passo > soglia_iqr:
                    ottimo = p
                    break
            riga[f"q_ottimale_{lato}"] = ottimo
            riga[f"soglia_{lato}"] = None if ottimo is None else (q[ottimo] if lato == "basso" else q[1 - ottimo])
        righe.append(riga)
    tab = pd.DataFrame(righe)
    if tab.empty:
        return tab

    # quanti valori cadono oltre le soglie trovate (una sola passata)
    conta = []
    for _, r in tab.iterrows():
        c = r["colonna"]
        conta.append(F.sum((F.col(c) < r["soglia_basso"]).cast("int")).alias(c + "__basso")
                     if pd.notna(r["soglia_basso"]) else F.lit(0).alias(c + "__basso"))
        conta.append(F.sum((F.col(c) > r["soglia_alto"]).cast("int")).alias(c + "__alto")
                     if pd.notna(r["soglia_alto"]) else F.lit(0).alias(c + "__alto"))
    cnt = df.agg(*conta).first().asDict()
    tab["n_sotto"] = [cnt[c + "__basso"] for c in tab.colonna]
    tab["n_sopra"] = [cnt[c + "__alto"] for c in tab.colonna]
    tab["outlier_%"] = (100 * (tab.n_sotto + tab.n_sopra) / tab.n).round(2)
    return tab


# misure riassuntive del movimento nella finestra snap-lancio (sig non viene modificato)
velocita = "zip_with(vx, vout, (a, b) -> sqrt(a * a + b * b))"
movimento = sig.select(
    "t_throw",
    F.expr(f"array_max({velocita})").alias("vel_max"),
    F.expr(f"aggregate({velocita}, 0D, (acc, v) -> acc + v) / size(vx)").alias("vel_media"),
)
display(quantile_ottimali(movimento, ["vel_max", "vel_media", "t_throw"]).round(3))

# confronto con il limite fisico
SPEED_MAX = 12.0   # yd/s: oltre, la velocità di un giocatore non è plausibile (come in 01f e 05)
movimento.agg(F.count("*").alias("traiettorie"),
              F.sum((F.col("vel_max") > SPEED_MAX).cast("int")).alias("con_vel_max_oltre_12"),
              F.round(F.max("vel_max"), 1).alias("vel_max_massima")).show()
````
</details>

<details><summary>Cella 4 (code): dopo (aggiunto)</summary>

````python
import pandas as pd

K_TUKEY = 3.0   # regola di Tukey: 1,5 = box plot classico, 3 = outlier estremi ("far out")

def tukey_outlier(df, colonne, k=K_TUKEY, errore=0.0):
    """Regola di Tukey: un valore è outlier se è fuori da [Q1 - k*IQR, Q3 + k*IQR].
    Q1, mediana e Q3 con approxQuantile (errore 0 = quantili esatti); minimo, massimo e
    conteggi oltre i limiti in una sola passata. Restituisce una tabella, i dati non cambiano."""
    colonne = list(colonne)
    quartili = df.approxQuantile(colonne, [0.25, 0.5, 0.75], errore)   # una passata per tutte le colonne
    limiti = {}
    for c, q in zip(colonne, quartili):
        if q:                                   # colonna tutta nulla: niente da controllare
            iqr = q[2] - q[0]
            limiti[c] = (q[0], q[1], q[2], iqr, q[0] - k * iqr, q[2] + k * iqr)
    if not limiti:
        return pd.DataFrame()

    aggregati = []
    for c, (_, _, _, _, lo, hi) in limiti.items():
        aggregati += [F.count(c).alias(c + "__n"), F.min(c).alias(c + "__min"), F.max(c).alias(c + "__max"),
                      F.sum((F.col(c) < lo).cast("long")).alias(c + "__sotto"),
                      F.sum((F.col(c) > hi).cast("long")).alias(c + "__sopra")]
    r = df.agg(*aggregati).first().asDict()

    tab = pd.DataFrame([{"colonna": c, "n": r[c + "__n"], "min": r[c + "__min"], "Q1": q1, "mediana": med,
                         "Q3": q3, "max": r[c + "__max"], "IQR": iqr,
                         "limite_basso": lo, "limite_alto": hi,
                         "n_sotto": r[c + "__sotto"], "n_sopra": r[c + "__sopra"]}
                        for c, (q1, med, q3, iqr, lo, hi) in limiti.items()])
    tab["outlier_%"] = (100 * (tab.n_sotto + tab.n_sopra) / tab.n).round(2)
    return tab


# misure riassuntive del movimento nella finestra snap-lancio (sig non viene modificato)
velocita = "zip_with(vx, vout, (a, b) -> sqrt(a * a + b * b))"
movimento = sig.select(
    "t_throw",
    F.expr(f"array_max({velocita})").alias("vel_max"),
    F.expr(f"aggregate({velocita}, 0D, (acc, v) -> acc + v) / size(vx)").alias("vel_media"),
)
display(tukey_outlier(movimento, ["vel_max", "vel_media", "t_throw"]).round(3))

# confronto con il limite fisico
SPEED_MAX = 12.0   # yd/s: oltre, la velocità di un giocatore non è plausibile (come in 01f e 05)
movimento.agg(F.count("*").alias("traiettorie"),
              F.sum((F.col("vel_max") > SPEED_MAX).cast("int")).alias("con_vel_max_oltre_12"),
              F.round(F.max("vel_max"), 1).alias("vel_max_massima")).show()
````
</details>

<details><summary>Cella 5 (markdown): prima (rimosso)</summary>

````markdown
**Che cosa dice il controllo.**

- `t_throw`: la coda alta diventa rada già al 2,5% (lanci dopo 5,8 s: azioni lunghe, quarterback che scappa con la palla). Sono azioni reali e **non influenzano le feature**: la finestra si ferma comunque a 3 s dopo lo snap, quindi un lancio a 9 s produce la stessa finestra di un lancio a 3 s.
- `vel_media`: code rade in basso allo 0,5% (sotto 0,7 yd/s, ricevitori quasi fermi) e in alto all'1% (sopra 7,4 yd/s, corse in profondità a piena velocità). Movimenti reali.
- `vel_max`: la coda bassa all'1% (sotto circa 2 yd/s) sono ricevitori che nella finestra quasi non si muovono, per esempio perché bloccano. In alto il metodo dei quantili non trova una coda rada, perché i valori impossibili sono troppo pochi per comparire anche al quantile 99,9%. Li trova invece il limite fisico: **6 traiettorie su 46.073** superano 12 yd/s, con massimi fino a 50 yd/s. Sono salti di posizione dovuti alla rilevazione, non movimenti reali. È un caso in cui il controllo statistico da solo non basta.

**Decisione: non togliamo nulla.**
- Le traiettorie impossibili sono circa 1 su 8.000: non possono spostare i centroidi.
- Le feature del clustering sono somiglianze `exp(-d/R)` comprese tra 0 e 1: anche una traiettoria con un salto di posizione produce valori nello stesso intervallo, senza i valori enormi che sposterebbero K-Means. Al massimo quella traiettoria risulta lontana da tutti i motif e finisce nel cluster senza motif.
- Nella scoperta dei motif (campione di circa 3.000 traiettorie) una finestra con un salto ha distanza grande da tutte le altre, quindi non diventa un motif.
- I valori estremi ma reali (ricevitori fermi, corse molto veloci, lanci tardivi) sono proprio i movimenti che il clustering deve descrivere: toglierli cancellerebbe dei tipi di traccia.
````
</details>

<details><summary>Cella 5 (markdown): dopo (aggiunto)</summary>

````markdown
**Che cosa dice il controllo** (regola di Tukey, k = 3, 46.073 traiettorie).

- `vel_max`: limite alto 13,8 yd/s, superato da **4 traiettorie**, con massimi fino a 50 yd/s. Sono salti di posizione dovuti alla rilevazione, non movimenti reali. Il limite fisico di 12 yd/s ne trova 6: le due in più sono tra 12 e 13,8 yd/s, ancora impossibili per un giocatore ma non abbastanza lontane dal resto per la regola di Tukey. Nessun outlier in basso: i ricevitori quasi fermi (minimo 0,3 yd/s) sono dentro i limiti.
- `vel_media`: nessun outlier. Il limite alto (10,1 yd/s) è sopra il massimo osservato (9,3 yd/s).
- `t_throw`: **540 traiettorie** (1,2%) con il lancio dopo 6,6 s, fino a 12,7 s: azioni lunghe, quarterback che scappa con la palla. Sono azioni reali e **non influenzano le feature**: la finestra si ferma comunque a 3 s dopo lo snap, quindi un lancio a 9 s produce la stessa finestra di un lancio a 3 s.

**Decisione: non togliamo nulla.**
- Le traiettorie impossibili sono 4–6 su 46.073, circa 1 su 8.000: non possono spostare i centroidi.
- Le feature del clustering sono somiglianze `exp(-d/R)` comprese tra 0 e 1: anche una traiettoria con un salto di posizione produce valori nello stesso intervallo, senza i valori enormi che sposterebbero K-Means. Al massimo quella traiettoria risulta lontana da tutti i motif e finisce nel cluster senza motif.
- Nella scoperta dei motif (campione di circa 3.000 traiettorie) una finestra con un salto ha distanza grande da tutte le altre, quindi non diventa un motif.
- I valori estremi ma reali (lanci tardivi) non entrano nella finestra di 3 s, quindi toglierli non cambierebbe le feature e ridurrebbe solo il numero di traiettorie.
````
</details>

### `05_supervised_question.ipynb`

<details><summary>Cella 8 (code): prima (rimosso)</summary>

````python
import pandas as pd

# box plot classico (Tukey): Q1, mediana, Q3, baffi a 1,5 x IQR, outlier come punti
# i percentili si calcolano in Spark; sul driver arrivano solo statistiche e outlier
pannelli = [
    ("speed_at_throw", "Speed at the throw (yd/s)"),
    ("time_to_throw",  "Time from snap to throw (s)"),
    ("depth_at_throw", "Downfield depth at the throw (yd)"),
]

box_stats, righe = [], []
for col, titolo in pannelli:
    q1, med, q3 = pp.approxQuantile(col, [0.25, 0.5, 0.75], 0.0)   # 0.0 = percentili esatti
    iqr = q3 - q1
    lo, hi = q1 - 1.5 * iqr, q3 + 1.5 * iqr
    fuori = (F.col(col) < lo) | (F.col(col) > hi)

    r = pp.agg(F.count(col).alias("n"),
               F.min(F.when(F.col(col) >= lo, F.col(col))).alias("baffo_basso"),   # valore più basso dentro il limite
               F.max(F.when(F.col(col) <= hi, F.col(col))).alias("baffo_alto"),    # valore più alto dentro il limite
               F.sum(fuori.cast("int")).alias("n_outlier")).first()
    outlier = [v[0] for v in pp.filter(fuori).select(col).collect()]

    box_stats.append({"label": "", "q1": q1, "med": med, "q3": q3,
                      "whislo": r["baffo_basso"], "whishi": r["baffo_alto"], "fliers": outlier})
    righe.append({"feature": col, "Q1": q1, "mediana": med, "Q3": q3, "IQR": round(iqr, 2),
                  "limite_basso": round(lo, 2), "limite_alto": round(hi, 2),
                  "outlier": r["n_outlier"], "outlier_%": round(100 * r["n_outlier"] / r["n"], 2)})

display(pd.DataFrame(righe))

fig, axes = plt.subplots(1, 3, figsize=(14, 4.5))
for ax, (col, titolo), s, info in zip(axes, pannelli, box_stats, righe):
    ax.bxp([s], widths=0.5, showfliers=True,
           flierprops=dict(marker="o", markersize=3, alpha=0.3))
    for nome, v in [("Q1", s["q1"]), ("median", s["med"]), ("Q3", s["q3"])]:
        ax.text(1.3, v, f"{nome} {v:.1f}", fontsize=8, va="center", color="#555")
    ax.set_title(f"{titolo}\noutliers: {info['outlier']} ({info['outlier_%']}%)", fontsize=10, loc="left")
    ax.set_xticks([])
    ax.grid(axis="y", alpha=0.3)

fig.suptitle("Tracking features used in version B: Tukey box plots (whiskers at 1.5 × IQR)",
             x=0.01, ha="left", fontsize=11, fontweight="bold")
plt.tight_layout()
plt.show()
````
</details>

<details><summary>Cella 8 (code): dopo (aggiunto)</summary>

````python
import pandas as pd

# box plot di Tukey con baffi a K_TUKEY x IQR (k = 3: la stessa regola usata per gli outlier, più sotto)
# i percentili si calcolano in Spark; sul driver arrivano solo statistiche e outlier
K_TUKEY = 3.0

pannelli = [
    ("speed_at_throw", "Speed at the throw (yd/s)"),
    ("time_to_throw",  "Time from snap to throw (s)"),
    ("depth_at_throw", "Downfield depth at the throw (yd)"),
]

box_stats, righe = [], []
for col, titolo in pannelli:
    q1, med, q3 = pp.approxQuantile(col, [0.25, 0.5, 0.75], 0.0)   # 0.0 = percentili esatti
    iqr = q3 - q1
    lo, hi = q1 - K_TUKEY * iqr, q3 + K_TUKEY * iqr
    fuori = (F.col(col) < lo) | (F.col(col) > hi)

    r = pp.agg(F.count(col).alias("n"),
               F.min(F.when(F.col(col) >= lo, F.col(col))).alias("baffo_basso"),   # valore più basso dentro il limite
               F.max(F.when(F.col(col) <= hi, F.col(col))).alias("baffo_alto"),    # valore più alto dentro il limite
               F.sum(fuori.cast("int")).alias("n_outlier")).first()
    outlier = [v[0] for v in pp.filter(fuori).select(col).collect()]

    box_stats.append({"label": "", "q1": q1, "med": med, "q3": q3,
                      "whislo": r["baffo_basso"], "whishi": r["baffo_alto"], "fliers": outlier})
    righe.append({"feature": col, "Q1": q1, "mediana": med, "Q3": q3, "IQR": round(iqr, 2),
                  "limite_basso": round(lo, 2), "limite_alto": round(hi, 2),
                  "outlier": r["n_outlier"], "outlier_%": round(100 * r["n_outlier"] / r["n"], 2)})

display(pd.DataFrame(righe))

fig, axes = plt.subplots(1, 3, figsize=(14, 4.5))
for ax, (col, titolo), s, info in zip(axes, pannelli, box_stats, righe):
    ax.bxp([s], widths=0.5, showfliers=True,
           flierprops=dict(marker="o", markersize=3, alpha=0.3))
    for nome, v in [("Q1", s["q1"]), ("median", s["med"]), ("Q3", s["q3"])]:
        ax.text(1.3, v, f"{nome} {v:.1f}", fontsize=8, va="center", color="#555")
    ax.set_title(f"{titolo}\noutliers: {info['outlier']} ({info['outlier_%']}%)", fontsize=10, loc="left")
    ax.set_xticks([])
    ax.grid(axis="y", alpha=0.3)

fig.suptitle(f"Tracking features used in version B: Tukey box plots (whiskers at {K_TUKEY:g} × IQR)",
             x=0.01, ha="left", fontsize=11, fontweight="bold")
plt.tight_layout()
plt.show()
````
</details>

<details><summary>Cella 12 (markdown): prima (rimosso)</summary>

````markdown
## Outlier: una versione dei dati per la regressione logistica

Le linee guida chiedono di cercare gli outlier e di dire che cosa ne facciamo. Qui li gestiamo **solo per la regressione logistica**; il GBT continua a usare i dati intatti (`train` e `test`).

**Perché solo per la regressione logistica.**
- Il GBT divide i dati con delle soglie: un valore estremo finisce in una foglia insieme agli altri valori grandi, e quanto sia grande non cambia la divisione. Gli alberi non risentono degli outlier.
- La regressione logistica è lineare nelle feature: un punto molto lontano dagli altri ha molta leva sui coefficienti. In più lo `StandardScaler` usa media e deviazione standard, che i valori estremi gonfiano.

**Metodo: i quantili, come nel Lab 2 (notebook 02, *Data Quality Assessment and Cleaning*).** Come in quel notebook usiamo `approxQuantile` per vedere dove cadono i valori nelle code (p1, p99, p99,9…) e consideriamo outlier i valori oltre un quantile.

**Le soglie si calcolano solo sul training**, come nelle Slides 05 (*Applying fixed fences*: si calcolano le soglie sul training e si riusano su validazione e test). Il test non viene usato per nessuna scelta.

**Feature controllate.** Le numeriche continue del modello: `yards_to_go`, `separation_at_pass_forward`, `cushion`, `score_diff`, `game_clock`, `yards_to_endline` e, per la versione B, `time_to_throw`, `depth_at_throw`, `speed_at_throw`. Restano fuori `quarter` e `down` (pochi valori interi), le variabili 0/1 (`in_motion`, `cushion_missing`) e le categoriche, che diventano one-hot: non possono avere valori estremi.
````
</details>

<details><summary>Cella 12 (markdown): dopo (aggiunto)</summary>

````markdown
## Outlier: una versione dei dati per la regressione logistica

Le linee guida chiedono di cercare gli outlier e di dire che cosa ne facciamo. Qui li gestiamo **solo per la regressione logistica**; il GBT continua a usare i dati intatti (`train` e `test`).

**Perché solo per la regressione logistica.**
- Il GBT divide i dati con delle soglie: un valore estremo finisce in una foglia insieme agli altri valori grandi, e quanto sia grande non cambia la divisione. Gli alberi non risentono degli outlier.
- La regressione logistica è lineare nelle feature: un punto molto lontano dagli altri ha molta leva sui coefficienti. In più lo `StandardScaler` usa media e deviazione standard, che i valori estremi gonfiano.

**Metodo: la regola di Tukey con k = 3** (Slides 05, *fences*), spiegata nella cella seguente.

**I limiti si calcolano solo sul training**, come nelle Slides 05 (*Applying fixed fences*: si calcolano i limiti sul training e si riusano su validazione e test). Il test non viene usato per nessuna scelta.

**Feature controllate.** Le numeriche continue del modello: `yards_to_go`, `separation_at_pass_forward`, `cushion`, `score_diff`, `game_clock`, `yards_to_endline` e, per la versione B, `time_to_throw`, `depth_at_throw`, `speed_at_throw`. Restano fuori `quarter` e `down` (pochi valori interi), le variabili 0/1 (`in_motion`, `cushion_missing`) e le categoriche, che diventano one-hot: non possono avere valori estremi.
````
</details>

<details><summary>Cella 13 (markdown): prima (rimosso)</summary>

````markdown
### Quale quantile? Lo sceglie l'analisi delle code

Tagliare sempre all'1% o al 5% sarebbe arbitrario. Il quantile lo scegliamo guardando **quanto è rada ogni coda**:

1. per ogni feature calcoliamo sul training i quantili 5%, 2,5%, 1%, 0,5% e 0,1%, e i simmetrici 95%…99,9%;
2. per ogni passo verso l'estremo misuriamo di quanto cambia il valore per ogni punto percentuale, in unità di IQR. Nel corpo della distribuzione un punto percentuale vale circa IQR/50 = 0,02 IQR; nelle code il passo cresce;
3. il **quantile ottimale** di un lato è il primo livello oltre il quale il passo supera **0,5 IQR per punto percentuale**: da lì in poi i valori sono pochi e lontani tra loro, cioè isolati;
4. se una coda non supera mai la soglia, quel lato non ha outlier.

Perché 0,5 IQR: in una distribuzione normale il passo vale circa 0,37 IQR tra il 99° e il 99,5° percentile e circa 0,95 IQR tra il 99,5° e il 99,9°. Con questa soglia una normale ha il quantile ottimale allo 0,5%; una coda che diventa rada già all'1% o prima è più lunga di quella di una normale, e lì i valori estremi sono davvero isolati.

Alla fine scegliamo **un solo quantile** per tutte le feature: quello ottimale più frequente tra i lati che hanno una coda rada (in caso di parità, il meno aggressivo).
````
</details>

<details><summary>Cella 13 (markdown): dopo (aggiunto)</summary>

````markdown
### La regola: Tukey con k = 3

Usiamo la **regola di Tukey** (Slides 05, *fences*): con Q1 e Q3 il primo e il terzo quartile e IQR = Q3 − Q1, un valore è outlier se cade fuori dall'intervallo

$$[\,Q1 - k \cdot IQR,\; Q3 + k \cdot IQR\,]$$

Nel box plot classico k = 1,5. Noi usiamo **k = 3**, il limite che Tukey chiama *far out* (outlier estremi):
- con k = 1,5 in una distribuzione normale cade fuori circa lo 0,7% dei valori, e in distribuzioni asimmetriche come le nostre (yard, tempi, velocità) molti di più: quasi tutti sarebbero giocate rare ma reali;
- con k = 3 in una normale cade fuori circa 1 valore su 400.000 (i limiti sono a ±4,7 deviazioni standard dalla media): restano segnalati solo i valori davvero lontani dal resto.

La regola usa solo i quartili, che gli stessi outlier non spostano. Il limite di un lato può cadere oltre il minimo o il massimo possibile della variabile: in quel caso da quel lato non ci sono outlier.

Per la regressione logistica la scelta di k = 3 ha anche un motivo pratico: vogliamo togliere solo i punti con una leva davvero grande sui coefficienti, non le code normali delle distribuzioni, che contengono informazione (per esempio i lanci molto lunghi o molto tardivi).
````
</details>

<details><summary>Cella 14 (code): prima (rimosso)</summary>

````python
import pandas as pd

def quantile_ottimali(df, colonne, livelli=(0.05, 0.025, 0.01, 0.005, 0.001),
                      soglia_iqr=0.5, errore=0.0001, min_oss=5):
    """Metodo dei quantili (Lab 2, notebook 02): approxQuantile sulle code della distribuzione.
    Per ogni colonna e per ogni lato cerca il quantile 'ottimale', cioè il primo livello oltre il
    quale la coda diventa rada: spostarsi di un punto percentuale verso l'estremo cambia il valore
    di più di `soglia_iqr` volte l'IQR. Restituisce soglie e conteggi; non modifica i dati."""
    livelli = sorted(livelli, reverse=True)                  # dal meno estremo al più estremo
    probs = sorted({0.0, 0.25, 0.5, 0.75, 1.0, *livelli, *[1 - p for p in livelli]})
    tutti = df.approxQuantile(list(colonne), probs, errore)  # una sola passata per tutte le colonne
    n_oss = df.agg(*[F.count(c).alias(c) for c in colonne]).first().asDict()

    righe = []
    for c, valori in zip(colonne, tutti):
        if not valori:                       # colonna tutta nulla: niente da controllare
            continue
        q = dict(zip(probs, valori))
        n = n_oss[c]
        iqr = q[0.75] - q[0.25]
        scala = iqr if iqr > 0 else q[1 - livelli[0]] - q[livelli[0]]   # IQR nullo: uso p95 - p5
        riga = {"colonna": c, "n": n, "min": q[0.0], "p1": q[0.01], "mediana": q[0.5],
                "p99": q[0.99], "max": q[1.0], "IQR": iqr}
        for lato in ("basso", "alto"):
            ottimo = None
            usabili = [p for p in livelli if p * n >= min_oss]   # livelli con almeno min_oss valori oltre
            for p, p_next in zip(usabili, usabili[1:]):
                a, b = (q[p], q[p_next]) if lato == "basso" else (q[1 - p], q[1 - p_next])
                passo = abs(b - a) / (100 * (p - p_next)) / scala if scala > 0 else 0.0
                if passo > soglia_iqr:
                    ottimo = p
                    break
            riga[f"q_ottimale_{lato}"] = ottimo
            riga[f"soglia_{lato}"] = None if ottimo is None else (q[ottimo] if lato == "basso" else q[1 - ottimo])
        righe.append(riga)
    tab = pd.DataFrame(righe)
    if tab.empty:
        return tab

    # quanti valori cadono oltre le soglie trovate (una sola passata)
    conta = []
    for _, r in tab.iterrows():
        c = r["colonna"]
        conta.append(F.sum((F.col(c) < r["soglia_basso"]).cast("int")).alias(c + "__basso")
                     if pd.notna(r["soglia_basso"]) else F.lit(0).alias(c + "__basso"))
        conta.append(F.sum((F.col(c) > r["soglia_alto"]).cast("int")).alias(c + "__alto")
                     if pd.notna(r["soglia_alto"]) else F.lit(0).alias(c + "__alto"))
    cnt = df.agg(*conta).first().asDict()
    tab["n_sotto"] = [cnt[c + "__basso"] for c in tab.colonna]
    tab["n_sopra"] = [cnt[c + "__alto"] for c in tab.colonna]
    tab["outlier_%"] = (100 * (tab.n_sotto + tab.n_sopra) / tab.n).round(2)
    return tab


# feature numeriche continue usate dalla regressione logistica (A e B)
cols_continue = ["yards_to_go", "separation_at_pass_forward", "cushion", "score_diff",
                 "game_clock", "yards_to_endline",
                 "time_to_throw", "depth_at_throw", "speed_at_throw"]

# solo il training: le soglie non devono vedere il test
tab_out = quantile_ottimali(train, cols_continue)
display(tab_out.round(3))

# un solo quantile: il valore ottimale più frequente tra i lati con una coda rada
ottimi = pd.concat([tab_out["q_ottimale_basso"], tab_out["q_ottimale_alto"]]).dropna()
print("lati con una coda rada, per quantile ottimale:", ottimi.value_counts().to_dict())
P_OUT = float(ottimi.mode().min())   # in caso di parità il meno aggressivo (quantile più piccolo)
print(f"quantile scelto: {P_OUT:g} -> outlier sotto il {100 * P_OUT:g}° e sopra il {100 * (1 - P_OUT):g}° percentile")
````
</details>

<details><summary>Cella 14 (code): dopo (aggiunto)</summary>

````python
import pandas as pd

K_TUKEY = 3.0   # regola di Tukey: 1,5 = box plot classico, 3 = outlier estremi ("far out")

def tukey_outlier(df, colonne, k=K_TUKEY, errore=0.0):
    """Regola di Tukey: un valore è outlier se è fuori da [Q1 - k*IQR, Q3 + k*IQR].
    Q1, mediana e Q3 con approxQuantile (errore 0 = quantili esatti); minimo, massimo e
    conteggi oltre i limiti in una sola passata. Restituisce una tabella, i dati non cambiano."""
    colonne = list(colonne)
    quartili = df.approxQuantile(colonne, [0.25, 0.5, 0.75], errore)   # una passata per tutte le colonne
    limiti = {}
    for c, q in zip(colonne, quartili):
        if q:                                   # colonna tutta nulla: niente da controllare
            iqr = q[2] - q[0]
            limiti[c] = (q[0], q[1], q[2], iqr, q[0] - k * iqr, q[2] + k * iqr)
    if not limiti:
        return pd.DataFrame()

    aggregati = []
    for c, (_, _, _, _, lo, hi) in limiti.items():
        aggregati += [F.count(c).alias(c + "__n"), F.min(c).alias(c + "__min"), F.max(c).alias(c + "__max"),
                      F.sum((F.col(c) < lo).cast("long")).alias(c + "__sotto"),
                      F.sum((F.col(c) > hi).cast("long")).alias(c + "__sopra")]
    r = df.agg(*aggregati).first().asDict()

    tab = pd.DataFrame([{"colonna": c, "n": r[c + "__n"], "min": r[c + "__min"], "Q1": q1, "mediana": med,
                         "Q3": q3, "max": r[c + "__max"], "IQR": iqr,
                         "limite_basso": lo, "limite_alto": hi,
                         "n_sotto": r[c + "__sotto"], "n_sopra": r[c + "__sopra"]}
                        for c, (q1, med, q3, iqr, lo, hi) in limiti.items()])
    tab["outlier_%"] = (100 * (tab.n_sotto + tab.n_sopra) / tab.n).round(2)
    return tab


# feature numeriche continue usate dalla regressione logistica (A e B)
cols_continue = ["yards_to_go", "separation_at_pass_forward", "cushion", "score_diff",
                 "game_clock", "yards_to_endline",
                 "time_to_throw", "depth_at_throw", "speed_at_throw"]

# solo il training: i limiti non devono vedere il test
tab_out = tukey_outlier(train, cols_continue)
display(tab_out.round(3))
````
</details>

<details><summary>Cella 15 (markdown): prima (rimosso)</summary>

````markdown
**Che cosa dice la tabella** (training, 7.458 righe):

- la coda diventa rada **all'1%** per 6 lati: `yards_to_go` (alto), `separation_at_pass_forward` (alto), `score_diff` (basso e alto), `time_to_throw` (alto), `depth_at_throw` (alto);
- diventa rada solo **allo 0,5%** per 3 lati: `cushion` (alto), `time_to_throw` (basso), `depth_at_throw` (basso);
- **nessuna coda rada** per `speed_at_throw` (massimo 10,16 yd/s, fisicamente plausibile), `game_clock` (0–900 s per regolamento) e `yards_to_endline` (1–99 yd per costruzione), e per il lato basso di `yards_to_go`, `separation_at_pass_forward` e `cushion`. Su questi lati non tagliamo nulla.

Il quantile ottimale più frequente è quindi l'**1%** (6 lati su 9). Lo applichiamo a tutti i 9 lati con una coda rada. Per i tre lati con ottimo allo 0,5% questo toglie anche qualche valore un po' meno estremo: è il prezzo di una regola unica, più semplice da applicare e da spiegare.

I valori oltre le soglie non sono errori (sono lanci molto profondi, azioni lunghe, partite con punteggio molto sbilanciato): li togliamo dal training della regressione logistica perché hanno troppa leva su un modello lineare, non perché siano sbagliati. Per questo il GBT li tiene.

Nella costruzione dei dati, più sotto, si vede che una riga del training su 14 (532 su 7.458, il 7,1%) ha almeno una feature oltre le soglie; la quota di passaggi completati resta la stessa (63,7%), quindi togliere queste righe non sbilancia le classi.
````
</details>

<details><summary>Cella 15 (markdown): dopo (aggiunto)</summary>

````markdown
**Che cosa dice la tabella** (training, 7.458 righe; regola di Tukey con k = 3).

- **Feature con outlier**:
  - `yards_to_go`: 54 righe sopra 22 yard;
  - `time_to_throw`: 52 lanci dopo 6,5 s (fino a 12,1 s);
  - `score_diff`: 7 sotto −41 e 9 sopra +36 punti;
  - `depth_at_throw`: 5 ricezioni oltre 35,8 yard;
  - `separation_at_pass_forward`: una riga oltre 15,5 yard.
- **Nessun outlier** in `cushion`, `game_clock`, `yards_to_endline` e `speed_at_throw`. Per `game_clock` e `yards_to_endline` i limiti sono fuori dall'intervallo possibile (0–900 s, 1–99 yard). `speed_at_throw` arriva al massimo a 10,16 yd/s, sotto il limite di 16,9.
- **Lato basso**: l'unico lato basso con outlier è quello di `score_diff`. Le altre variabili hanno un limite fisico in basso (0 o 1) e i valori si ammassano lì invece di allungarsi in una coda, quindi il limite basso di Tukey cade sotto il minimo.

Con k = 3 restano segnalati solo i valori davvero lontani dal resto. Nessuno di questi valori è un errore. Sono lanci molto tardivi o molto profondi, azioni con molte yard da fare, partite molto sbilanciate. Li togliamo dal training della regressione logistica perché hanno troppa leva su un modello lineare, non perché siano sbagliati. Per questo il GBT li tiene.

Nella cella seguente si vede che **124 righe del training su 7.458 (1,7%)** hanno almeno una feature fuori dai limiti. La quota di passaggi completati passa da 63,7% a 63,9%, quindi togliere queste righe non sbilancia le classi. Nel test 28 azioni su 1.937 hanno almeno un valore fuori dai limiti: restano nel test, con il valore riportato al limite.
````
</details>

<details><summary>Cella 16 (markdown): prima (rimosso)</summary>

````markdown
### Costruzione dei dati per la regressione logistica

- **Training (`train_lr`)**: si eliminano le righe con almeno una feature oltre le soglie. Un `cushion` mancante non è un outlier: resta e lo riempie l'`Imputer` nella Pipeline.
- **Test (`test_lr`)**: non si elimina nessuna riga. Il test deve restare lo stesso per tutti i modelli (stesse 1.937 azioni del GBT e della baseline), e quando si fa una previsione non si può scartare un'azione perché è insolita. I valori oltre le soglie vengono invece riportati alla soglia del training (*capping*): il modello non vede mai valori fuori dall'intervallo su cui è stato addestrato.
- **Stesso training per A e B**: le righe si eliminano guardando tutte le feature, comprese quelle del tracking. Così A e B della regressione logistica si addestrano sulle stesse azioni e il confronto tra le due versioni cambia solo per le feature.

Limite da dichiarare: le soglie sono calcolate una volta su tutto il training, prima della cross-validation, perché eliminare righe non si può fare con uno stage della Pipeline. I fold di validazione quindi hanno già contribuito alle soglie: l'effetto riguarda solo la scelta degli iperparametri, non il test.
````
</details>

<details><summary>Cella 16 (markdown): dopo (aggiunto)</summary>

````markdown
### Costruzione dei dati per la regressione logistica

- **Training (`train_lr`)**: si eliminano le righe con almeno una feature fuori dai limiti di Tukey. Un `cushion` mancante non è un outlier: resta e lo riempie l'`Imputer` nella Pipeline.
- **Test (`test_lr`)**: non si elimina nessuna riga. Il test deve restare lo stesso per tutti i modelli (stesse 1.937 azioni del GBT e della baseline), e quando si fa una previsione non si può scartare un'azione perché è insolita. I valori fuori dai limiti vengono invece riportati al limite calcolato sul training (*capping*): il modello non vede mai valori fuori dall'intervallo su cui è stato addestrato.
- **Stesso training per A e B**: le righe si eliminano guardando tutte le feature, comprese quelle del tracking. Così A e B della regressione logistica si addestrano sulle stesse azioni e il confronto tra le due versioni cambia solo per le feature.

Limite da dichiarare: i limiti sono calcolati una volta su tutto il training, prima della cross-validation, perché eliminare righe non si può fare con uno stage della Pipeline. I fold di validazione quindi hanno già contribuito ai limiti: l'effetto riguarda solo la scelta degli iperparametri, non il test.
````
</details>

<details><summary>Cella 17 (code): prima (rimosso)</summary>

````python
from functools import reduce

# soglie al quantile P_OUT, solo sui lati che hanno una coda rada (calcolate sul training)
lati = {r.colonna: (pd.notna(r.q_ottimale_basso), pd.notna(r.q_ottimale_alto)) for r in tab_out.itertuples()}
col_outlier = [c for c, (basso, alto) in lati.items() if basso or alto]
quantili = train.approxQuantile(col_outlier, [P_OUT, 1 - P_OUT], 0.0001)
limiti = {c: (q[0] if lati[c][0] else None, q[1] if lati[c][1] else None)
          for c, q in zip(col_outlier, quantili)}
display(pd.DataFrame([(c, lo, hi) for c, (lo, hi) in limiti.items()],
                     columns=["feature", "soglia_bassa", "soglia_alta"]))

def oltre_soglia(c):
    lo, hi = limiti[c]
    cond = F.lit(False)
    if lo is not None:
        cond = cond | (F.col(c) < lo)
    if hi is not None:
        cond = cond | (F.col(c) > hi)
    return F.coalesce(cond, F.lit(False))   # valore mancante (cushion): non è un outlier

almeno_uno = reduce(lambda a, b: a | b, [oltre_soglia(c) for c in col_outlier])

# quante righe tocca ogni soglia, nel training e nel test
for nome, d in [("train", train), ("test", test)]:
    print(nome)
    d.agg(*[F.sum(oltre_soglia(c).cast("int")).alias(c) for c in col_outlier],
          F.sum(almeno_uno.cast("int")).alias("almeno_una_feature")).show(vertical=True)

# training senza outlier: si eliminano le righe
train_lr = train.filter(~almeno_uno).cache()
n_train, n_lr = train.count(), train_lr.count()
print(f"training: {n_train} -> {n_lr} righe (eliminate {n_train - n_lr}, {100 * (n_train - n_lr) / n_train:.1f}%)")
print("quota di completati  prima:", round(train.agg(F.avg("label")).first()[0], 3),
      " dopo:", round(train_lr.agg(F.avg("label")).first()[0], 3))

# test: stesse righe, valori riportati entro le soglie del training (capping)
test_lr = test
for c in col_outlier:
    lo, hi = limiti[c]
    if lo is not None:
        test_lr = test_lr.withColumn(c, F.when(F.col(c) < lo, lo).otherwise(F.col(c)))
    if hi is not None:
        test_lr = test_lr.withColumn(c, F.when(F.col(c) > hi, hi).otherwise(F.col(c)))
test_lr = test_lr.cache()
print("test:", test.count(), "righe ->", test_lr.count(), "righe (nessuna eliminata)")
````
</details>

<details><summary>Cella 17 (code): dopo (aggiunto)</summary>

````python
from functools import reduce

# limiti di Tukey (k = 3) calcolati sul training nella cella precedente (tab_out)
limiti = {r.colonna: (r.limite_basso, r.limite_alto) for r in tab_out.itertuples()}
col_outlier = list(limiti)

def oltre_soglia(c):
    lo, hi = limiti[c]
    return F.coalesce((F.col(c) < lo) | (F.col(c) > hi), F.lit(False))   # valore mancante (cushion): non è un outlier

almeno_uno = reduce(lambda a, b: a | b, [oltre_soglia(c) for c in col_outlier])

# quante righe tocca ogni limite, nel training e nel test
for nome, d in [("train", train), ("test", test)]:
    print(nome)
    d.agg(*[F.sum(oltre_soglia(c).cast("int")).alias(c) for c in col_outlier],
          F.sum(almeno_uno.cast("int")).alias("almeno_una_feature")).show(vertical=True)

# training senza outlier: si eliminano le righe
train_lr = train.filter(~almeno_uno).cache()
n_train, n_lr = train.count(), train_lr.count()
print(f"training: {n_train} -> {n_lr} righe (eliminate {n_train - n_lr}, {100 * (n_train - n_lr) / n_train:.1f}%)")
print("quota di completati  prima:", round(train.agg(F.avg("label")).first()[0], 3),
      " dopo:", round(train_lr.agg(F.avg("label")).first()[0], 3))

# test: stesse righe, valori riportati entro i limiti del training (capping)
test_lr = test
for c in col_outlier:
    lo, hi = limiti[c]
    test_lr = test_lr.withColumn(c, F.when(F.col(c) < lo, lo).when(F.col(c) > hi, hi).otherwise(F.col(c)))
test_lr = test_lr.cache()
print("test:", test.count(), "righe ->", test_lr.count(), "righe (nessuna eliminata)")
````
</details>

<details><summary>Cella 35 (markdown): prima (rimosso)</summary>

````markdown
**Risultato** (dalla nostra esecuzione: dopo aver rieseguito il notebook controllate che i numeri coincidano).

Togliere gli outlier dal training della regressione logistica cambia pochissimo sul test: ROC-AUC da 0,733 a 0,734 nella versione A e da 0,748 a 0,746 nella B, con accuracy, F1 e PR-AUC quasi identiche. Le differenze sono più piccole di quella tra A e B. Che cosa ci dice:

- **i valori estremi non distorcevano il modello lineare**: la standardizzazione e la regolarizzazione L1 scelta dal tuning (`elasticNetParam = 1`) ne limitavano già l'effetto;
- **l'unico cambiamento visibile è nei coefficienti della versione B**: senza gli outlier `time_to_throw` va a 0. Il suo peso veniva quindi dalle code: nel training i lanci dopo 6,2 s sono completati solo nel 42% dei casi e quelli entro 1 s sempre, contro il 64% medio. Tolti questi casi, il tempo di lancio non aggiunge informazione a profondità e separazione. Questo mostra anche il limite di togliere gli outlier: qui erano valori reali e informativi;
- **il vantaggio di B su A resta** (circa +0,013 di ROC-AUC con e senza outlier): il contributo delle feature del tracking non dipende dai valori estremi.

Il confronto si può riportare come verifica di robustezza: le conclusioni sul modello lineare non dipendono dagli outlier.
````
</details>

<details><summary>Cella 35 (markdown): dopo (aggiunto)</summary>

````markdown
**Risultato** (dalla nostra esecuzione, con i limiti di Tukey a k = 3: dopo aver rieseguito il notebook controllate che i numeri coincidano).

| | ROC-AUC test | PR-AUC test | accuracy | F1 | CV ROC-AUC |
|---|---|---|---|---|---|
| Logistica A | 0,733 | 0,799 | 0,699 | 0,674 | 0,746 |
| Logistica A senza outlier | 0,733 | 0,799 | 0,699 | 0,674 | 0,745 |
| Logistica B | 0,748 | 0,817 | 0,700 | 0,683 | 0,754 |
| Logistica B senza outlier | 0,747 | 0,815 | 0,700 | 0,684 | 0,751 |

Togliere gli outlier (124 righe, l'1,7% del training) **non cambia i risultati sul test**. Nella versione A le metriche sono identiche. Nella B le differenze sono di un millesimo o due, molto più piccole della differenza tra A e B. Che cosa ci dice:

- **i valori estremi non distorcevano il modello lineare**: sono pochi, e la standardizzazione e la regolarizzazione L1 scelta dal tuning (`regParam = 0,01`, `elasticNetParam = 1`, la stessa con e senza outlier) ne limitavano già l'effetto;
- **i coefficienti restano quasi uguali**: nella versione A le importanze per variabile cambiano di pochi centesimi (`route_ran` 0,73 → 0,72, `separation_at_pass_forward` 0,65 → 0,66). Nella B l'unico cambiamento visibile è `time_to_throw`, il cui coefficiente si dimezza (0,066 → 0,034): una parte del suo peso veniva dai 52 lanci dopo 6,5 s, cioè proprio dalla coda tolta. È anche il limite di togliere gli outlier: qui erano valori reali e informativi;
- **il vantaggio di B su A resta** (circa +0,014 di ROC-AUC sul test con e senza outlier): il contributo delle feature del tracking non dipende dai valori estremi.

Il confronto si può riportare come verifica di robustezza: le conclusioni sul modello lineare non dipendono dagli outlier. Il GBT, che non risente degli outlier, ha ROC-AUC 0,736 (A) e 0,749 (B): il modello lineare con o senza outlier resta allo stesso livello dell'albero.
````
</details>

### `01_data_understanding/01b_games.ipynb`

<details><summary>Cella 12 (markdown): prima (rimosso)</summary>

````markdown
### Outlier

`games.csv` non contiene misure continue: `game_id` e `game_key` sono identificativi, `season`, `season_type` e le squadre sono categorie, e `week` è un intero che la cella precedente ha già confrontato con gli intervalli ammessi per ogni tipo di stagione (0 valori fuori intervallo). Il metodo dei quantili usato negli altri notebook non si applica: in questa tabella non ci sono outlier da cercare.
````
</details>

<details><summary>Cella 12 (markdown): dopo (aggiunto)</summary>

````markdown
### Outlier

`games.csv` non contiene misure continue: `game_id` e `game_key` sono identificativi, `season`, `season_type` e le squadre sono categorie, e `week` è un intero che la cella precedente ha già confrontato con gli intervalli ammessi per ogni tipo di stagione (0 valori fuori intervallo). La regola di Tukey usata negli altri notebook non si applica: in questa tabella non ci sono outlier da cercare.
````
</details>


---

## Aggiornamento: capping invece dell'eliminazione (notebook 05)

Le righe con outlier non vengono più eliminate dal training della logistica. In training e test i valori fuori dai limiti di Tukey (k = 3, calcolati sul training) vengono riportati al limite. Gli indici delle celle si riferiscono al notebook com'era al momento della modifica (36 celle). Una copia della versione precedente è in `/private/tmp/claude-501/s/818356280109/scratchpad/tukey/05_before_capping.ipynb`.

- Cella 7 (markdown): non cita più `train_lr`.
- Cella 13 (markdown): "togliere solo i punti con una leva…" → "riportare al limite solo i punti con una leva…".
- Cella 15 (markdown): **rimossa** la frase sulle 124 righe eliminate e sulla quota di completati; **aggiunte** le azioni toccate dal capping (124 nel training, 28 nel test).
- Cella 16 (markdown): **rimossa** la sezione "Costruzione dei dati" (eliminazione nel training, `train_lr`/`test_lr`); **aggiunta** la sezione "Capping per la regressione logistica".
- Cella 17 (codice): **rimossi** `train_lr`, `test_lr`, `oltre_soglia` e i conteggi colonna per colonna; **aggiunta** la funzione `capping(df)` con un solo conteggio delle azioni toccate.
- Cella 29 (codice): `cv_logistica(numeriche_lr)` → `cv_logistica(numeriche_lr, dati=train)`.
- Cella 30 (markdown): titolo e testo da "sui dati senza outlier" a "con capping".
- Cella 31 (codice): **rimossa** la funzione duplicata `cv_logistica_dati`; **aggiunte** le chiamate `cv_logistica(..., capping(train))` e le previsioni su `capping(test)`. Variabili `*_out` → `*_cap`.
- Cella 33 (markdown) e cella 34 (codice): "senza outlier" → "con capping".
- Cella 35 (markdown): risultati riscritti. Logistica A ROC-AUC 0,733 → 0,733, B 0,748 → 0,749. I coefficienti sono praticamente invariati.
