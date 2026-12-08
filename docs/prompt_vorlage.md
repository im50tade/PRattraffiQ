# Prompt-Vorlage für Programmieraufgaben

Vorlage kopieren, eckige Klammern ausfüllen, nicht passende Abschnitte streichen. Kurze Stichpunkte reichen.

```markdown
# Aufgabe: [Kurzer Titel, z. B. „Selbst gehostete Stadtkarte für den P+R Flächenfinder“]

## 1. Ziel
- Was soll entstehen: [ein Satz]
- Für wen: [z. B. Verkehrsplanerinnen bei traffiQ, ohne Programmierkenntnisse]
- Welches Problem löst es: [ein bis zwei Sätze]

## 2. Ausgangslage
- Projekt / Repository: [Name, Zweig]
- Was es schon gibt: [Module, Dateien, Daten, die genutzt werden sollen]
- Was nicht verändert werden darf: [z. B. „bestehende Tests und Module nur erweitern, nicht umbauen“]

## 3. Anforderungen
[Nummerierte Abschnitte mit konkreten Punkten. Werte immer konkret angeben.]
1. [Funktion A: …]
2. [Funktion B: …]
3. [Darstellung: Farben, Schrift, Layout – oder Verweis auf Vorgaben-Datei]

## 4. Rahmen und Technik
- Sprache / Bibliotheken: [z. B. Python, FastAPI; oder „frei wählbar, aber ohne Installation nutzbar“]
- Daten: [echte Daten, Testdaten, Quellen; Kennzeichnung von Testdaten]
- Betrieb: [lokal, Browser, offline, Firmenrechner ohne Installationsrechte …]
- Sprache der Oberfläche und Kommentare: [Deutsch]

## 5. Qualität
- Tests: [z. B. „alle neuen Funktionen mit Tests absichern“]
- Barrierefreiheit: [z. B. WCAG AA, Tastaturbedienung, Farbe nie allein]
- Leistung: [z. B. „Startbild unter 3 Sekunden“]
- Datenschutz / Sicherheit: [z. B. „keine personenbezogenen Daten“]

## 6. Abnahme – woran erkenne ich, dass es fertig ist?
- [ ] [prüfbares Kriterium 1, z. B. „Straßennamen am Hauptbahnhof bei Zoom 14 lesbar“]
- [ ] [prüfbares Kriterium 2]
- [ ] [prüfbares Kriterium 3]

## 7. Entscheidungen
- Darf selbst entscheiden: [z. B. Aufbau des Codes, Bibliotheksversionen]
- Bitte vorher fragen: [z. B. Kosten, externe Dienste, rechtliche Fragen, Arbeitgeberbezug]
- Bei Unklarheiten: [„sinnvolle Annahme treffen und am Ende auflisten“ oder „nachfragen“]

## 8. Ergebnis
- Ablage: [z. B. „committen und auf Zweig X pushen“, „HTML-Datei zum Ansehen“]
- Am Ende kurze Zusammenfassung: geänderte Dateien, Abnahme-Ergebnis, offene Punkte, getroffene Annahmen.
```

## Tipps zum Ausfüllen

- **Abschnitt 6 ist der wichtigste.** Je genauer die Abnahmekriterien, desto weniger Rückfragen und Nacharbeit.
- **Konkrete Werte statt Adjektive:** „unter 3 Sekunden“ statt „schnell“, ein Verweis auf die Theme-Datei statt „dunkelblau“.
- **Lange Aufgaben aufteilen:** Lieber zwei Prompts nacheinander als einen riesigen. Das Ergebnis des ersten lässt sich prüfen, bevor der zweite kommt.
- **Was gleich bleibt, in eine Datei:** Farben, Logo und Regeln wie „keine personenbezogenen Daten“ gehören in eine
  Vorgaben-Datei im Projekt, auf die jeder Prompt verweist – so wie `config/traffiq_theme.yaml` in diesem Projekt.
- **Rollen nur als Perspektive:** „Prüfe wie ein Sicherheitsprüfer“ oder „erkläre es für eine Verkehrsplanerin“
  lenkt den Blick; „du bist der beste Informatiker der Welt“ verbessert das Ergebnis kaum.
