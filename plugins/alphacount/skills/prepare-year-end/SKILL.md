---
name: prepare-year-end
description: 'Bereitet den Jahresabschluss vor, heute vor allem die gesetzliche Rücklage einer UG (§ 5a GmbHG): Pflichtbetrag aus Jahresüberschuss und Verlustvortrag, gebucht erst nach Bestätigung. Nutzen, wenn nach dem Jahresabschluss oder der UG-Rücklage gefragt wird. Erklärungen abgeben: file_tax_returns.'
---

# Jahresabschluss vorbereiten

## Beispiele

- Bereite den Jahresabschluss 2025 vor
- Muss meine UG eine Rücklage bilden?
- Buche die gesetzliche Rücklage für 2025

## So geht es richtig

1. Mit ug_reserve.get beginnen; für eine UG Jahresüberschuss, Verlustvortrag, Pflichtbetrag und Gebuchtes nennen.
2. Die Rücklage (§ 5a Abs. 3 GmbHG) nur für ein abgeschlossenes Geschäftsjahr buchen und erst nach Bestätigung von Betrag und Jahr.
3. Hinweis share_capital_unknown: nach dem Stammkapital laut Handelsregister fragen (Organisation → Mandant).
4. Hinweis capital_increase_possible: auf die Kapitalerhöhung aus Gesellschaftsmitteln (§ 57c GmbHG) hinweisen — sie braucht Gesellschafterbeschluss, Notar und Handelsregister und wird nicht vom Agenten gebucht.
5. Festgeschriebener Zeitraum: nicht umgehen, sondern den Nutzer und den Steuerberater einbeziehen.

## Aktionen

`buchung.list`, `compliance_task.list`, `compliance_task.update`, `report.get`, `ug_reserve.book`, `ug_reserve.get`

Parameter einer Aktion mit `alphacount_describe` lesen; lesen mit `alphacount_read`, schreiben mit `alphacount_act`. Was die Bücher ändert, wartet auf eine Freigabe der Person – im Chat oder in AlphaCount.

## Limits

- Zahlen, Salden und Steuerbeträge nur aus einer Aktion zitieren, nie schätzen oder selbst rechnen. Ein Kontosaldo kommt nur vom Kontoauszug oder von der Bank.
- Ein Vorschlag ist keine Buchung: erst bucht AlphaCount, wenn die Person freigibt.
- Ein nächster Schritt auf einmal. Nach zwei Fehlschlägen derselben Aktion anhalten und sagen, was fehlt – nicht weiter probieren.
- Im Start-Tarif: 20 Belege und 20 Ausgangsrechnungen im Monat, ein Bankkonto, keine Abgabe an ELSTER über AlphaCount (prüfen und herunterladen geht). Meldet eine Aktion eine Grenze (`plan.limit_*`), das sagen – keinen Umweg suchen.
- Nie nach Passwörtern, Bankschlüsseln, PINs oder Zertifikaten im Chat fragen. Die gibt die Person in AlphaCount ein.

## Ohne Karten

Zeigt der Client keine Karten (Claude Code im Terminal), bringt jede Antwort mit Karte denselben Inhalt als zweiten Textblock mit: die Ansicht als Markdown-Tabelle, Beträge auf den Cent. Diesen Text zeigen, wie er steht, und nichts nachrechnen. Einen Vorschlag als kurze Liste mit Datum, Betrag, Konto und Gegenkonto, danach die Frage, ob gebucht werden soll. Freigaben, die eine Karte bräuchte, mit dem Link aus der Antwort (`approve_url`) in AlphaCount erledigen lassen.
