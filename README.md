# NFL Big Data Bowl – progetto DDAM (Gruppo 5)

## Struttura

```
data/
  raw/          i 9 CSV originali del Big Data Bowl (non modificarli)
  processed/    file generati dai notebook 02 (non su git: si ricreano)
notebooks/
  01_data_understanding/   esplorazione, un notebook per tabella
  02_data_preparation/     pulizia e trasformazioni → scrivono in data/processed
archive/        notebook e file vecchi o doppioni, tenuti solo per riferimento
```

I notebook trovano da soli la cartella del progetto (risalgono finché trovano `data/raw`),
quindi funzionano su ogni computer senza cambiare percorsi.

## 01 – Data understanding

| Notebook | Tabella |
|---|---|
| `01_overview_all_tables` | panoramica di tutte le tabelle |
| `01a_players` | players |
| `01b_games` | games |
| `01c_player_play` | player_play |
| `01d_game_tracking` | game_tracking 2023–2025 |
| `01e_combine_results` | combine_results |
| `01f_combine_tracking` | combine_tracking |
| `01g_career_successes` | player_career_successes |

## 02 – Data preparation (eseguire in quest'ordine, uno alla volta)

| Notebook | Legge | Scrive in `data/processed/` |
|---|---|---|
| `02a_prep_tracking_to_parquet` | 3 CSV di tracking | `game_tracking.parquet` (22,65 M righe, partizionato per stagione) |
| `02b_prep_tracking_off_field` | `game_tracking.parquet` | aggiunge `off_field` e `traj_off_field` |
| `02c_prep_tracking_sequences` | `game_tracking.parquet` (dopo 02b), `player_play.csv` | `tracking_sequences.parquet` (una riga per giocatore-azione) |
| `02d_prep_player_play` | `player_play.csv` | `player_play_aggregate.csv` (una riga per azione) |
| `02e_prep_combine` | `combine_results.csv`, `combine_tracking.csv` | `combine_results_clean.csv` (`has_agility_test`) |

Note: i file `.parquet` sono cartelle; si leggono indicando la cartella.
`player_play.csv` con Spark va letto con `multiLine=True` ed `escape='"'`.
# NFL_Big_Data_Bowl_Group_5
