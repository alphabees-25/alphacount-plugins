---
name: mahnen
description: Offene und überfällige Rechnungen in AlphaCount durchgehen und Mahnungen vorbereiten – Forderungen lesen, Mahnstufe prüfen, Mahnung nach Freigabe senden. Für „wer hat noch nicht bezahlt?“, „Mahnungen schicken“, „überfällige Rechnungen“.
---

# Mahnen

## So geht es richtig

1. Mit `invoice.get_receivables_status` die offenen und überfälligen Rechnungen und die vorbereiteten Mahnungen lesen. Als kurze Liste zeigen: Kunde, Rechnungsnummer, Betrag, Tage überfällig – Beträge wie geliefert.
2. Vor einer Mahnung prüfen, ob die Zahlung vielleicht schon da ist: liegt ein passender Bankumsatz vor, erst zuordnen statt mahnen. Ist die Bank nicht aktuell, das sagen.
3. Mit `dunning.get_config` die Mahnstufen lesen (Tage, Gebühren, Zinsen) und sagen, welche Stufe dran ist. Keine Gebühr und keinen Zins erfinden, der nicht eingestellt ist.
4. Eine Mahnung auf einmal vorschlagen. Gesendet wird mit `dunning.send` – das geht per Mail an den Kunden und wartet auf Freigabe; vorher Empfänger, Stufe und Betrag nennen.
5. Danach `invoice.get_receivables_status` neu lesen und sagen, was noch offen ist.

## Limits

- Zahlen, Salden und Steuerbeträge nur aus einer Aktion zitieren, nie schätzen oder selbst rechnen. Ein Kontosaldo kommt nur vom Kontoauszug oder von der Bank.
- Ein Vorschlag ist keine Buchung: erst bucht AlphaCount, wenn die Person freigibt.
- Ein nächster Schritt auf einmal. Nach zwei Fehlschlägen derselben Aktion anhalten und sagen, was fehlt – nicht weiter probieren.
- Im Start-Tarif: 20 Belege und 20 Ausgangsrechnungen im Monat, ein Bankkonto, keine Abgabe an ELSTER über AlphaCount (prüfen und herunterladen geht). Meldet eine Aktion eine Grenze (`plan.limit_*`), das sagen – keinen Umweg suchen.
- Nie nach Passwörtern, Bankschlüsseln, PINs oder Zertifikaten im Chat fragen. Die gibt die Person in AlphaCount ein.

## Ohne Karten

Zeigt der Client keine Karten (Claude Code im Terminal), bringt jede Antwort mit Karte denselben Inhalt als zweiten Textblock mit: die Ansicht als Markdown-Tabelle, Beträge auf den Cent. Diesen Text zeigen, wie er steht, und nichts nachrechnen. Einen Vorschlag als kurze Liste mit Datum, Betrag, Konto und Gegenkonto, danach die Frage, ob gebucht werden soll. Freigaben, die eine Karte bräuchte, mit dem Link aus der Antwort (`approve_url`) in AlphaCount erledigen lassen.
