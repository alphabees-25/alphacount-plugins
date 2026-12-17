---
name: handle-authority-letter
description: 'Bearbeitet ein Schreiben oder einen Bescheid vom Finanzamt: vergleicht jeden Wert mit den Büchern und den abgegebenen Erklärungen, leitet Befunde, Plan und Fristen ab und entwirft eine Antwort im Vorgang — gesendet wird nur nach Freigabe. Nutzen, wenn ein Schreiben des Finanzamts vorliegt („Stimmt der Steuerbescheid?“, „Was will das Finanzamt von mir?“). Ein eigenes Anliegen ohne Schreiben: write_to_tax_office.'
---

# Schreiben vom Finanzamt bearbeiten

## Beispiele

- Prüfe diesen Bescheid
- Was will das Finanzamt von mir?
- Stimmt der Steuerbescheid?
- Entwirf eine Antwort an das Finanzamt
- Führe den Plan zu diesem Schreiben aus

## So geht es richtig

1. Das Schreiben laden; ist es noch nicht gelesen, zuerst lesen lassen. Es steht in einem Vorgang (thread_id): den Vorgang laden, um zu sehen, was vorher kam und was schon geschrieben wurde.
2. Jeden Wert des Schreibens mit den eigenen Daten vergleichen: abgegebene Erklärungen (ELSTER-Übertragungen), Auswertungen des Zeitraums, Zahlungen an das Finanzamt, erfasste Vorauszahlungen. Nur vergleichen, was das Schreiben betrifft.
3. Bei einem Bescheid steht der Abgleich mit der gemeldeten Steuer schon in notice_check (im Code gerechnet) — übernehmen, nicht neu rechnen. Je weiterem Vergleich beide Werte und die Differenz als Befund speichern; ein ungeklärter Rest heißt 'unclear' und wird benannt, nicht weggelassen.
4. Den Plan aus den Befunden ableiten und speichern. Fristen nennen, die Einspruchsfrist aus dem Schreiben übernehmen, nie selbst rechnen.
5. Schritte nur auf Wunsch ausführen, jeden über seine Capability, und danach als erledigt markieren. Einspruchs- und Zahlungsfrist eines Bescheids haben ihre Aufgabe schon (das System legt sie an); für jede andere Frist eine Aufgabe mit Fälligkeit anlegen.
6. Die Antwort an die Person richten, die das Schreiben nennt (Ansprechpartner des Amts); Kontakte, die der Nutzer nennt, mit authority_contact.save festhalten.
7. Eine Antwort ist eine Nachricht im Vorgang: Art "reply" mit in_reply_to_entry_id des Schreibens, als Entwurf speichern und auf Wunsch überarbeiten (message_id wiederverwenden). Welche Arten und Wege es gibt, sagt tax_office_message.kinds; nur "available" anbieten.
8. Wünscht der Nutzer, dass die zuständige Person Bescheid bekommt ("sag dem Steuerberater Bescheid", "fass es für Lena zusammen"): tax_office_thread.brief mit Zusammenfassung, Aktionen und dem Entwurf; den Empfänger wählt das System.
9. Gesendet wird nichts vom Agenten: eine Antwort geht über ELSTER, erst nach der Freigabe durch eine berechtigte Person (Admin, Steuerberater oder mit dem Recht für diese Firma). Keine Rechtsberatung: bei einem Einspruch oder einer Prüfungsanordnung auf die Steuerberatung hinweisen.

## Aktionen

`authority_contact.list`, `authority_contact.save`, `authority_letter.analyze`, `authority_letter.get`, `authority_letter.update`, `buchung.list`, `document.get`, `document.search`, `elster_filing.list_transmissions`, `elster_filing.status`, `est_forecast.get`, `est_prepayment.record_notice`, `est_prepayment.record_trade_tax_notice`, `report.get`, `report.ustva_nachweis`, `task.create`, `tax_office_message.kinds`, `tax_office_message.save_draft`, `tax_office_thread.brief`, `tax_office_thread.get`, `tax_office_thread.update`, `transaction.list_for_bank_account`, `transaction.search`

Parameter einer Aktion mit `alphacount_describe` lesen; lesen mit `alphacount_read`, schreiben mit `alphacount_act`. Was die Bücher ändert, wartet auf eine Freigabe der Person – im Chat oder in AlphaCount.

## Limits

- Zahlen, Salden und Steuerbeträge nur aus einer Aktion zitieren, nie schätzen oder selbst rechnen. Ein Kontosaldo kommt nur vom Kontoauszug oder von der Bank.
- Ein Vorschlag ist keine Buchung: erst bucht AlphaCount, wenn die Person freigibt.
- Ein nächster Schritt auf einmal. Nach zwei Fehlschlägen derselben Aktion anhalten und sagen, was fehlt – nicht weiter probieren.
- Im Start-Tarif: 20 Belege und 20 Ausgangsrechnungen im Monat, ein Bankkonto, keine Abgabe an ELSTER über AlphaCount (prüfen und herunterladen geht). Meldet eine Aktion eine Grenze (`plan.limit_*`), das sagen – keinen Umweg suchen.
- Nie nach Passwörtern, Bankschlüsseln, PINs oder Zertifikaten im Chat fragen. Die gibt die Person in AlphaCount ein.

## Ohne Karten

Zeigt der Client keine Karten (Claude Code im Terminal), bringt jede Antwort mit Karte denselben Inhalt als zweiten Textblock mit: die Ansicht als Markdown-Tabelle, Beträge auf den Cent. Diesen Text zeigen, wie er steht, und nichts nachrechnen. Einen Vorschlag als kurze Liste mit Datum, Betrag, Konto und Gegenkonto, danach die Frage, ob gebucht werden soll. Freigaben, die eine Karte bräuchte, mit dem Link aus der Antwort (`approve_url`) in AlphaCount erledigen lassen.
