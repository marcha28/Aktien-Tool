# Aktien-Tool: Übergabe an Claude Code (Design-Überarbeitung)

## Auftrag
Das Design der App ordentlich überarbeiten: modernes, ruhiges, mobil-first Layout (genutzt wird sie überwiegend auf dem Handy, Hochformat). Funktion und Logik bleiben unverändert.

## Harte Regeln
- Keine Änderung an der Analyse-Logik: `levels()`, `scenarios()`, `backtest()`, `buildPrompt()`, Kurz-Prompt (`KP_HEAD`/`kurzPrompt()`), Kostenmodell (Hürde % = 200/Paket + 0,1; Backtest-Kosten 0,4 %).
- Keine Änderung an Supabase-Schema, RLS, Edge Functions und Cron-Jobs. Nur das Frontend (`index.html`) ändern.
- Keine Texte entfernen, die Risiko und Kosten erklären (z. B. "Keine Anlageberatung", Hinweise zu Basisrate, Gebühren, Spread). Formulierungen dürfen straffer werden.
- Bleibt eine statische Single-Page-App (vanilla JS, eine `index.html`), keine Build-Tools, keine neuen Frameworks. Externe Bibliotheken nur wie bisher (LightweightCharts).
- Deutsch in der Oberfläche. Natürlicher Ton, nicht werblich.

## Technik
- Hosting: Netlify (https://aktien-tool-marc.netlify.app), Deploy automatisch bei Push auf `main`.
- Backend: Supabase (Auth, Postgres mit RLS, Edge Functions). Client: `sb`, Session: `session`.
- Routing per Hash (`#/stock/<TICKER>` usw.), Views: `viewStock(t)`, `viewSignals()`, `viewCal()`, Watchlist, Kurz-Tab, Status, Notizen.
- Hilfsfunktionen: `$`, `esc`, `f` (Zahl), `pc` (Prozent mit Farbe), `go()`.

## Design-Ziele
1. Einheitliches Designsystem: CSS-Variablen für Farben, Abstände, Radien, Typografie; Dark Mode ist Standard (Charts sind dunkel: #0f1115).
2. Klare Hierarchie auf der Aktienseite: Kurs und Urteil oben, danach Szenarien, Alarm, Marktumfeld, Details einklappbar (Zeitfenster, Earnings, News).
3. Tabellen auf dem Handy lesbar (horizontal scrollbar oder Karten-Layout), große Tipp-Flächen (mind. 44 px), Buttons konsistent (primär/sekundär/klein).
4. Farbcodes konsistent: Grün = positiv, Rot = negativ, Gelb = Favorit/Warnung; nicht nur über Farbe unterscheiden.
5. Statuschips für Alarme und Signale (aktiv, Vorwarnung, erreicht, bestätigt, Fehlausbruch).
6. Untere Tab-Navigation für Mobil, ruhige Leerzustände, Ladezustände statt "Lade…".

## Vorgehen
- Erst Screenshots der aktuellen Seiten (Watchlist, Aktienseite, Signale, Kurz, Kalender) machen, dann ein Konzept in wenigen Sätzen vorschlagen, dann umsetzen.
- Nach jedem größeren Schritt: Syntax prüfen (`<script>`-Inhalt mit `node --check`), Funktionen durchklicken (Login, Watchlist, Aktie öffnen, Alarm anlegen, Prompt kopieren).
- Kleine, getrennte Commits; Push auf `main` erst nach Rücksprache mit Marc.

## Stand der letzten Änderungen
- Swing-Analyse: Chartlevel-Stop, CRV-Hürde 1,3/2,0, Punktesystem, `AUSLÖSER:`-Zeile.
- Neu: Auslöser-Alarme (Tabelle `trigger_alerts`, Edge Function `trigger`, UI `renderAlerts`/`alertsOverview`).
- Eigener Backtest (124 Werte, 5 Jahre): Ausbruchs-Setups liegen nach Kosten bei etwa −0,2 % pro Trade, Filter und Punktzahl zeigen keinen verlässlichen Vorteil. Die Oberfläche soll das nicht schönfärben (keine Erfolgswahrscheinlichkeiten anzeigen).
