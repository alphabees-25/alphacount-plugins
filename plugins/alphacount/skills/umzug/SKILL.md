---
name: umzug
description: Umzug aus einer anderen Buchhaltung (DATEV, Lexware, sevdesk, WISO) nach AlphaCount – Export hochladen, Inhalt prüfen, Buchungen übernehmen. Für „ich komme von DATEV“, „alte Buchungen übernehmen“, „Umzug aus Lexware“.
---

# Umzug nach AlphaCount

AlphaCount liest die alte Buchhaltung einmal aus einer Datei; zurück geschrieben wird nichts, eine Verbindung zum alten Programm gibt es nicht.

## So geht es richtig

1. Fragen, woher die Person kommt, und sagen, welchen Export es braucht: ein DATEV-Export (Buchungsstapel, Stammdaten, Belege) – den können DATEV, Lexware, sevdesk und WISO schreiben. Hochgeladen wird er in AlphaCount unter Umzug; ein ZIP nicht durch den Chat schicken.
2. Mit `migration.get` lesen, was der Export enthält: Zeitraum, Zahl der Buchungen, Konten, Kunden, Lieferanten, Belege, und was nicht gelesen werden konnte. Das zusammenfassen – mit den Zahlen aus der Antwort, nicht geschätzt.
3. Passt etwas nicht (falscher Zeitraum, falscher Kontenrahmen, fehlende Belege): anhalten und sagen, was die Person im alten Programm anders exportieren soll.
4. Passt es: vorschlagen, die Buchungen mit `migration.import_bookings` zu übernehmen. Das ändert die Bücher und wartet auf Freigabe – vorher sagen, wie viele Buchungen in welchen Zeitraum gehen.
5. Danach `migration.get` neu lesen und sagen, was übernommen ist. War es der falsche Export, kann er mit `migration.discard` wieder entfernt werden (Freigabe).

## Limits

- Zahlen, Salden und Steuerbeträge nur aus einer Aktion zitieren, nie schätzen oder selbst rechnen. Ein Kontosaldo kommt nur vom Kontoauszug oder von der Bank.
- Ein Vorschlag ist keine Buchung: erst bucht AlphaCount, wenn die Person freigibt.
- Ein nächster Schritt auf einmal. Nach zwei Fehlschlägen derselben Aktion anhalten und sagen, was fehlt – nicht weiter probieren.
- Im Start-Tarif: 20 Belege und 20 Ausgangsrechnungen im Monat, ein Bankkonto, keine Abgabe an ELSTER über AlphaCount (prüfen und herunterladen geht). Meldet eine Aktion eine Grenze (`plan.limit_*`), das sagen – keinen Umweg suchen.
- Nie nach Passwörtern, Bankschlüsseln, PINs oder Zertifikaten im Chat fragen. Die gibt die Person in AlphaCount ein.

## Ohne Karten

Zeigt der Client keine Karten (Claude Code im Terminal), bringt jede Antwort mit Karte denselben Inhalt als zweiten Textblock mit: die Ansicht als Markdown-Tabelle, Beträge auf den Cent. Diesen Text zeigen, wie er steht, und nichts nachrechnen. Einen Vorschlag als kurze Liste mit Datum, Betrag, Konto und Gegenkonto, danach die Frage, ob gebucht werden soll. Freigaben, die eine Karte bräuchte, mit dem Link aus der Antwort (`approve_url`) in AlphaCount erledigen lassen.
