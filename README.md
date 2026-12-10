# Szenarienersteller: Unser Orbit, unsere Entscheidungen

Ein Prototyp aus einer Bachelorarbeit (Wirtschaftsinformatik, JKU Linz) zum Thema
**Geschäftsprozessmanagement für die nachvollziehbare Szenarioentwicklung**.

Beiträge aus Beteiligungsformaten (z. B. World Café, Co-Design, Stakeholder-Workshop) werden in
verzweigte, simulationsfähige Szenarien überführt. Jede Entscheidung im Szenario ist auf ihren Ursprung
(Beitrag, Subjekt, Begründung) zurückführbar.

**Live ansehen:** https://jien234.github.io/szenarienersteller/

**Nur Mitspielen (ohne Werkstatt, z. B. für Schulklassen):** https://jien234.github.io/szenarienersteller/#mitspielen

## Zwei Bereiche

**Mitspielen** – für Bürger:innen
- allein (mit Rolle wie Schüler:in, Landwirt:in, Pendler:in …) oder in der Gruppe mit Abstimmung
- alltagsnahe Rollen-Szenarien: Wahl von Anbietern mit „Weltraum-Check“, Folgen „für dich“ und „wenn viele so handeln wie du“
- die Zukunftsansicht hängt von den getroffenen Entscheidungen ab
- Jahresleiste, drehbarer 3D-Globus und Weltkarte zeigen, wie sich Orbit und Erde verändern
- Optionskarten mit Folgen-Pfeilen, Waage für Vor- und Nachteile, Wahrscheinlichkeit und Zitaten aus der Beteiligung
- Infoboxen, Begriffserklärungen, Zeitsprung in die Zukunft
- Barrierefreiheit: große Schrift, starker Kontrast, weniger Text, Bewegung aus, Vorlesen

**Werkstatt** – für Moderation und Forschung
- Szenario-Editor als Graph (Situation, Entscheidung, Regel, Ende)
- Beiträge, Subjekte (SID) und Kennzahlen verwalten
- Simulation mit Startwerten und Vergleich von Durchläufen
- Nachvollziehbarkeits-Prüfung (Anteil rückführbarer Entscheidungen, Lücken, Sackgassen)
- Import und Export als JSON

## Hinweise
- Alle Inhalte (Beiträge, Szenarien, Zahlen) sind **erfundene Beispieldaten**. Die Firmen StarWave, OrbitNet, SkyFarm und AgroOrbit sind **erfunden**.
- Die Zukunftsansicht zeigt eine vereinfachte, mögliche Entwicklung zur Veranschaulichung, **keine Vorhersage**.
- Daten werden nur im Browser (localStorage) gespeichert; es gibt keinen Server.

## Lokal starten
Wegen der Kartendaten braucht es einen kleinen Webserver:
```
python3 -m http.server 8000
```
Dann http://localhost:8000 öffnen.

## Verwendete Bibliotheken
three.js (MIT), D3 (ISC), topojson-client (ISC), Tabler Icons (MIT), world-atlas / Natural Earth (ISC, Public Domain).
Lizenztexte in `lib/licenses/`.
