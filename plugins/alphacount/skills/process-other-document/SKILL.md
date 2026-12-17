---
name: process-other-document
description: 'Verarbeitet ein Buchhaltungsdokument, das weder Rechnung noch Gutschrift ist (Versicherung, Vertrag, Bescheid einer Kasse oder Kammer …): Art, Institution, Richtung, Konto, Prüfbedarf. Nutzen, wenn ein solches Dokument verbucht werden soll. Schreiben und Bescheide des Finanzamts: handle_authority_letter.'
---

# Sonstiges Buchhaltungsdokument verarbeiten

## Beispiele

- Verarbeite diesen Bescheid
- Analysiere dieses sonstige Dokument

## So geht es richtig

1. Dokumentdomäne und Institution bestimmen.
2. Den Sonstiges-Graphen starten.
3. Richtung, Konto und Reviewbedarf prüfen.

## Aktionen

`account.list`, `document.get`, `document.run_other_document_workflow`

Parameter einer Aktion mit `alphacount_describe` lesen; lesen mit `alphacount_read`, schreiben mit `alphacount_act`. Was die Bücher ändert, wartet auf eine Freigabe der Person – im Chat oder in AlphaCount.

## Limits

- Zahlen, Salden und Steuerbeträge nur aus einer Aktion zitieren, nie schätzen oder selbst rechnen. Ein Kontosaldo kommt nur vom Kontoauszug oder von der Bank.
- Ein Vorschlag ist keine Buchung: erst bucht AlphaCount, wenn die Person freigibt.
- Ein nächster Schritt auf einmal. Nach zwei Fehlschlägen derselben Aktion anhalten und sagen, was fehlt – nicht weiter probieren.
- Im Start-Tarif: 20 Belege und 20 Ausgangsrechnungen im Monat, ein Bankkonto, keine Abgabe an ELSTER über AlphaCount (prüfen und herunterladen geht). Meldet eine Aktion eine Grenze (`plan.limit_*`), das sagen – keinen Umweg suchen.
- Nie nach Passwörtern, Bankschlüsseln, PINs oder Zertifikaten im Chat fragen. Die gibt die Person in AlphaCount ein.

## Ohne Karten

Zeigt der Client keine Karten (Claude Code im Terminal), bringt jede Antwort mit Karte denselben Inhalt als zweiten Textblock mit: die Ansicht als Markdown-Tabelle, Beträge auf den Cent. Diesen Text zeigen, wie er steht, und nichts nachrechnen. Einen Vorschlag als kurze Liste mit Datum, Betrag, Konto und Gegenkonto, danach die Frage, ob gebucht werden soll. Freigaben, die eine Karte bräuchte, mit dem Link aus der Antwort (`approve_url`) in AlphaCount erledigen lassen.
