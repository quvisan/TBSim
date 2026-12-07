# TBSim – Lernsimulator Transportbeton-Mischwerk

Interaktive Lernsimulation eines Transportbeton-Mischwerks im Browser, zugeschnitten auf die IHK-Abschlussprüfung „Verfahrensmechaniker/-in in der Steine- und Erdenindustrie, Fachrichtung Transportbeton“. Läuft als einzelne HTML-Datei ohne Installation, auch auf Tablets.

## Prüfungstraining (Reiter „Prüfung“)

Aufbau nach § 8 der Ausbildungsverordnung von 2004 (SEIVerfMAusbV):

- **Kenntnisprüfung (schriftlich, mit Zeitvorgabe):** Technologie (120 min, zählt doppelt), Arbeitsplanung (90 min), Technische Mathematik (90 min, Zahlenwerte bei jedem Start neu), Wirtschafts- und Sozialkunde (60 min)
- **Fertigkeitsprüfung (praktisch):** Prüfungsstück „Steuerungsablauf Mischanlage“ (40 %) und vier Arbeitsproben (60 %)
  - AP 1 Anlage einstellen und in Betrieb nehmen: Auftrag im Handbetrieb im Simulator
  - AP 2 Fehlersuche: Störungen zeigen nur Symptome, jede Fehldiagnose kostet Punkte
  - AP 3 Probenahme, Frischbetonprüfung und Dokumentation
  - AP 4 Instandsetzen: Mischschaufeln sicher tauschen
- Auswertung mit IHK-Punkteschlüssel, Gewichtung und Bestehensregel; Ergebnisse bleiben im Browser gespeichert
- Eigene Übungsaufgaben, keine Original-Prüfungsaufgaben der IHK oder PAL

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

**Lernbereich**
- 5 Übungen (Zuschauen, Handbetrieb, Regen und Brücken, Großauftrag, Winterbetrieb), Erklärungen und Wissenscheck
- Werkszeit in Berliner Zeit (MEZ/MESZ)

## Starten

`index.html` im Browser öffnen. Es wird nichts installiert.

Über GitHub Pages veröffentlichen: Repository → Settings → Pages → Source „Deploy from a branch“, Branch `main`, Ordner `/ (root)`.

## Hinweis

Unabhängige Lernsimulation, keine Original-Software eines Herstellers. Rezepturen, Kunden und Aufträge sind erfunden; Grenzwerte vereinfacht nach DIN EN 206 und DIN 1045-2.
