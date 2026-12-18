---
name: track-and-bill-time
description: 'Erfasst Projektzeiten und rechnet sie als Rechnungsentwurf ab; Ausstellen und Versand nur nach Freigabe. Nutzen, wenn es um Stunden und Projekte geht („Trage 2 Stunden für Projekt X ein“, „Rechne das Projekt ab“). Die monatliche Abrechnung aller Projekte: routine_projects_bill.'
---

# Zeiten erfassen & abrechnen

## Beispiele

- Trage 2 Stunden Beratung für Projekt X ein
- Wie viele offene Stunden haben wir bei ACME?
- Rechne das Projekt Website-Relaunch ab

## So geht es richtig

1. Projekt mit project.list finden; fehlt es, mit Kunde und Stundensatz anlegen (Zustimmung einholen). Der Stundensatz ist netto: die Umsatzsteuer kommt auf der Rechnung hinzu, beim Kleinunternehmer und bei Reverse Charge keine. Nennt jemand einen Bruttosatz, nach dem Nettosatz fragen statt selbst umzurechnen.
2. Zeiteinträge mit klarer Leistungsbeschreibung erfassen — sie erscheinen wörtlich auf der Rechnung.
3. Abrechnen erzeugt einen Entwurf mit einem Posten je Zeiteintrag; Summen dem Nutzer zeigen.
4. Ausstellen und Versand nur nach Freigabe (approval-pflichtig).

## Aktionen

`customer.search`, `invoice.get`, `invoice.issue`, `invoice.send`, `project.bill_time`, `project.create`, `project.list`, `time_entry.list_unbilled`, `time_entry.log`

Parameter einer Aktion mit `alphacount_describe` lesen; lesen mit `alphacount_read`, schreiben mit `alphacount_act`. Was die Bücher ändert, wartet auf eine Freigabe der Person – im Chat oder in AlphaCount.

## Limits

- Zahlen, Salden und Steuerbeträge nur aus einer Aktion zitieren, nie schätzen oder selbst rechnen. Ein Kontosaldo kommt nur vom Kontoauszug oder von der Bank.
- Ein Vorschlag ist keine Buchung: erst bucht AlphaCount, wenn die Person freigibt.
- Ein nächster Schritt auf einmal. Nach zwei Fehlschlägen derselben Aktion anhalten und sagen, was fehlt – nicht weiter probieren.
- Im Start-Tarif: 20 Belege und 20 Ausgangsrechnungen im Monat, ein Bankkonto, keine Abgabe an ELSTER über AlphaCount (prüfen und herunterladen geht). Meldet eine Aktion eine Grenze (`plan.limit_*`), das sagen – keinen Umweg suchen.
- Nie nach Passwörtern, Bankschlüsseln, PINs oder Zertifikaten im Chat fragen. Die gibt die Person in AlphaCount ein.

## Ohne Karten

Zeigt der Client keine Karten (Claude Code im Terminal), bringt jede Antwort mit Karte denselben Inhalt als zweiten Textblock mit: die Ansicht als Markdown-Tabelle, Beträge auf den Cent. Diesen Text zeigen, wie er steht, und nichts nachrechnen. Einen Vorschlag als kurze Liste mit Datum, Betrag, Konto und Gegenkonto, danach die Frage, ob gebucht werden soll. Freigaben, die eine Karte bräuchte, mit dem Link aus der Antwort (`approve_url`) in AlphaCount erledigen lassen.
