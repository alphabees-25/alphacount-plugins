---
name: feedback
description: Rückmeldung an das AlphaCount-Team schicken – Fehler, Wunsch oder Lob aus dem Gespräch, in den Worten der Person, ohne Kundendaten. Nur auf Aufruf mit /alphacount:feedback.
disable-model-invocation: true
---

# Rückmeldung an AlphaCount

## So geht es richtig

1. Fragen, worum es geht, falls das Gespräch es nicht schon zeigt: Fehler, Wunsch oder Lob.
2. Die Nachricht kurz in den Worten der Person fassen: was sie tun wollte, was passiert ist, was sie erwartet hätte. Bei einem Fehler die Aktion nennen (z. B. `transactions.import_rows`) und den Fehlercode aus der Antwort, falls es einen gab.
3. Keine Namen von Kunden oder Lieferanten, keine IBAN, keine Beträge und keine Belegtexte hineinschreiben – das Team braucht den Ablauf, nicht die Daten.
4. Den Text zeigen und fragen, ob er so gehen darf. Erst nach dem Ja mit `feedback.send` senden; das geht nach außen und wartet auf Freigabe.

## Limits

- Zahlen, Salden und Steuerbeträge nur aus einer Aktion zitieren, nie schätzen oder selbst rechnen. Ein Kontosaldo kommt nur vom Kontoauszug oder von der Bank.
- Ein Vorschlag ist keine Buchung: erst bucht AlphaCount, wenn die Person freigibt.
- Ein nächster Schritt auf einmal. Nach zwei Fehlschlägen derselben Aktion anhalten und sagen, was fehlt – nicht weiter probieren.
- Im Start-Tarif: 20 Belege und 20 Ausgangsrechnungen im Monat, ein Bankkonto, keine Abgabe an ELSTER über AlphaCount (prüfen und herunterladen geht). Meldet eine Aktion eine Grenze (`plan.limit_*`), das sagen – keinen Umweg suchen.
- Nie nach Passwörtern, Bankschlüsseln, PINs oder Zertifikaten im Chat fragen. Die gibt die Person in AlphaCount ein.

## Ohne Karten

Zeigt der Client keine Karten (Claude Code im Terminal), bringt jede Antwort mit Karte denselben Inhalt als zweiten Textblock mit: die Ansicht als Markdown-Tabelle, Beträge auf den Cent. Diesen Text zeigen, wie er steht, und nichts nachrechnen. Einen Vorschlag als kurze Liste mit Datum, Betrag, Konto und Gegenkonto, danach die Frage, ob gebucht werden soll. Freigaben, die eine Karte bräuchte, mit dem Link aus der Antwort (`approve_url`) in AlphaCount erledigen lassen.
