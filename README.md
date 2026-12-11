# Coworkerz

> **English summary:** Engineering and research workshop of Marco at Coworker Research (Coworkerz):
> a human-plus-AI collective building browser games, research software and security tooling in small,
> verified steps. 21 repositories are public — games you can play right in the browser, reproducible
> physics and quantum research code, and security and developer tools. Documentation is partly in
> German, partly in English.

Engineering- und Forschungs-Werkstatt von Marco (Coworker Research / Coworkerz).
Ein Mensch-plus-KI-Kollektiv, das Spiele, Forschungssoftware und Werkzeuge in kleinen,
überprüften Schritten baut.

**Öffentlich sind 21 Repos** (Stand Dezember 2026): 8 Spiele, 6 Forschungsprojekte,
5 Sicherheits- und Werkzeug-Projekte, dazu dieses Profil und [`.github`](https://github.com/marcohost33-maker/.github)
mit den gemeinsamen Issue- und PR-Vorlagen. Weitere Projekte sind privat und werden einzeln
freigegeben, sobald sie geprüft sind.

## Spiele

Alle Spiele laufen im Browser.

**Die NIGIN-Welten** — mit dem Füchslein Nigin und seinen Gefährten. Sie laufen offline,
ohne Konto, und die Welt sendet keine Daten.

| Welt | Worum es geht | Spielen |
|---|---|---|
| [Drei Wesen](https://github.com/marcohost33-maker/nigin-drei-wesen) | Fuchs, Rabe und Geist in einer kleinen 3D-Welt | [▶ spielen](https://marcohost33-maker.github.io/nigin-drei-wesen/) |
| [Hauswelt](https://github.com/marcohost33-maker/nigin-hauswelt) | Atelierhaus und Aarewelt zum Erkunden in 3D | [▶ spielen](https://marcohost33-maker.github.io/nigin-hauswelt/) |
| [Wasserwelt](https://github.com/marcohost33-maker/nigin-wasserwelt) | 3D-Wasserwelt mit Wetter und Unterwasserwelt | [▶ spielen](https://marcohost33-maker.github.io/nigin-wasserwelt/) |
| [Städtegenerator](https://github.com/marcohost33-maker/nigin-staedtegenerator) | eigene Stadt in 2,5D und als Comic, mit Missionen | [▶ spielen](https://marcohost33-maker.github.io/nigin-staedtegenerator/) |
| [Vegetation Lab](https://github.com/marcohost33-maker/nigin-vegetation-lab) | Wiese und Kornfeld auf Hexfeldern, mit Wind | [▶ spielen](https://marcohost33-maker.github.io/nigin-vegetation-lab/) |
| [Weltengenerator](https://github.com/marcohost33-maker/nigin-weltengenerator-studio) | Landschaften aus Parametern und Hex-Baukasten | [▶ spielen](https://marcohost33-maker.github.io/nigin-weltengenerator-studio/) |

**GolHex** — zelluläre Automaten auf dem Sechseckgitter.

- [HexGol](https://github.com/marcohost33-maker/HexGol) — hexagonales Game of Life (Carter-Bays-Topologie)
  mit reellwertigen Physik-Modi und 16 klassischen Hex-Regeln · [▶ spielen](https://golhex.pages.dev)
- [golhex-3d](https://github.com/marcohost33-maker/golhex-3d) — dieselben Hex-Regeln als 3D-Säulen,
  dazu eine geprüfte 3D-Diffusion; Offline-Spiel als einzelne HTML-Datei, die man selbst baut (Vorabversion).

## Forschung

- [Liouscope](https://github.com/marcohost33-maker/Liouscope) — Relaxations-Diagnostik für offene
  Quanten-Gittersysteme (GKSL/Lindblad); Python-Paket auf PyPI, zitierbar über Zenodo-DOI.
- [qec-engine](https://github.com/marcohost33-maker/qec-engine) — Monte-Carlo/MCRG-Prüfstand für
  Schwellen der Quanten-Fehlerkorrektur; Forschungsprototyp.
- [phi-hex](https://github.com/marcohost33-maker/phi-hex) — XY/BKT-Physik auf Dreiecks-, Honeycomb-
  und Kagome-Gittern (Wolff, Wang-Landau, Finite-Size-Scaling); Forschungscode.
- [hexa-ntk](https://github.com/marcohost33-maker/hexa-ntk) — PyTorch-Trainingsinfrastruktur für
  Neural-Operator-Läufe auf hexagonalen Gittern; Forschungscode, noch kein trainiertes Modell.
- [atomic-information-lab](https://github.com/marcohost33-maker/atomic-information-lab) — exakter
  Informationswert und optimales Stoppen für diskrete Zwei-Zustands-Messmodelle, mit unabhängigem
  Orakel in rationaler Arithmetik; nur synthetische Modelle, keine Hardware-Aussage.
- [equal3](https://github.com/marcohost33-maker/equal3) — Forschungsprototyp für authentisierten
  lokalen Zustand mit externen Zeugen; Release-Entscheid NO-GO.

## Sicherheit und Werkzeuge

- [browser](https://github.com/marcohost33-maker/browser) — offline-fähige Laufzeit für fremde
  Web-Apps; Architektur- und Sicherheitsgrundlage, noch keine lauffähige Laufzeit.
- [ultratreiber](https://github.com/marcohost33-maker/ultratreiber) — Forschungs-Demonstrator eines
  isolierten, nur lesenden Zugriffs-Brokers (Linux, Windows); nicht produktionsreif.
- [safeforge](https://github.com/marcohost33-maker/safeforge) — absturzfeste Datei- und SQLite-Aufnahme:
  Referenzbibliothek und Prüfstand (Intent-first-Commit, fsync, atomares Veröffentlichen,
  gehärtete ZIP-Prüfung) mit ausführbarer Falsifikation gängiger Atomaritäts-Annahmen.
- [ark](https://github.com/marcohost33-maker/ark) — ARK-Core: deterministischer Audit-, Herkunfts- und
  Validierungskern (Python-Werkzeuge und JSON-Schemas) für reproduzierbare Forschungs-Pipelines.
- [Lumos](https://github.com/marcohost33-maker/Lumos) — kleiner persönlicher Assistent: Erinnerungen und
  Google-Drive-Sync als Python-Bibliothek und `lumos`-CLI.

## Arbeitsweise

- **Reality-Anchor:** belegte Resultate statt Behauptungen; "Tests N/N PASS (verified)".
- **Draft-first:** Beiträge starten als Draft-PR und werden erst nach einer
  überprüften Definition-of-Done auf "ready" gesetzt.
- **Review vor Merge:** ein unabhängiger Prüfschritt geht jedem Merge voraus,
  bei sicherheitsnahen Änderungen zusätzlich eine Prüfung durch eine zweite Modellfamilie.

Details zu Beiträgen stehen in der PR-Vorlage des `.github`-Repos.

<sub>Coworker Research / Coworkerz · gebaut als Mensch-plus-KI-Zusammenarbeit</sub>
