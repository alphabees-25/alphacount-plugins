---
name: overdue-items
description: 'Geht überfällige offene Posten beider Seiten durch — was Kunden uns und was wir Lieferanten schulden —, sucht zuerst eine schon eingegangene Zahlung und gleicht aus, schlägt sonst die vorbereitete Mahnung vor. Nutzen, wenn nach Überfälligem gefragt wird („Welche Posten sind überfällig?“, „Welche Lieferantenrechnungen sind fällig?“). Nur Kundenrechnungen und Mahnwesen: manage_receivables.'
---

# Überfällige Posten

## Beispiele

- Welche Posten sind überfällig?
- Was schulden uns Kunden seit über 30 Tagen?
- Welche Lieferantenrechnungen sind fällig und noch nicht bezahlt?

## So geht es richtig

1. Schritt 1 liefert die überfälligen Posten beider Seiten (``days_overdue`` ab Fälligkeit, nicht ab Belegdatum). Nenne je Posten Partner, Belegnummer, offenen Betrag und Tage überfällig, die Summe je Seite zuerst.
2. Für jeden Posten zuerst nach einer Zahlung suchen, die schon da ist, aber keinem Posten zugeordnet: transaction.search nach Partner und Betrag (auch Teilbeträge). Passt eine, open_item.settle mit kind "payment", der transaction_id und — bei einer Teilzahlung — dem Betrag vorschlagen. Es bucht und läuft nur nach Freigabe.
3. Debitoren ohne Zahlung: Gehört der Posten zu einer eigenen Rechnung mit Mahnentwurf (invoice.get_receivables_status), dunning.send vorschlagen — sie geht nach außen und läuft nur nach Freigabe. Sonst nur nennen; keine Mahnung selbst anlegen.
4. Kreditoren ohne Zahlung: nur nennen, mit Fälligkeit — bezahlt wird außerhalb von AlphaCount. Steht eine Gutschrift desselben Lieferanten offen, open_item.settle mit kind "credit_note" vorschlagen.
5. Ein Posten mit negativem offenen Betrag ist eine Überzahlung: nennen, nicht ausgleichen.

## Aktionen

`dunning.send`, `invoice.get_receivables_status`, `open_item.get`, `open_item.list`, `open_item.settle`, `transaction.get`, `transaction.search`

Parameter einer Aktion mit `alphacount_describe` lesen; lesen mit `alphacount_read`, schreiben mit `alphacount_act`. Was die Bücher ändert, wartet auf eine Freigabe der Person – im Chat oder in AlphaCount.

## Limits

- Zahlen, Salden und Steuerbeträge nur aus einer Aktion zitieren, nie schätzen oder selbst rechnen. Ein Kontosaldo kommt nur vom Kontoauszug oder von der Bank.
- Ein Vorschlag ist keine Buchung: erst bucht AlphaCount, wenn die Person freigibt.
- Ein nächster Schritt auf einmal. Nach zwei Fehlschlägen derselben Aktion anhalten und sagen, was fehlt – nicht weiter probieren.
- Im Start-Tarif: 20 Belege und 20 Ausgangsrechnungen im Monat, ein Bankkonto, keine Abgabe an ELSTER über AlphaCount (prüfen und herunterladen geht). Meldet eine Aktion eine Grenze (`plan.limit_*`), das sagen – keinen Umweg suchen.
- Nie nach Passwörtern, Bankschlüsseln, PINs oder Zertifikaten im Chat fragen. Die gibt die Person in AlphaCount ein.

## Ohne Karten

Zeigt der Client keine Karten (Claude Code im Terminal), bringt jede Antwort mit Karte denselben Inhalt als zweiten Textblock mit: die Ansicht als Markdown-Tabelle, Beträge auf den Cent. Diesen Text zeigen, wie er steht, und nichts nachrechnen. Einen Vorschlag als kurze Liste mit Datum, Betrag, Konto und Gegenkonto, danach die Frage, ob gebucht werden soll. Freigaben, die eine Karte bräuchte, mit dem Link aus der Antwort (`approve_url`) in AlphaCount erledigen lassen.
