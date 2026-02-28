# Von der quadratischen Folge zur Kegelhelix

**From the Quadratic Sequence to the Conical Helix**

*Dogan Balban, 2026*

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.18819019.svg)](https://doi.org/10.5281/zenodo.18819019)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

---

## Überblick / Overview

Diese Arbeit entwickelt einen vollständigen analytischen und geometrischen
Rahmen für die quadratische Ganzzahlfolge

$$k(n) = \frac{2n^2 + 3n + 1}{6},$$

die genau für $n \equiv 1, 5 \pmod{6}$ ganzzahlige Werte annimmt.

Aus der Differenzenstruktur dieser Folge wird — über eine bewiesene
Eindeutigkeitsaussage — eine Archimedische Spirale mit der Steigungskonstante
$a = 6/\pi^2 = 1/\zeta(2)$ hergeleitet. Deren Erweiterung um eine lineare
Höhenfunktion ergibt eine dreidimensionale Kegelhelix auf einem geraden
Kreiskegel mit Halböffnungswinkel $\alpha = \arctan(2/\pi) \approx 32{,}48°$.

Der algebraische Kern der Konstruktion ist die Fundamentalidentität
$(4n+3)^2 = 48\,k(n)+1$, die eine universelle Größe
$Q(k) = \sqrt{48k+1}$ definiert, aus der alle drei Helixkoordinaten
als exakte geschlossene Funktionen folgen.

Als Korollar erscheinen **alle Primzahlen $p > 3$** als ausgezeichnete
Teilmenge der ganzzahligen Punkte auf der Helix.

---

## Projektstruktur

```
.
├── main.tex                    # Hauptdatei (pdflatex + biber)
├── references.bib              # Bibliografie
├── chapters/
│   ├── abstract.tex            # Zusammenfassung (DE + EN)
│   ├── vorwort.tex             # Vorwort
│   ├── 01_einleitung.tex       # Einleitung und Motivation
│   ├── 02_arithmetik.tex       # Arithmetische Grundlagen
│   ├── 02a_distances.tex       # Euklidische Distanzen
│   ├── 02b_distanz_sequenzen.tex # Distanzsequenzen
│   ├── 03_spirale.tex          # Archimedische Spirale (Eindeutigkeit)
│   ├── 04_parametrisierung.tex # p-Parametrisierung
│   ├── 05_bogenlaenge.tex      # Bogenlänge der Spirale
│   ├── 05a_bogenlaenge_spirale.tex # Bogenlänge (detailliert)
│   ├── 05b_bogenlaenge_parabel.tex # Bogenlänge der Parabel
│   ├── 06_taylor.tex           # Taylor-Approximation
│   ├── 07_kegel.tex            # Kegelform als 3D-Hülle
│   ├── 08_helix.tex            # Die Kegelhelix
│   ├── 08a_helixprimes.tex     # Primzahlen auf der Helix
│   ├── 08b_parabelhelix.tex    # Höhenfunktion aus der Parabel
│   ├── 09_beispiele.tex        # Bogenlängenvergleich
│   ├── 10_formelsammlung.tex   # Formelsammlung
│   ├── 11_zusammenfassung.tex  # Zusammenfassung und Ausblick
│   ├── 12_grafiken.tex         # Grafiken und Plots
│   ├── 13_visualisierung.tex   # Q-Parametrisierung und Strahlen
│   ├── 14_kegelstrahlen.tex    # Geometrie der Kegelstrahlen
│   └── appendix.tex            # Anhang (Python-Code, Verifikation)
├── bilder/                     # Abbildungen (JPEG/PNG)

```

## Kompilierung

```bash
pdflatex main.tex
biber main
pdflatex main.tex
pdflatex main.tex
```

Voraussetzungen: TeX Live 2023+ oder MiKTeX mit den Paketen
`amsmath`, `tcolorbox`, `booktabs`, `biblatex`, `hyperref`, `siunitx`,
`graphicx`, `geometry`, `babel` (ngerman).

## Zentrale Ergebnisse

| Ergebnis | Formel |
|----------|--------|
| Spiralgleichung | $r(\theta) = \frac{6}{\pi^2}\,\theta$ |
| Radiendifferenz | $\Delta R = \frac{12}{\pi}$ |
| Helixparametrisierung | $\gamma(\theta) = \bigl(\frac{6}{\pi^2}\theta\cos\theta,\; \frac{6}{\pi^2}\theta\sin\theta,\; -\frac{3}{4}+\frac{3}{\pi}\theta\bigr)$ |
| Fundamentalidentität | $(4n+3)^2 = 48\,k(n)+1$ |
| Integer-Punkte | $\theta_n = \frac{\pi}{3}n + \frac{\pi}{4}$ |
| Halböffnungswinkel | $\alpha = \arctan(2/\pi) \approx 32{,}48°$ |

## MSC 2020

11B25 (Arithmetic progressions) · 53A04 (Curves in Euclidean and related spaces) ·
11A41 (Primes) · 11B83 (Special sequences and polynomials)

## Interaktive Visualisierungen

Die Spirale und Helix können interaktiv in
[Desmos](https://www.desmos.com/calculator) erkundet werden.
Archimedic equidistant spiral: https://www.desmos.com/calculator/auwyillfll
Conical Helix Spiral: https://www.desmos.com/3d/drdt62xmz9
quadratic kurve:  https://www.desmos.com/calculator/f71643ebff

## Lizenz

Dieses Werk ist lizenziert unter der
[Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).

## Zitierung

```bibtex
@misc{Balban2026,
  author       = {Balban, Dogan},
  title        = {Von der quadratischen Folge zur Kegelhelix},
  year         = {2026},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.18819019},
  url          = {https://doi.org/10.5281/zenodo.18819019}
}
```

## Kontakt

- GitHub: [dogan1908](https://github.com/dogan1908)
