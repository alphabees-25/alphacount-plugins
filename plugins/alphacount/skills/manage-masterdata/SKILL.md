---
name: manage-masterdata
description: 'Legt Lieferanten, Kunden und Produkte an, ändert und löscht sie — mit Dublettensuche und Steuerstatus (Land, Unternehmen oder privat, USt-IdNr., Kleinunternehmer). Nutzen, wenn jemand Stammdaten pflegen will („Lege einen Lieferanten an“, „Ändere den Kunden“). Die Daten der eigenen Firma: setup_account.'
---

# Stammdaten verwalten

## Beispiele

- Lege einen Lieferanten an
- Ändere den Kunden
- Pflege das Produkt

## So geht es richtig

1. Vor Neuanlage nach Dubletten suchen; gibt es den Partner schon, ihn ergänzen statt neu anlegen.
2. Änderung als strukturierte Felder vorbereiten.
3. Beim Anlegen den Steuerstatus mit klären (Land, Unternehmen/Privatperson, USt-IdNr., Kleinunternehmer, Ware oder Leistung, „gilt ab“): was Nachricht, Signatur oder Register nennt, übernehmen ohne Rückfrage (customer.set_tax_status / supplier.set_tax_status); was fehlt und die Steuer entscheidet (Land, Unternehmen oder Privatperson im Ausland, Ware oder Leistung aus dem Ausland), per Rückfrage an die Person fragen. Die Behandlung danach aus dem Steuerstatus nennen, nie selbst ableiten.
4. Destruktive Änderungen immer freigeben lassen.

## Aktionen

`customer.check_vat_id`, `customer.create`, `customer.delete`, `customer.get_history`, `customer.get_tax_status`, `customer.search`, `customer.set_tax_status`, `customer.update`, `product.create`, `product.delete`, `product.get_history`, `product.search`, `product.update`, `supplier.create`, `supplier.delete`, `supplier.delete_item`, `supplier.get_history`, `supplier.get_tax_status`, `supplier.list_items`, `supplier.save_item`, `supplier.search`, `supplier.set_tax_status`, `supplier.update`

Parameter einer Aktion mit `alphacount_describe` lesen; lesen mit `alphacount_read`, schreiben mit `alphacount_act`. Was die Bücher ändert, wartet auf eine Freigabe der Person – im Chat oder in AlphaCount.

## Limits

- Zahlen, Salden und Steuerbeträge nur aus einer Aktion zitieren, nie schätzen oder selbst rechnen. Ein Kontosaldo kommt nur vom Kontoauszug oder von der Bank.
- Ein Vorschlag ist keine Buchung: erst bucht AlphaCount, wenn die Person freigibt.
- Ein nächster Schritt auf einmal. Nach zwei Fehlschlägen derselben Aktion anhalten und sagen, was fehlt – nicht weiter probieren.
- Im Start-Tarif: 20 Belege und 20 Ausgangsrechnungen im Monat, ein Bankkonto, keine Abgabe an ELSTER über AlphaCount (prüfen und herunterladen geht). Meldet eine Aktion eine Grenze (`plan.limit_*`), das sagen – keinen Umweg suchen.
- Nie nach Passwörtern, Bankschlüsseln, PINs oder Zertifikaten im Chat fragen. Die gibt die Person in AlphaCount ein.

## Ohne Karten

Zeigt der Client keine Karten (Claude Code im Terminal), bringt jede Antwort mit Karte denselben Inhalt als zweiten Textblock mit: die Ansicht als Markdown-Tabelle, Beträge auf den Cent. Diesen Text zeigen, wie er steht, und nichts nachrechnen. Einen Vorschlag als kurze Liste mit Datum, Betrag, Konto und Gegenkonto, danach die Frage, ob gebucht werden soll. Freigaben, die eine Karte bräuchte, mit dem Link aus der Antwort (`approve_url`) in AlphaCount erledigen lassen.
