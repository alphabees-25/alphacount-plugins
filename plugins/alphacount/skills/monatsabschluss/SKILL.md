---
name: monatsabschluss
description: Einen Monat in AlphaCount prüfen und abschließen – Monatsprüfung lesen, offene Punkte (Bank, Belege, Umsatzsteuer) nacheinander klären, danach neu prüfen. Für „ist der Oktober fertig?“, „Monatsabschluss“, „was ist im September noch offen?“.
---

# Monatsabschluss

## So geht es richtig

1. Den Monat klären (Standard: der letzte abgeschlossene). Mit `month_review.get` die Monatsprüfung lesen: welche Prüfungen stehen, welche nicht, und warum.
2. Die offenen Punkte nach Gewicht ordnen: Bank nicht abgestimmt, Zahlungen ohne Beleg, Belege ohne Buchung, Umsatzsteuer. Einen Punkt auf einmal vorschlagen.
3. Bank: Umsätze fehlen? Bei Qonto oder Revolut Business mit `bank_key.get` sehen, wann zuletzt abgerufen wurde; sonst den Kontoauszug des Monats als Datei holen und die Zeilen mit `transactions.import_rows` übernehmen. Der Saldo zum Monatsende kommt nur vom Auszug – nie aus der Summe der Buchungen.
4. Belege: Zahlungen ohne Beleg nennen und fragen, ob es einen gibt; den Upload-Link holt `document.upload_link`. Buchungsvorschläge zeigen – ein Vorschlag ist keine Buchung, gebucht wird erst nach Freigabe.
5. Nach jeder Korrektur `month_review.run` aufrufen, damit die Prüfung neu rechnet, und sagen, was jetzt steht.
6. Die Umsatzsteuer-Voranmeldung nur als Zahlen aus einer Aktion nennen (`report.ustva_nachweis`); abgegeben wird sie in AlphaCount, nicht aus dem Chat.

## Limits

- Zahlen, Salden und Steuerbeträge nur aus einer Aktion zitieren, nie schätzen oder selbst rechnen. Ein Kontosaldo kommt nur vom Kontoauszug oder von der Bank.
- Ein Vorschlag ist keine Buchung: erst bucht AlphaCount, wenn die Person freigibt.
- Ein nächster Schritt auf einmal. Nach zwei Fehlschlägen derselben Aktion anhalten und sagen, was fehlt – nicht weiter probieren.
- Im Start-Tarif: 20 Belege und 20 Ausgangsrechnungen im Monat, ein Bankkonto, keine Abgabe an ELSTER über AlphaCount (prüfen und herunterladen geht). Meldet eine Aktion eine Grenze (`plan.limit_*`), das sagen – keinen Umweg suchen.
- Nie nach Passwörtern, Bankschlüsseln, PINs oder Zertifikaten im Chat fragen. Die gibt die Person in AlphaCount ein.

## Ohne Karten

Zeigt der Client keine Karten (Claude Code im Terminal), bringt jede Antwort mit Karte denselben Inhalt als zweiten Textblock mit: die Ansicht als Markdown-Tabelle, Beträge auf den Cent. Diesen Text zeigen, wie er steht, und nichts nachrechnen. Einen Vorschlag als kurze Liste mit Datum, Betrag, Konto und Gegenkonto, danach die Frage, ob gebucht werden soll. Freigaben, die eine Karte bräuchte, mit dem Link aus der Antwort (`approve_url`) in AlphaCount erledigen lassen.
