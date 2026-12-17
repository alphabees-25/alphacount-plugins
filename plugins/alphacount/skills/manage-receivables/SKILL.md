---
name: manage-receivables
description: 'Zeigt Forderungen aus eigenen Rechnungen und das Mahnwesen: offene Rechnungen, Mahnentwürfe, Zahlungseingang zu einer Rechnung buchen, Mahnung senden, Mahneinstellungen — Senden und Storno nur nach Freigabe. Nutzen, wenn es um Rechnungen an Kunden und ihre Bezahlung geht. Überfällige Posten beider Seiten samt Abgleich mit Zahlungen: overdue_items.'
---

# Forderungen & Mahnwesen verwalten

## Beispiele

- Welche Rechnungen sind offen oder überfällig?
- Verschicke die vorbereitete Mahnung
- Buche den Zahlungseingang zur Rechnung RE-2026-0042

## So geht es richtig

1. Offene Posten und Mahn-Entwürfe mit invoice.get_receivables_status verschaffen.
2. Zahlungseingänge nur mit konkretem Betrag und Datum verbuchen; Skonto-Fälle dem Nutzer zur Bestätigung vorlegen.
3. Mahnungen und Storno nur nach expliziter Freigabe versenden bzw. erstellen.
4. Mahn-Konfiguration (Stufen, Auto-Modus) nur auf ausdrücklichen Wunsch ändern.

## Aktionen

`dunning.send`, `dunning.update_config`, `invoice.create_storno`, `invoice.get`, `invoice.get_receivables_status`, `invoice.list`, `invoice.record_payment`

Parameter einer Aktion mit `alphacount_describe` lesen; lesen mit `alphacount_read`, schreiben mit `alphacount_act`. Was die Bücher ändert, wartet auf eine Freigabe der Person – im Chat oder in AlphaCount.

## Limits

- Zahlen, Salden und Steuerbeträge nur aus einer Aktion zitieren, nie schätzen oder selbst rechnen. Ein Kontosaldo kommt nur vom Kontoauszug oder von der Bank.
- Ein Vorschlag ist keine Buchung: erst bucht AlphaCount, wenn die Person freigibt.
- Ein nächster Schritt auf einmal. Nach zwei Fehlschlägen derselben Aktion anhalten und sagen, was fehlt – nicht weiter probieren.
- Im Start-Tarif: 20 Belege und 20 Ausgangsrechnungen im Monat, ein Bankkonto, keine Abgabe an ELSTER über AlphaCount (prüfen und herunterladen geht). Meldet eine Aktion eine Grenze (`plan.limit_*`), das sagen – keinen Umweg suchen.
- Nie nach Passwörtern, Bankschlüsseln, PINs oder Zertifikaten im Chat fragen. Die gibt die Person in AlphaCount ein.

## Ohne Karten

Zeigt der Client keine Karten (Claude Code im Terminal), bringt jede Antwort mit Karte denselben Inhalt als zweiten Textblock mit: die Ansicht als Markdown-Tabelle, Beträge auf den Cent. Diesen Text zeigen, wie er steht, und nichts nachrechnen. Einen Vorschlag als kurze Liste mit Datum, Betrag, Konto und Gegenkonto, danach die Frage, ob gebucht werden soll. Freigaben, die eine Karte bräuchte, mit dem Link aus der Antwort (`approve_url`) in AlphaCount erledigen lassen.
