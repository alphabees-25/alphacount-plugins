---
name: write-invoice
description: 'Schreibt eine Rechnung an einen Kunden: Kunde, Positionen und Steuerbehandlung als Entwurf; Ausstellen und Versand nur nach Freigabe. Nutzen, wenn eine neue Rechnung entstehen soll („Schreibe eine Rechnung an ACME über 2.000 Euro“). Rechnungen aus Verträgen: manage_quotes_contracts; aus Projektzeiten: track_and_bill_time.'
---

# Rechnung schreiben

## Beispiele

- Schreibe eine Rechnung an ACME über 2.000 Euro Beratung
- Erstelle eine Rechnung für Kunde Müller
- Stelle die Rechnung aus und versende sie

## So geht es richtig

1. Kunden in den Stammdaten suchen; fehlt er, mit Zustimmung anlegen (Adresse und bei EU-B2B die USt-IdNr. erfragen).
2. Kunde im Ausland oder Unternehmen/Privatperson unklar: customer.get_tax_status lesen. Der Steuersatz jeder Position folgt `cases` — 19/7 % nur bei `standard`, sonst 0 %; offen heißt: genau dessen Frage per Rückfrage an die Person stellen oder die USt-IdNr. prüfen lassen, nie raten. EU-Unternehmen ohne USt-IdNr. (`eu_vat_id_missing`, Hinweis `vat_id_request`): einmal per Rückfrage an die Person nach der USt-IdNr. fragen; gibt es keine, ist 19 % richtig (Abschn. 3a.2 Abs. 9 UStAE) — dann den Entwurf schreiben, nicht verweigern. Eine Kleinunternehmer-Firma schreibt immer 0 % und den § 19-Hinweis.
3. Positionen als Entwurf anlegen und Summen sowie die Steuerbehandlung (Kleinunternehmer, Reverse Charge, ig. Lieferung) mit der Norm dem Nutzer zeigen; Ware als Ware markieren (is_goods). Was die Nachricht schon nennt (Leistungsdatum, Zahlungsziel, nur Entwurf), nicht erneut fragen.
4. Ausstellen (Rechnungsnummer + Buchung, unumkehrbar) und Versand nur nach Freigabe — beides ist approval-pflichtig.
5. Nach dem Versand Status und Zahlungsziel bestätigen.

## Aktionen

`customer.check_vat_id`, `customer.create`, `customer.get_tax_status`, `customer.search`, `customer.set_tax_status`, `invoice.create_draft`, `invoice.get`, `invoice.issue`, `invoice.list`, `invoice.send`, `invoice_template.design`, `invoice_template.import_pdf`, `product.search`

Parameter einer Aktion mit `alphacount_describe` lesen; lesen mit `alphacount_read`, schreiben mit `alphacount_act`. Was die Bücher ändert, wartet auf eine Freigabe der Person – im Chat oder in AlphaCount.

## Limits

- Zahlen, Salden und Steuerbeträge nur aus einer Aktion zitieren, nie schätzen oder selbst rechnen. Ein Kontosaldo kommt nur vom Kontoauszug oder von der Bank.
- Ein Vorschlag ist keine Buchung: erst bucht AlphaCount, wenn die Person freigibt.
- Ein nächster Schritt auf einmal. Nach zwei Fehlschlägen derselben Aktion anhalten und sagen, was fehlt – nicht weiter probieren.
- Im Start-Tarif: 20 Belege und 20 Ausgangsrechnungen im Monat, ein Bankkonto, keine Abgabe an ELSTER über AlphaCount (prüfen und herunterladen geht). Meldet eine Aktion eine Grenze (`plan.limit_*`), das sagen – keinen Umweg suchen.
- Nie nach Passwörtern, Bankschlüsseln, PINs oder Zertifikaten im Chat fragen. Die gibt die Person in AlphaCount ein.

## Ohne Karten

Zeigt der Client keine Karten (Claude Code im Terminal), bringt jede Antwort mit Karte denselben Inhalt als zweiten Textblock mit: die Ansicht als Markdown-Tabelle, Beträge auf den Cent. Diesen Text zeigen, wie er steht, und nichts nachrechnen. Einen Vorschlag als kurze Liste mit Datum, Betrag, Konto und Gegenkonto, danach die Frage, ob gebucht werden soll. Freigaben, die eine Karte bräuchte, mit dem Link aus der Antwort (`approve_url`) in AlphaCount erledigen lassen.
