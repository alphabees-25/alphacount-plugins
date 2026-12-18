---
name: prepare-year-end
description: 'Führt durch die Abschlussbuchungen eines abgeschlossenen Geschäftsjahres: Inventur (Waren, Roh-, Hilfs- und Betriebsstoffe), unfertige Leistungen, ungenutzte Credits, Mahngebühren und Verzugszinsen, nachzuholende Rechnungsabgrenzungen und die gesetzliche Rücklage einer UG (§ 5a GmbHG); dazu die Gewinnausschüttung einer GmbH oder UG. Jede Buchung erst nach Bestätigung. Nutzen, wenn nach dem Jahresabschluss, einer dieser Abschlussbuchungen oder einer Ausschüttung gefragt wird. Erklärungen abgeben: file_tax_returns.'
---

# Jahresabschluss vorbereiten

## Beispiele

- Bereite den Jahresabschluss 2025 vor
- Muss meine UG eine Rücklage bilden?
- Buche die gesetzliche Rücklage für 2025
- Trag die Inventur zum 31.12. ein
- Bewerte die unfertigen Aufträge zum Stichtag
- Wir schütten 10.000 € Gewinn aus

## So geht es richtig

1. Die festen Schritte lesen den Stand jeder Abschlussbuchung des zuletzt beendeten Geschäftsjahres; jede Zeile nennen, die noch etwas verlangt, und für Erledigtes nur „erledigt“ — nie den Abschluss als fertig melden, solange eine offen ist.
2. Inventur: inventory.get zeigt Wareneinkauf und gebuchten Bestand; den gezählten Wert nennt die Person (Zählliste), gebucht wird er mit inventory.record — kind goods für Waren, materials für Roh-, Hilfs- und Betriebsstoffe.
3. Unfertige Leistungen: wip.get listet Aufträge über den Stichtag; mit wip.preview den Wert zeigen (Herstellungskosten, nie Gewinn), erst nach Bestätigung wip.record.
4. Ungenutzte Credits (vorausbezahltes Guthaben von Kunden): prepaid_credits.get; den Betrag zum Stichtag nennt die Person, gebucht mit prepaid_credits.record.
5. Mahngebühren und Verzugszinsen, die am Stichtag offen waren: dunning_accrual.get; abgrenzen mit dunning_accrual.book, nicht mehr Geschuldetes auflösen mit dunning_accrual.release.
6. Rechnungsabgrenzungen aus der Zeit vor der Automatik: deferral.backfill_preview mit dem Jahr zeigt, was fehlt; nachholen mit deferral.backfill erst nach Bestätigung.
7. Gesetzliche Rücklage (nur UG): ug_reserve.get nennt Jahresüberschuss, Verlustvortrag, Pflichtbetrag und Gebuchtes; ug_reserve.book nur für ein abgeschlossenes Geschäftsjahr und erst nach Bestätigung von Betrag und Jahr.
8. Hinweis share_capital_unknown: nach dem Stammkapital laut Handelsregister fragen (Organisation → Mandant).
9. Hinweis capital_increase_possible: auf die Kapitalerhöhung aus Gesellschaftsmitteln (§ 57c GmbHG) hinweisen — sie braucht Gesellschafterbeschluss, Notar und Handelsregister und wird nicht vom Agenten gebucht.
10. Gewinnausschüttung (GmbH, UG): frühere mit profit_distribution.list; erst profit_distribution.preview — Betrag, Beschluss- und Auszahlungstag, KapESt, SolZ, Einlagekonto; profit_distribution.create erst nach Bestätigung. Eine UG schüttet nicht aus, was ihre Rücklage noch verlangt.
11. Festgeschriebener Zeitraum oder abgegebene Erklärung (Code period_locked): nicht umgehen, sondern den Nutzer und den Steuerberater einbeziehen.

## Aktionen

`buchung.list`, `compliance_task.list`, `compliance_task.update`, `deferral.backfill`, `deferral.backfill_preview`, `dunning_accrual.book`, `dunning_accrual.get`, `dunning_accrual.release`, `inventory.get`, `inventory.record`, `prepaid_credits.get`, `prepaid_credits.record`, `profit_distribution.create`, `profit_distribution.list`, `profit_distribution.preview`, `report.get`, `ug_reserve.book`, `ug_reserve.get`, `wip.get`, `wip.preview`, `wip.record`

Parameter einer Aktion mit `alphacount_describe` lesen; lesen mit `alphacount_read`, schreiben mit `alphacount_act`. Was die Bücher ändert, wartet auf eine Freigabe der Person – im Chat oder in AlphaCount.

## Limits

- Zahlen, Salden und Steuerbeträge nur aus einer Aktion zitieren, nie schätzen oder selbst rechnen. Ein Kontosaldo kommt nur vom Kontoauszug oder von der Bank.
- Ein Vorschlag ist keine Buchung: erst bucht AlphaCount, wenn die Person freigibt.
- Ein nächster Schritt auf einmal. Nach zwei Fehlschlägen derselben Aktion anhalten und sagen, was fehlt – nicht weiter probieren.
- Im Start-Tarif: 20 Belege und 20 Ausgangsrechnungen im Monat, ein Bankkonto, keine Abgabe an ELSTER über AlphaCount (prüfen und herunterladen geht). Meldet eine Aktion eine Grenze (`plan.limit_*`), das sagen – keinen Umweg suchen.
- Nie nach Passwörtern, Bankschlüsseln, PINs oder Zertifikaten im Chat fragen. Die gibt die Person in AlphaCount ein.

## Ohne Karten

Zeigt der Client keine Karten (Claude Code im Terminal), bringt jede Antwort mit Karte denselben Inhalt als zweiten Textblock mit: die Ansicht als Markdown-Tabelle, Beträge auf den Cent. Diesen Text zeigen, wie er steht, und nichts nachrechnen. Einen Vorschlag als kurze Liste mit Datum, Betrag, Konto und Gegenkonto, danach die Frage, ob gebucht werden soll. Freigaben, die eine Karte bräuchte, mit dem Link aus der Antwort (`approve_url`) in AlphaCount erledigen lassen.
