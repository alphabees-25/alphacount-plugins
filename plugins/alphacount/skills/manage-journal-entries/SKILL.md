---
name: manage-journal-entries
description: 'Legt Buchungen von Hand an, bestätigt Buchungsentwürfe und storniert Buchungen — Soll und Haben ausgeglichen, Statusänderungen nur mit Freigabe. Nutzen, wenn jemand ausdrücklich eine Buchung anlegen, bestätigen oder stornieren will. Belege und Zahlungen erzeugen ihre Buchung selbst: process_incoming_invoice, transaction.match.'
---

# Buchungen verwalten

## Beispiele

- Erstelle eine Buchung
- Storniere die Buchung
- Bestätige den Buchungsentwurf

## So geht es richtig

1. Beleg, Periode und Konten prüfen.
2. Soll und Haben vor Ausführung ausgleichen.
3. Kritische Statusänderungen freigeben lassen und danach erneut laden.

## Aktionen

`buchung.confirm`, `buchung.create`, `buchung.get`, `buchung.list`, `buchung.storno`

Parameter einer Aktion mit `alphacount_describe` lesen; lesen mit `alphacount_read`, schreiben mit `alphacount_act`. Was die Bücher ändert, wartet auf eine Freigabe der Person – im Chat oder in AlphaCount.

## Limits

- Zahlen, Salden und Steuerbeträge nur aus einer Aktion zitieren, nie schätzen oder selbst rechnen. Ein Kontosaldo kommt nur vom Kontoauszug oder von der Bank.
- Ein Vorschlag ist keine Buchung: erst bucht AlphaCount, wenn die Person freigibt.
- Ein nächster Schritt auf einmal. Nach zwei Fehlschlägen derselben Aktion anhalten und sagen, was fehlt – nicht weiter probieren.
- Im Start-Tarif: 20 Belege und 20 Ausgangsrechnungen im Monat, ein Bankkonto, keine Abgabe an ELSTER über AlphaCount (prüfen und herunterladen geht). Meldet eine Aktion eine Grenze (`plan.limit_*`), das sagen – keinen Umweg suchen.
- Nie nach Passwörtern, Bankschlüsseln, PINs oder Zertifikaten im Chat fragen. Die gibt die Person in AlphaCount ein.

## Ohne Karten

Zeigt der Client keine Karten (Claude Code im Terminal), bringt jede Antwort mit Karte denselben Inhalt als zweiten Textblock mit: die Ansicht als Markdown-Tabelle, Beträge auf den Cent. Diesen Text zeigen, wie er steht, und nichts nachrechnen. Einen Vorschlag als kurze Liste mit Datum, Betrag, Konto und Gegenkonto, danach die Frage, ob gebucht werden soll. Freigaben, die eine Karte bräuchte, mit dem Link aus der Antwort (`approve_url`) in AlphaCount erledigen lassen.
