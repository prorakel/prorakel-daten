# Prorakel · Prognose-Archiv

Jede Prognose der [Prorakel-Engine](https://prorakel.de/so-funktionierts?via=github),
**vor dem Anpfiff festgelegt** und nach dem Abpfiff ausgewertet — auch die, die
danebenlagen. Täglich aktualisiert. Dieselben Zeilen stehen in der
[Bilanz auf prorakel.de](https://prorakel.de/bilanz?via=github).

**Stand 28.12.2026:** 7.384 ausgewertete Spiele aus 67 Wettbewerben,
2026-06-11 bis 2026-12-27. Die Tendenz (Heimsieg, Unentschieden, Auswärtssieg) traf in
54,0 % der 7.384 Spiele (3.989), die Stärkste Ansage in
75,6 % (5.583), das exakte Ergebnis in 10,8 % (801).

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
| Conference League | 314 | 60,2 % |
| Championship | 276 | 44,9 % |
| League One | 244 | 45,5 % |
| La Liga 2 | 208 | 51,9 % |
| Serie B | 190 | 42,1 % |
| 1. Lig | 189 | 49,2 % |
| 3. Liga | 180 | 52,2 % |
| Europa League | 176 | 55,7 % |
| La Liga | 172 | 58,1 % |
| Champions League | 170 | 60,6 % |
| Premier League | 170 | 48,8 % |
| Ekstraklasa | 162 | 48,1 % |
| I Liga | 162 | 40,1 % |
| Serie A | 160 | 58,8 % |
| Nations League | 156 | 64,1 % |
| Eredivisie | 151 | 51,0 % |
| Allsvenskan | 145 | 49,7 % |
| Jupiler Pro League | 144 | 56,9 % |
| 2. Bundesliga | 144 | 52,1 % |
| Saudi Pro League | 144 | 59,7 % |
| Süper Lig | 144 | 54,9 % |
| Ligue 2 | 135 | 45,9 % |
| Liga Portugal | 134 | 55,2 % |
| Superettan | 132 | 48,5 % |
| Super League 2 | 128 | 56,2 % |
| Bundesliga | 126 | 54,8 % |
| Ligue 1 | 126 | 51,6 % |
| 2. Liga | 121 | 55,4 % |
| Eliteserien | 120 | 54,2 % |
| 1. Division | 120 | 58,3 % |
| First NL | 117 | 35,0 % |
| Premiership | 112 | 51,8 % |
| Super League | 107 | 49,5 % |
| Super League | 105 | 61,9 % |
| DBU Pokalen | 104 | 52,9 % |
| WM 2026 | 104 | 62,5 % |
| Superliga | 102 | 52,9 % |
| 1. Division | 101 | 43,6 % |
| Bundesliga | 96 | 60,4 % |
| League One | 95 | 62,1 % |
| Championship | 94 | 58,5 % |
| League Two | 89 | 49,4 % |
| HNL | 88 | 51,1 % |
| Copa del Rey | 87 | 67,8 % |
| Challenge League | 81 | 59,3 % |
| Türkiye Kupası | 75 | 73,3 % |
| Coupe de France | 72 | 61,1 % |
| Veikkausliiga | 72 | 48,6 % |
| Puchar Polski | 61 | 47,5 % |
| First Division | 60 | 46,7 % |
| DFB-Pokal | 56 | 67,9 % |
| Schweizer Cup | 56 | 64,3 % |
| FA Cup | 55 | 56,4 % |
| Ykkösliiga | 52 | 59,6 % |
| Premier Division | 52 | 53,8 % |
| Griechischer Pokal | 48 | 66,7 % |
| ÖFB Cup | 43 | 72,1 % |
| Taça de Portugal | 42 | 59,5 % |
| Hrvatski kup | 39 | 64,1 % |
| Scottish Cup | 34 | 67,6 % |
| Coppa Italia | 33 | 63,6 % |
| Svenska Cupen | 33 | 69,7 % |
| Belgischer Pokal | 30 | 73,3 % |
| KNVB Beker | 29 | 62,1 % |
| FAI Cup | 15 | 66,7 % |
| DFL-Supercup | 1 | 100,0 % |
| Suomen Cup | 1 | 100,0 % |
| **Gesamt** | **7.384** | **54,0 %** |

Kleine Stichproben schwanken stark — ein Wettbewerb mit wenigen Spielen sagt
wenig über die Engine.

## Zitieren

Die Nutzung ist frei, Bedingung ist die Quellenangabe. So passt sie:

> Quelle: Prorakel, [prorakel.de](https://prorakel.de/bilanz?via=zitat) · Prognose-Archiv, Stand 28.12.2026

Ein Satz zum Übernehmen — Stichprobe und Stand stehen schon drin:

> Laut dem Prognose-Archiv von Prorakel traf die vor dem Anpfiff festgelegte
> Tendenz in 54,0 % von 7.384 Spielen aus 67 Wettbewerben (Stand 28.12.2026).

Für wissenschaftliche Arbeiten liefert GitHub über „Cite this repository“
(rechte Spalte, aus `CITATION.cff`) die Angabe als APA und BibTeX.

## In English

Every pre-match forecast of the Prorakel engine (Elo ratings for team strength,
Poisson for goals), fixed before kick-off and evaluated after the final
whistle — including the misses. 7.384 matches from 67 competitions,
2026-06-11 to 2026-12-27, updated daily. Column names are German: `datum` date ·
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
