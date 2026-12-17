---
name: onboard
description: Erster Start mit AlphaCount in Claude – prüft die Verbindung, nennt die Firma und den Tarif und führt zum einen nächsten Schritt (Firmendaten, Bank oder erster Beleg). Nur auf Aufruf mit /alphacount:onboard.
disable-model-invocation: true
---

# Mit AlphaCount loslegen

Die Person hat das Plugin gerade verbunden. Ziel: in wenigen Minuten der erste echte Schritt – nicht alles auf einmal.

## So geht es richtig

1. Mit `organization.get` die Organisation und ihre Firmen lesen. Gibt es mehr als eine Firma, fragen, mit welcher es losgeht; sonst die eine nennen.
   - Mehrere Firmen: sobald die Person eine gewählt hat, sie mit `select_entity` (die `entity_id` aus `list_entities`) aktiv setzen – vor jeder Aktion, die eine Firma braucht. Danach in einer Zeile sagen, welche Firma jetzt aktiv ist.
   - Eine Firma: kein `select_entity`, sie ist schon aktiv.
2. Mit `setup.get_status` lesen, was fehlt. Kurz sagen, was schon steht, und **einen** nächsten Schritt vorschlagen – den ersten offenen Punkt der Liste.
3. Den Tarif nennen, wenn er die Wahl ändert: mit `billing.get_credits` Credits, im Start-Tarif die Monatsgrenzen (20 Belege, 20 Ausgangsrechnungen, ein Bankkonto). Nicht verkaufen, nur sagen, was geht.
4. Den Schritt gemeinsam erledigen:
   - Firmendaten fehlen: die Fragen mit `setup.next_questions` holen und nacheinander stellen, gespeichert wird mit `legal_entity.update` (wartet auf Freigabe).
   - Bank fehlt: Qonto oder Revolut Business mit eigenem Schlüssel – den trägt die Person in AlphaCount ein, nie im Chat; danach mit `bank_key.get` prüfen. Andere Bank: ein Konto mit `bank_account.create` anlegen und einen Kontoauszug (PDF oder CSV) hochladen lassen; die Zeilen liest du und übernimmst sie mit `transactions.import_rows`.
   - Erster Beleg: einen Upload-Link mit `document.upload_link` holen, oder eine Rechnung, die als Datei im Chat liegt, mit `document.file_with_data` ablegen.
5. Am Ende sagen, was jetzt in AlphaCount steht, und den nächsten Schritt nennen – nicht ausführen. Für weitere Einrichtung: `/alphacount:setup`.

## Limits

- Zahlen, Salden und Steuerbeträge nur aus einer Aktion zitieren, nie schätzen oder selbst rechnen. Ein Kontosaldo kommt nur vom Kontoauszug oder von der Bank.
- Ein Vorschlag ist keine Buchung: erst bucht AlphaCount, wenn die Person freigibt.
- Ein nächster Schritt auf einmal. Nach zwei Fehlschlägen derselben Aktion anhalten und sagen, was fehlt – nicht weiter probieren.
- Im Start-Tarif: 20 Belege und 20 Ausgangsrechnungen im Monat, ein Bankkonto, keine Abgabe an ELSTER über AlphaCount (prüfen und herunterladen geht). Meldet eine Aktion eine Grenze (`plan.limit_*`), das sagen – keinen Umweg suchen.
- Nie nach Passwörtern, Bankschlüsseln, PINs oder Zertifikaten im Chat fragen. Die gibt die Person in AlphaCount ein.

## Ohne Karten

Zeigt der Client keine Karten (Claude Code im Terminal), bringt jede Antwort mit Karte denselben Inhalt als zweiten Textblock mit: die Ansicht als Markdown-Tabelle, Beträge auf den Cent. Diesen Text zeigen, wie er steht, und nichts nachrechnen. Einen Vorschlag als kurze Liste mit Datum, Betrag, Konto und Gegenkonto, danach die Frage, ob gebucht werden soll. Freigaben, die eine Karte bräuchte, mit dem Link aus der Antwort (`approve_url`) in AlphaCount erledigen lassen.
