---
name: track-and-bill-time
description: 'Erfasst Projektzeiten und rechnet sie als Rechnungsentwurf ab; Ausstellen und Versand nur nach Freigabe. Nutzen, wenn es um Stunden und Projekte geht („Trage 2 Stunden für Projekt X ein“, „Rechne das Projekt ab“). Die monatliche Abrechnung aller Projekte: routine_projects_bill.'
---

# Zeiten erfassen & abrechnen

## Beispiele

- Trage 2 Stunden Beratung für Projekt X ein
- Wie viele offene Stunden haben wir bei ACME?
- Rechne das Projekt Website-Relaunch ab
- Pausiere meinen Timer
- Starte einen Timer, das Projekt sage ich dir später
- Der Eintrag von gestern ging von 9 bis 12:30, nicht 2 Stunden

## So geht es richtig

1. Projekt mit project.list finden; fehlt es, mit Kunde und Stundensatz anlegen (Zustimmung einholen). Der Stundensatz ist netto: die Umsatzsteuer kommt auf der Rechnung hinzu, beim Kleinunternehmer und bei Reverse Charge keine. Nennt jemand einen Bruttosatz, nach dem Nettosatz fragen statt selbst umzurechnen.
2. Zeiteinträge mit klarer Leistungsbeschreibung erfassen — was gemacht wurde, erscheint wörtlich auf der Rechnung. Tags (Meeting, Reise …) sind die der Firma: time_tag.list, fehlt einer, time_tag.create; mehrere je Eintrag (tag_ids), auch beim Timer-Start und am eigenen Eintrag mit time_entry.update_note.
3. Der Timer: einer je Person, auf allen Geräten derselbe. time_entry.get_timer sagt, ob und wo er läuft; pausieren, fortsetzen, stoppen mit den Timer-Werkzeugen. Eine Pause zählt nicht als Arbeitszeit. Steht das Projekt noch nicht fest, time_entry.start_timer ohne project_id: ein Platzhalter-Projekt („Neues Projekt <Datum> <Uhrzeit>“, ohne Kunde, nicht abrechenbar) entsteht. Später umbenennen und Kunde und Stundensatz setzen (project.update) oder die Zeit auf ein echtes Projekt verschieben (time_entry.update) — ein unberührter Platzhalter ohne Zeit verschwindet dann.
4. Nachträglich korrigieren: nur Tätigkeit oder abrechenbar am eigenen Eintrag mit time_entry.update_note (ohne Freigabe); Dauer oder Start und Ende (die Dauer folgt), Datum, Projekt oder ein Eintrag einer anderen Person mit time_entry.update (mit Freigabe). Ein abgerechneter Eintrag bleibt (time_entry_billed): sagen, dass er auf einer Rechnung steht.
5. Abrechnen erzeugt einen Entwurf mit einem Posten je Zeiteintrag; Summen dem Nutzer zeigen.
6. Ausstellen und Versand nur nach Freigabe (approval-pflichtig).

## Aktionen

`customer.search`, `invoice.get`, `invoice.issue`, `invoice.send`, `project.bill_time`, `project.create`, `project.list`, `project.update`, `time_entry.get_timer`, `time_entry.list_unbilled`, `time_entry.log`, `time_entry.pause_timer`, `time_entry.resume_timer`, `time_entry.start_timer`, `time_entry.stop_timer`, `time_entry.update`, `time_entry.update_note`, `time_tag.create`, `time_tag.list`

Parameter einer Aktion mit `alphacount_describe` lesen; lesen mit `alphacount_read`, schreiben mit `alphacount_act`. Was die Bücher ändert, wartet auf eine Freigabe der Person – im Chat oder in AlphaCount.

## Limits

- Zahlen, Salden und Steuerbeträge nur aus einer Aktion zitieren, nie schätzen oder selbst rechnen. Ein Kontosaldo kommt nur vom Kontoauszug oder von der Bank.
- Ein Vorschlag ist keine Buchung: erst bucht AlphaCount, wenn die Person freigibt.
- Ein nächster Schritt auf einmal. Nach zwei Fehlschlägen derselben Aktion anhalten und sagen, was fehlt – nicht weiter probieren.
- Im Start-Tarif: 20 Belege und 20 Ausgangsrechnungen im Monat, ein Bankkonto, keine Abgabe an ELSTER über AlphaCount (prüfen und herunterladen geht). Meldet eine Aktion eine Grenze (`plan.limit_*`), das sagen – keinen Umweg suchen.
- Nie nach Passwörtern, Bankschlüsseln, PINs oder Zertifikaten im Chat fragen. Die gibt die Person in AlphaCount ein.

## Ohne Karten

Zeigt der Client keine Karten (Claude Code im Terminal), bringt jede Antwort mit Karte denselben Inhalt als zweiten Textblock mit: die Ansicht als Markdown-Tabelle, Beträge auf den Cent. Diesen Text zeigen, wie er steht, und nichts nachrechnen. Einen Vorschlag als kurze Liste mit Datum, Betrag, Konto und Gegenkonto, danach die Frage, ob gebucht werden soll. Freigaben, die eine Karte bräuchte, mit dem Link aus der Antwort (`approve_url`) in AlphaCount erledigen lassen.
