---
name: abstimmen
description: Ein Bankkonto oder alle Geldkonten in AlphaCount gegen den Kontoauszug abstimmen – Endbestand und Datum nur vom Auszug, die Differenz gerechnet, gezeigt und zerlegt, fertig bei 0,00 €. Für „stimm das Bankkonto ab“, „passt der Saldo?“, „Abstimmung für November“.
---

# Geldkonten abstimmen

## So geht es richtig

1. Firma, Geschäftsjahr und Monat klären. Erst beginnen, wenn die Person den Zeitraum genannt oder bestätigt hat.
2. `alphacount_show` mit `view: "reconciliation"` und `arguments: {"year": …, "month": …}` aufrufen (für ein Konto zusätzlich `konto`). Die Karte zeigt je Geldkonto den Endbestand laut Auszug, die Bankumsätze, die Bücher und zwei Differenzen: Bücher − Bank und Bank − Auszug – dieselbe Antwort wie `fiscal_year.reconcile_money_accounts`.
3. Endbestand und Datum kommen nur vom Kontoauszug, nie aus den Büchern und nie geschätzt. Fehlt der Auszug für den Tag, das sagen und um den Auszug bitten (`statement_import.list` zeigt, welche Auszüge da sind; hochladen geht über `document.upload_link`).
4. Die Differenz so nennen, wie AlphaCount sie zerlegt hat: abweichende Anfangsbestände, Bankumsätze ohne Buchung, Rest ungeklärt. Bankumsätze ohne Buchung mit `transaction.search` (`match_status: "unbooked"`, `date_to` = Monatsende) einzeln nennen – Datum, Zahler, Betrag.
5. Einen Schritt auf einmal vorschlagen, z. B. die offenen Umsätze buchen (Skill `bank-buchen`). Gebucht wird nur nach einem Ja und über die Freigabe.
6. Danach die Abstimmung neu zeigen. Fertig ist sie erst, wenn beide Differenzen 0,00 € sind; vorher nicht „abgestimmt“ sagen.

## Limits

- Zahlen, Salden und Steuerbeträge nur aus einer Aktion zitieren, nie schätzen oder selbst rechnen. Ein Kontosaldo kommt nur vom Kontoauszug oder von der Bank.
- Ein Vorschlag ist keine Buchung: erst bucht AlphaCount, wenn die Person freigibt.
- Ein nächster Schritt auf einmal. Nach zwei Fehlschlägen derselben Aktion anhalten und sagen, was fehlt – nicht weiter probieren.
- Im Start-Tarif: 20 Belege und 20 Ausgangsrechnungen im Monat, ein Bankkonto, keine Abgabe an ELSTER über AlphaCount (prüfen und herunterladen geht). Meldet eine Aktion eine Grenze (`plan.limit_*`), das sagen – keinen Umweg suchen.
- Nie nach Passwörtern, Bankschlüsseln, PINs oder Zertifikaten im Chat fragen. Die gibt die Person in AlphaCount ein.

## Ohne Karten

Zeigt der Client keine Karten (Claude Code im Terminal), bringt jede Antwort mit Karte denselben Inhalt als zweiten Textblock mit: die Ansicht als Markdown-Tabelle, Beträge auf den Cent. Diesen Text zeigen, wie er steht, und nichts nachrechnen. Einen Vorschlag als kurze Liste mit Datum, Betrag, Konto und Gegenkonto, danach die Frage, ob gebucht werden soll. Freigaben, die eine Karte bräuchte, mit dem Link aus der Antwort (`approve_url`) in AlphaCount erledigen lassen.
