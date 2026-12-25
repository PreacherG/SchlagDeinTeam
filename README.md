# Schlag dein Team – Live-Wertung (Winter-Edition)

Eine kleine Web-App für den Sportunterricht: vier Teams, zehn Spiele, Punkte = Platzfaktor (4 · 3 · 2 · 1) × Spielnummer.
Platzierungen anklicken – Rangliste, Punkteverlauf und Beamer-Ansicht aktualisieren sich sofort.

## Benutzen

- **Online:** Nach der Aktivierung von GitHub Pages (siehe unten) unter `https://<dein-benutzername>.github.io/<repo-name>/`
- **Offline:** Die Datei `index.html` herunterladen und per Doppelklick im Browser öffnen. Es wird keine Installation und kein Internet benötigt.

## Funktionen

- Ergebnisse pro Spiel per Klick eintragen, Gleichstände werden nach der Regel 1 – 2 – 2 – 4 gewertet
- Rangliste mit Hinweis, wer noch gewinnen kann
- Punkteverlauf als Koordinatensystem
- Beamer-Ansicht im Vollbild
- Mehrere Turniere (z. B. pro Klasse), Teamnamen änderbar
- Sicherung als Text kopieren und wieder laden

## Datenschutz & Speicherung

Die App lädt keine externen Ressourcen und sendet keine Daten an einen Server.
Alle Eingaben werden nur im **Browser dieses Geräts** gespeichert (`localStorage`).
Wer die Ergebnisse auf einem anderen Gerät braucht, nutzt unter „Einstellungen, Sicherung & Löschen“ die Funktion **Sicherung kopieren / laden**.
Tipp: Auf dem Rechner, an dem du die Ergebnisse einträgst, auch den Beamer anschließen – dann braucht es keinen Datenabgleich.

## Auf GitHub Pages veröffentlichen

1. Neues Repository auf GitHub anlegen (z. B. `schlag-dein-team`) und `index.html` + `README.md` hochladen.
2. Im Repository: **Settings → Pages → Build and deployment → Source: „Deploy from a branch“**.
3. Branch `main` und Ordner `/ (root)` wählen, speichern.
4. Nach ca. 1–2 Minuten ist die Seite unter der oben genannten Adresse erreichbar.

## Hinweis zu Schülerdaten

Gib in der App keine vollständigen Namen von Schüler*innen ein, wenn das Repository öffentlich ist – Teamnamen und Spielnamen reichen. Die Daten liegen zwar nur lokal im Browser, die Seite selbst ist bei GitHub Pages aber öffentlich erreichbar.
