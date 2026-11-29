# Prorakel · Prognose-Archiv

Jede Prognose der [Prorakel-Engine](https://prorakel.de/so-funktionierts?via=github),
**vor dem Anpfiff festgelegt** und nach dem Abpfiff ausgewertet — auch die, die
danebenlagen. Täglich aktualisiert. Dieselben Zeilen stehen in der
[Bilanz auf prorakel.de](https://prorakel.de/bilanz?via=github).

**Stand 29.11.2026:** 6.106 ausgewertete Spiele aus 67 Wettbewerben,
2026-06-11 bis 2026-11-28. Die Tendenz (Heimsieg, Unentschieden, Auswärtssieg) traf in
54,2 % der 6.106 Spiele (3.309), die Stärkste Ansage in
75,4 % (4.606), das exakte Ergebnis in 11,0 % (673).

## Datei

`prognosen.csv` — eine Zeile je Spiel, UTF-8, Komma-getrennt.

| Spalte | Bedeutung |
|---|---|
| `datum` | Spieltag (deutsche Zeit) |
| `wettbewerb` | Kürzel des Wettbewerbs (Tabelle unten) |
| `heim`, `gast` | Mannschaften |
| `tendenz` | `1` Heimsieg · `X` Unentschieden · `2` Auswärtssieg |
| `ergebnis_prognose` | wahrscheinlichstes Ergebnis laut Engine |
| `staerkste_ansage` | die Aussage mit der höchsten Wahrscheinlichkeit für dieses Spiel |
| `staerkste_ansage_wahrscheinlichkeit` | vor dem Anpfiff angesagte Wahrscheinlichkeit (0–1) |
| `endstand_90_min` | Endstand nach 90 Minuten (ohne Verlängerung/Elfmeterschießen) |
| `tendenz_getroffen`, `ergebnis_getroffen`, `staerkste_ansage_getroffen` | `1` getroffen · `0` verfehlt |
| `rps` | Ranked Probability Score der 1X2-Prognose (kleiner = besser) |

Gezählt wird je Spiel die **letzte Prognose vor dem Anpfiff**; nachträglich
ändert sich keine Zeile. Methode in einem Satz: Elo für die Stärke, Poisson für
die Tore — ausführlich unter [So rechnet das Orakel](https://prorakel.de/so-funktionierts?via=github).

## Je Wettbewerb

| Wettbewerb | Spiele | Tendenz getroffen |
|---|---|---|
| Conference League | 278 | 59,7 % |
| Championship | 215 | 47,4 % |
| League One | 191 | 45,5 % |
| La Liga 2 | 167 | 50,3 % |
| Europa League | 158 | 55,7 % |
| Nations League | 156 | 64,1 % |
| 1. Lig | 156 | 46,2 % |
| Champions League | 152 | 64,5 % |
| 3. Liga | 147 | 49,7 % |
| I Liga | 141 | 41,8 % |
| Ekstraklasa | 138 | 47,1 % |
| Serie B | 135 | 45,2 % |
| Allsvenskan | 135 | 49,6 % |
| La Liga | 134 | 57,5 % |
| Superettan | 132 | 48,5 % |
| Serie A | 124 | 62,9 % |
| Eredivisie | 121 | 50,4 % |
| 1. Division | 118 | 58,5 % |
| Ligue 2 | 117 | 47,0 % |
| 2. Bundesliga | 114 | 51,8 % |
| Premier League | 114 | 49,1 % |
| Saudi Pro League | 114 | 57,0 % |
| Jupiler Pro League | 113 | 61,9 % |
| Süper Lig | 112 | 55,4 % |
| First NL | 108 | 37,0 % |
| Ligue 1 | 105 | 53,3 % |
| 2. Liga | 104 | 57,7 % |
| WM 2026 | 104 | 62,5 % |
| Liga Portugal | 102 | 52,9 % |
| Super League 2 | 99 | 51,5 % |
| Bundesliga | 96 | 56,2 % |
| DBU Pokalen | 96 | 53,1 % |
| Eliteserien | 96 | 51,0 % |
| 1. Division | 94 | 42,6 % |
| Superliga | 91 | 53,8 % |
| Super League | 87 | 51,7 % |
| Premiership | 83 | 51,8 % |
| Bundesliga | 81 | 61,7 % |
| Super League | 79 | 63,3 % |
| League One | 74 | 63,5 % |
| Veikkausliiga | 72 | 48,6 % |
| HNL | 72 | 51,4 % |
| Championship | 72 | 58,3 % |
| League Two | 69 | 49,3 % |
| Challenge League | 66 | 59,1 % |
| First Division | 60 | 46,7 % |
| Puchar Polski | 54 | 48,1 % |
| Ykkösliiga | 52 | 59,6 % |
| Premier Division | 52 | 53,8 % |
| DFB-Pokal | 48 | 70,8 % |
| Schweizer Cup | 48 | 68,8 % |
| Copa del Rey | 43 | 74,4 % |
| ÖFB Cup | 43 | 72,1 % |
| Coupe de France | 42 | 61,9 % |
| FA Cup | 38 | 57,9 % |
| Hrvatski kup | 38 | 63,2 % |
| Taça de Portugal | 38 | 55,3 % |
| Griechischer Pokal | 36 | 63,9 % |
| Scottish Cup | 34 | 67,6 % |
| Svenska Cupen | 33 | 69,7 % |
| Türkiye Kupası | 32 | 59,4 % |
| Coppa Italia | 28 | 67,9 % |
| Belgischer Pokal | 22 | 81,8 % |
| KNVB Beker | 16 | 43,8 % |
| FAI Cup | 15 | 66,7 % |
| DFL-Supercup | 1 | 100,0 % |
| Suomen Cup | 1 | 100,0 % |
| **Gesamt** | **6.106** | **54,2 %** |

Kleine Stichproben schwanken stark — ein Wettbewerb mit wenigen Spielen sagt
wenig über die Engine.

## Zitieren

Die Nutzung ist frei, Bedingung ist die Quellenangabe. So passt sie:

> Quelle: Prorakel, [prorakel.de](https://prorakel.de/bilanz?via=zitat) · Prognose-Archiv, Stand 29.11.2026

Ein Satz zum Übernehmen — Stichprobe und Stand stehen schon drin:

> Laut dem Prognose-Archiv von Prorakel traf die vor dem Anpfiff festgelegte
> Tendenz in 54,2 % von 6.106 Spielen aus 67 Wettbewerben (Stand 29.11.2026).

Für wissenschaftliche Arbeiten liefert GitHub über „Cite this repository“
(rechte Spalte, aus `CITATION.cff`) die Angabe als APA und BibTeX.

## In English

Every pre-match forecast of the Prorakel engine (Elo ratings for team strength,
Poisson for goals), fixed before kick-off and evaluated after the final
whistle — including the misses. 6.106 matches from 67 competitions,
2026-06-11 to 2026-11-28, updated daily. Column names are German: `datum` date ·
`wettbewerb` competition · `heim`/`gast` home/away · `tendenz` 1/X/2 call ·
`ergebnis_prognose` most likely score · `staerkste_ansage` the statement with
the highest probability, `staerkste_ansage_wahrscheinlichkeit` its pre-match
probability · `endstand_90_min` score after 90 minutes · `…_getroffen` hit (1)
or miss (0) · `rps` ranked probability score. Licence CC BY 4.0, attribution
“Prorakel, prorakel.de”. Prorakel is an analysis service, not a gambling service.

## Lizenz

Daten: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.de)
(Volltext in `LICENSE`) — freie Nutzung mit Quellenangabe „Prorakel, prorakel.de".

Prorakel ist ein Analyse-Angebot, kein Glücksspielangebot. Die Prognosen sind
Wahrscheinlichkeiten, keine Gewissheiten.

Auch ein Orakel kennt seine Grenzen.
