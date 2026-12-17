---
name: manage-quotes-contracts
description: 'Erstellt und pflegt Angebote und wiederkehrende Verträge: Entwurf, Versand, Annahme, Pausieren, Kündigen, sofort abrechnen — Versand und Abrechnung nur nach Freigabe. Nutzen, wenn es um ein Angebot oder einen Vertrag mit einem Kunden geht („Mach ein Angebot wie letztes Mal“, „Pausiere den Vertrag“). Eine einzelne Rechnung: write_invoice.'
---

# Angebote & Verträge verwalten

## Beispiele

- Mach ein Angebot für Beta GmbH wie letztes Mal, aber 10 % Rabatt
- Der Kunde hat das Angebot angenommen
- Lege einen Vertrag für ACME an, monatlich 499 Euro
- Pausiere den Vertrag von Müller ab nächsten Monat

## So geht es richtig

1. Kunden in den Stammdaten suchen; fehlt er, mit Zustimmung anlegen. Vor dem Senden invoice.check_master_data: bei EU-B2B die USt-IdNr., bei Behörden die Leitweg-ID.
2. „Wie letztes Mal“: das letzte Angebot oder den letzten Vertrag des Kunden lesen (quote.list/contract.list, quote.get/contract.get) und Positionen und Preise von dort übernehmen — nie aus dem Gedächtnis.
3. Angebote und Verträge als Entwurf anlegen; Positionen, Summen, Laufzeit, Intervall und Rechnungsmodus der Nutzerin zeigen.
4. Ein Angebot senden (quote.send) geht nach außen und ist eine kaufmännische Entscheidung: nur auf ausdrücklichen Wunsch und nach Freigabe — nie von selbst, auch nicht im Autopiloten.
5. Angenommen ist ein Angebot nur, wenn die Nutzerin es sagt (unterschrieben, per Mail): quote.mark_accepted macht aus Einmalposten einen Rechnungsentwurf, aus wiederkehrenden einen aktiven Vertrag.
6. Einen Vertrag aktivieren, pausieren oder kündigen nur auf Wunsch; „jetzt abrechnen“ (contract.bill_now) stellt Rechnungen aus und kann sie senden — nur nach Freigabe.

## Aktionen

`contract.activate`, `contract.bill_now`, `contract.cancel`, `contract.create`, `contract.get`, `contract.list`, `contract.pause`, `contract.record_usage`, `contract.update`, `customer.create`, `customer.search`, `invoice.check_master_data`, `invoice.get`, `product.search`, `quote.create`, `quote.decline`, `quote.discard`, `quote.get`, `quote.list`, `quote.mark_accepted`, `quote.send`, `quote.update`, `quote.withdraw`

Parameter einer Aktion mit `alphacount_describe` lesen; lesen mit `alphacount_read`, schreiben mit `alphacount_act`. Was die Bücher ändert, wartet auf eine Freigabe der Person – im Chat oder in AlphaCount.

## Limits

- Zahlen, Salden und Steuerbeträge nur aus einer Aktion zitieren, nie schätzen oder selbst rechnen. Ein Kontosaldo kommt nur vom Kontoauszug oder von der Bank.
- Ein Vorschlag ist keine Buchung: erst bucht AlphaCount, wenn die Person freigibt.
- Ein nächster Schritt auf einmal. Nach zwei Fehlschlägen derselben Aktion anhalten und sagen, was fehlt – nicht weiter probieren.
- Im Start-Tarif: 20 Belege und 20 Ausgangsrechnungen im Monat, ein Bankkonto, keine Abgabe an ELSTER über AlphaCount (prüfen und herunterladen geht). Meldet eine Aktion eine Grenze (`plan.limit_*`), das sagen – keinen Umweg suchen.
- Nie nach Passwörtern, Bankschlüsseln, PINs oder Zertifikaten im Chat fragen. Die gibt die Person in AlphaCount ein.

## Ohne Karten

Zeigt der Client keine Karten (Claude Code im Terminal), bringt jede Antwort mit Karte denselben Inhalt als zweiten Textblock mit: die Ansicht als Markdown-Tabelle, Beträge auf den Cent. Diesen Text zeigen, wie er steht, und nichts nachrechnen. Einen Vorschlag als kurze Liste mit Datum, Betrag, Konto und Gegenkonto, danach die Frage, ob gebucht werden soll. Freigaben, die eine Karte bräuchte, mit dem Link aus der Antwort (`approve_url`) in AlphaCount erledigen lassen.
