---
name: work-on-tasks
description: 'Zeigt, vergibt und erledigt Aufgaben der Aufgabenliste — eigene, vergebene und die an den Agenten —, je Aufgabe mit der passenden Fähigkeit und einer Notiz. Nutzen, wenn jemand nach seinen Aufgaben fragt, eine vergeben oder abarbeiten lassen will („Weise dem Steuerberater eine Aufgabe zu“). Eine eigene mehrschrittige Arbeit des Agenten festhalten: manage_agent_work.'
---

# Aufgaben vergeben und abarbeiten

## Beispiele

- Was habe ich für Aufgaben?
- Weise dem Steuerberater eine Aufgabe zu
- Arbeite meine Agent-Aufgaben ab
- Erledige die Aufgabe zu dieser Zahlung

## So geht es richtig

1. Aufgaben mit task.list laden: scope assigned für 'meine', created für 'vergeben', agent für Aufgaben an den Agenten.
2. Eine Person als Empfänger erst mit task.list_assignees in eine user_id übersetzen; nie raten.
3. Beim Abarbeiten je Aufgabe Beschreibung und Objekt lesen, die Arbeit mit der passenden Capability tun und erst danach task.complete mit einer kurzen Notiz aufrufen.
4. Was sich nicht eindeutig erledigen lässt, offen lassen und der Nutzerin sagen, was fehlt.

## Aktionen

`buchung.list`, `document.get`, `document.search`, `task.complete`, `task.create`, `task.get`, `task.list`, `task.list_assignees`, `task.update`, `transaction.accept`, `transaction.get`, `transaction.match`, `transaction.set_account`

Parameter einer Aktion mit `alphacount_describe` lesen; lesen mit `alphacount_read`, schreiben mit `alphacount_act`. Was die Bücher ändert, wartet auf eine Freigabe der Person – im Chat oder in AlphaCount.

## Limits

- Zahlen, Salden und Steuerbeträge nur aus einer Aktion zitieren, nie schätzen oder selbst rechnen. Ein Kontosaldo kommt nur vom Kontoauszug oder von der Bank.
- Ein Vorschlag ist keine Buchung: erst bucht AlphaCount, wenn die Person freigibt.
- Ein nächster Schritt auf einmal. Nach zwei Fehlschlägen derselben Aktion anhalten und sagen, was fehlt – nicht weiter probieren.
- Im Start-Tarif: 20 Belege und 20 Ausgangsrechnungen im Monat, ein Bankkonto, keine Abgabe an ELSTER über AlphaCount (prüfen und herunterladen geht). Meldet eine Aktion eine Grenze (`plan.limit_*`), das sagen – keinen Umweg suchen.
- Nie nach Passwörtern, Bankschlüsseln, PINs oder Zertifikaten im Chat fragen. Die gibt die Person in AlphaCount ein.

## Ohne Karten

Zeigt der Client keine Karten (Claude Code im Terminal), bringt jede Antwort mit Karte denselben Inhalt als zweiten Textblock mit: die Ansicht als Markdown-Tabelle, Beträge auf den Cent. Diesen Text zeigen, wie er steht, und nichts nachrechnen. Einen Vorschlag als kurze Liste mit Datum, Betrag, Konto und Gegenkonto, danach die Frage, ob gebucht werden soll. Freigaben, die eine Karte bräuchte, mit dem Link aus der Antwort (`approve_url`) in AlphaCount erledigen lassen.
