# TBSim – Lernsimulator Transportbeton-Mischwerk

Interaktive Lernsimulation eines Transportbeton-Mischwerks im Browser, gedacht für Ausbildung und Einarbeitung am Leitstand. Läuft als einzelne HTML-Datei ohne Installation, auch auf Tablets.

## Funktionen

**Anlage**
- Seitenansicht mit 6 Bunkern (Sand 0/2, Kies 2/8 und 8/16, Splitt 2/8, 8/16 und 16/22), Wiegeband, Schrägband, Mischturm, Doppelwellenmischer und 6 Zementsilos (CEM I, CEM II, CEM III)
- Meldeleuchten an allen Antrieben und Verschlüssen, Materialfluss in Leitungsfarben, Großanzeigen der Waagen, Ampel an der Ladestelle
- Anlagenteile antippen öffnet ein Bedienfenster für den Handbetrieb

**Prozess**
- Automatik- und Handbetrieb mit Grob- und Feindosierung sowie selbstlernender Nachlaufkorrektur
- Waagen und Mischer arbeiten getrennt: Die nächste Charge wird dosiert, während die vorige mischt
- Beruhigungszeit der Waagen, Befüllfolge des Mischers (Wasser, Zement, Gesteinskörnung, Fließmittel), Mindestmischzeit je Rezeptur
- Feuchtekorrektur über Sonden, w/z-Wert, Toleranzprüfung, Konsistenzverlauf, Ablaufdiagramm
- Frischbetontemperatur aus Zement-, Gesteins- und Wassertemperatur, Warmwasser für Winterbetrieb

**Werksablauf**
- 20 Beispielaufträge mit Baustelle, Bauteil, Einbauart und Fahrzeug
- 5 Fahrmischer mit 7 bis 10 m³; sie fahren ein, werden beladen, fahren aus und kehren zeitgerafft zurück
- 16 Beispielrezepturen mit Expositionsklassen, Grenzwertprüfung und Stoffraumrechnung
- Silobestand, Produktionslogbuch, Lieferscheinarchiv mit Bewertung

**Störungen und Zufallsereignisse** (zuschaltbar)
- Brückenbildung im Silo, leeres Silo, Schieflauf am Wiegeband, klemmender Dosierverschluss, Zementwaage nicht leer, klemmende Entleerklappe, Wasserpumpe zieht Luft, Materialabriss
- NOT-AUS, Motorschutz am Mischer, ausgefallene Feuchtesonde, Fahrmischer steht nicht unter der Schurre, Trommel dreht nicht
- Regen und Kälteeinbruch
- Jede Störung erscheint mit ihrer Behebung in der Störungsbox und im Logbuch

**Schulung**
- 5 Übungen (Zuschauen, Handbetrieb, Regen und Brücken, Großauftrag, Winterbetrieb), Erklärungen und Wissenscheck
- Werkszeit in Berliner Zeit (MEZ/MESZ)

## Starten

`index.html` im Browser öffnen. Es wird nichts installiert.

Über GitHub Pages veröffentlichen: Repository → Settings → Pages → Source „Deploy from a branch“, Branch `main`, Ordner `/ (root)`.

## Hinweis

Unabhängige Lernsimulation, keine Original-Software eines Herstellers. Rezepturen, Kunden und Aufträge sind erfunden; Grenzwerte vereinfacht nach DIN EN 206 und DIN 1045-2.
