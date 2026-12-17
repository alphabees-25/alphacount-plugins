---
name: prepare-month-end
description: 'Verschafft im Gespräch einen Überblick, was für den Monatsabschluss noch offen ist — offene Prüfungen, nicht zugeordnete Umsätze, Compliance-Aufgaben, BWA — und hält die Prüfschritte als Aufgabe fest. Nutzen, wenn jemand fragt, was diesen Monat noch fehlt. Den Vormonat mit Monatsprüfung abschließen und festschreiben: routine_month_close.'
---

# Monatsabschluss vorbereiten

## Beispiele

- Bereite den Monatsabschluss vor
- Was ist diesen Monat noch offen?

## So geht es richtig

1. Offene Dokumente, Transaktionen und Reviews ermitteln.
2. Prüfschritte als persistente Aufgabe anlegen.
3. Nur bestätigte Daten in Abschlussauswertungen einbeziehen.

## Aktionen

`buchung.list`, `buchung.list_pending_reviews`, `compliance_task.list`, `period.get_status`, `report.get`, `report.get_dashboard`, `transaction.search`

Parameter einer Aktion mit `alphacount_describe` lesen; lesen mit `alphacount_read`, schreiben mit `alphacount_act`. Was die Bücher ändert, wartet auf eine Freigabe der Person – im Chat oder in AlphaCount.

## Limits

- Zahlen, Salden und Steuerbeträge nur aus einer Aktion zitieren, nie schätzen oder selbst rechnen. Ein Kontosaldo kommt nur vom Kontoauszug oder von der Bank.
- Ein Vorschlag ist keine Buchung: erst bucht AlphaCount, wenn die Person freigibt.
- Ein nächster Schritt auf einmal. Nach zwei Fehlschlägen derselben Aktion anhalten und sagen, was fehlt – nicht weiter probieren.
- Im Start-Tarif: 20 Belege und 20 Ausgangsrechnungen im Monat, ein Bankkonto, keine Abgabe an ELSTER über AlphaCount (prüfen und herunterladen geht). Meldet eine Aktion eine Grenze (`plan.limit_*`), das sagen – keinen Umweg suchen.
- Nie nach Passwörtern, Bankschlüsseln, PINs oder Zertifikaten im Chat fragen. Die gibt die Person in AlphaCount ein.

## Ohne Karten

Zeigt der Client keine Karten (Claude Code im Terminal), bringt jede Antwort mit Karte denselben Inhalt als zweiten Textblock mit: die Ansicht als Markdown-Tabelle, Beträge auf den Cent. Diesen Text zeigen, wie er steht, und nichts nachrechnen. Einen Vorschlag als kurze Liste mit Datum, Betrag, Konto und Gegenkonto, danach die Frage, ob gebucht werden soll. Freigaben, die eine Karte bräuchte, mit dem Link aus der Antwort (`approve_url`) in AlphaCount erledigen lassen.
