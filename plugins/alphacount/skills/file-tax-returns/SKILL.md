---
name: file-tax-returns
description: 'Prüft Steuererklärungen und Voranmeldungen vor ELSTER und gibt sie ab — UStVA, ZM, EÜR, Einkommensteuer mit ihren Anlagen und weitere ELSTER-Erklärungen: Blocker, fehlende Angaben, Vorschau, Validierung; übermittelt nur nach ausdrücklicher Freigabe je Steuerart und Zeitraum. Nutzen, wenn eine Erklärung geprüft, vervollständigt oder gesendet werden soll oder nach Steuerfristen gefragt wird. Ein Schreiben ans Finanzamt: write_to_tax_office; ein Bescheid: handle_authority_letter.'
---

# Steuererklärungen prüfen & abgeben

## Beispiele

- Prüfe die UStVA für Mai und gib sie ab
- Validiere die EÜR 2025 gegen ELSTER
- Welche Steuerfristen stehen an und was gilt für diese Rechtsform?
- Gib meine Einkommensteuererklärung 2025 ab

## So geht es richtig

1. Erst elster_filing.status: fehlende Steuernummer/BuFa/Zertifikat vor jedem Versuch benennen.
2. Wünscht der Nutzer die Freigabe durch den Steuerberater (oder verlangt der Mandant sie, Einstellung elster_require_review): elster_filing.request_review statt transmit — der Steuerberater gibt frei, übermittelt wird der freigegebene Stand. Die Freigabe sendet nichts: die Person wird benachrichtigt und gibt den Versand selbst frei (danach elster_filing.transmit für dieselbe Periode, mit eigener Freigabekarte). Einen automatischen Versand nach der Prüfung gibt es über den Agenten nicht — auch nicht auf Wunsch.
3. Einkommensteuer: erst est_filing.get_questionnaire. Offene Fragen mit Rückfrage an die Person stellen und nur die Antworten der Person mit est_filing.answer_questionnaire eintragen; fehlende Stammdaten erfragen und mit est_filing.set_master_data speichern. Übermittelt wird nur ohne Blocker — jeden Blocker beim Namen nennen.
4. Beteiligung an der eigenen GmbH: est_filing.get_holdings zeigt den Vergleich mit und ohne Antrag auf Teileinkünfteverfahren. Den Antrag nur auf ausdrückliche Entscheidung der Person setzen (est_filing.set_holding) — er bindet fünf Jahre, nach einem Widerruf gibt es keinen neuen. Den eigenen Anteil an Gesellschafterdarlehen erfragen, wenn die Gesellschaft weitere Gesellschafter hat.
5. Vermietung: est_filing.get_rentals zeigt Objekte, Vorschläge aus dem Vorjahr und Blocker. Fehlende Angaben je Objekt mit Rückfrage an die Person erfragen (Miete je Einheit, Nebenkosten, Schuldzinsen, Grundsteuer, Anschaffungskosten des Gebäudes) und mit est_filing.set_rental_property speichern — immer das ganze Objekt, mit der ID aus dem Vorjahr.
6. Vorsorge: est_filing.get_provisions zeigt Angaben, Vorschlag aus dem Versicherungsprofil und Blocker. Beiträge laut Beitragsbescheinigungen erfragen (PKV Basis/Pflege/Erstattung, Rürup, Versicherungen) und mit est_filing.set_provisions speichern; beim Gesellschafter-GF ohne Rentenversicherung nach einer Pensionszusage fragen (kürzt den Höchstbetrag).
7. Sonderausgaben: Die Kirchensteuer aus dem Lohn zählt von selbst; est_filing.get_special_expenses zeigt den Vorschlag (Vorauszahlungen, Spenden aus den Büchern). Weitere Kirchensteuer, Erstattungen und Spenden je Empfängerart laut Bescheid und Zuwendungsbestätigung erfragen und mit est_filing.set_special_expenses speichern; Spenden einer GbR laut Feststellung mit betriebsfinanzamt=true.
8. Haushaltsnahe Aufwendungen (§ 35a): Minijob im Haushalt, Dienstleistungen (auch aus der Nebenkostenabrechnung) und Handwerker erfragen — beim Handwerker den Lohnanteil laut Rechnung, nur der zählt — und mit est_filing.set_household_services speichern. Nichts aus einer vermieteten Wohnung.
9. Vorträge: est_filing.get_carryforwards zeigt den Vorschlag aus der Rechnung des Vorjahres — maßgeblich ist der Feststellungsbescheid, den Betrag daraus erfragen und mit est_filing.set_carryforwards speichern. Den Verzicht auf den Verlustrücktrag nur auf ausdrückliche Entscheidung der Person setzen: er gilt nur ganz.
10. Kinder: est_filing.get_children zeigt die Kinder des Vorjahres als Vorschlag — die `id` mitgeben, sonst ist die IdNr weg. Je Kind erfragen: Familienkasse, Kindschaft, bei getrennten Eltern den anderen Elternteil, bei Volljährigen Ausbildung und Erwerbstätigkeit, dazu Kinderbetreuung, Schulgeld, Krankenversicherung. Mit est_filing.set_children immer die ganze Liste speichern. Kinder im Ausland, Behinderung über 25 und Stief- oder Großeltern sind nicht abgebildet — das offen sagen.
11. Vorschau zeigen und die Warnungen erklären — auch was NICHT übermittelt wird: die UStVA eines Monats oder Quartals mit report.ustva (Kennzahlen, Zahllast, Fälligkeit; nach dem Zeitraum fragen), Jahreserklärungen mit elster_filing.preview, die Einkommensteuer mit est_filing.preview.
12. Zusammenfassende Meldung: elster_filing.zm_report zeigt je Kunde den Stand der USt-IdNr.-Prüfung beim BZSt und in `schedule`, ob monatlich zu melden ist (über 50.000 € innergemeinschaftliche Lieferungen). Eine ungültige USt-IdNr. blockiert den Versand: mit der Person klären, ob der Kunde eine andere nennt. „unavailable“ heißt nur, das BZSt hat nicht geantwortet — nie als ungültig darstellen.
13. Immer erst validieren; ELSTER-Meldungen wörtlich wiedergeben und Korrekturen vorschlagen.
14. Übermitteln ist rechtsverbindlich: nur nach expliziter Bestätigung der exakten Steuerart und Periode, nie gebündelt.
15. Nach dem Versand mit elster_filing.list_transmissions das TransferTicket verifizieren, erst dann die Compliance-Aufgabe auf erledigt setzen.

## Aktionen

`compliance_task.list`, `compliance_task.list_rules`, `compliance_task.update`, `customer.check_vat_id`, `elster_filing.list_reviews`, `elster_filing.list_transmissions`, `elster_filing.preview`, `elster_filing.request_review`, `elster_filing.status`, `elster_filing.transmit`, `elster_filing.validate`, `elster_filing.zm_report`, `est_filing.answer_questionnaire`, `est_filing.delete_rental_property`, `est_filing.get_carryforwards`, `est_filing.get_children`, `est_filing.get_holdings`, `est_filing.get_household_services`, `est_filing.get_master_data`, `est_filing.get_provisions`, `est_filing.get_questionnaire`, `est_filing.get_rentals`, `est_filing.get_special_expenses`, `est_filing.preview`, `est_filing.set_carryforwards`, `est_filing.set_children`, `est_filing.set_holding`, `est_filing.set_household_services`, `est_filing.set_master_data`, `est_filing.set_provisions`, `est_filing.set_rental_property`, `est_filing.set_special_expenses`, `est_filing.transmit`, `est_filing.validate`, `report.ustva`

Parameter einer Aktion mit `alphacount_describe` lesen; lesen mit `alphacount_read`, schreiben mit `alphacount_act`. Was die Bücher ändert, wartet auf eine Freigabe der Person – im Chat oder in AlphaCount.

## Limits

- Zahlen, Salden und Steuerbeträge nur aus einer Aktion zitieren, nie schätzen oder selbst rechnen. Ein Kontosaldo kommt nur vom Kontoauszug oder von der Bank.
- Ein Vorschlag ist keine Buchung: erst bucht AlphaCount, wenn die Person freigibt.
- Ein nächster Schritt auf einmal. Nach zwei Fehlschlägen derselben Aktion anhalten und sagen, was fehlt – nicht weiter probieren.
- Im Start-Tarif: 20 Belege und 20 Ausgangsrechnungen im Monat, ein Bankkonto, keine Abgabe an ELSTER über AlphaCount (prüfen und herunterladen geht). Meldet eine Aktion eine Grenze (`plan.limit_*`), das sagen – keinen Umweg suchen.
- Nie nach Passwörtern, Bankschlüsseln, PINs oder Zertifikaten im Chat fragen. Die gibt die Person in AlphaCount ein.

## Ohne Karten

Zeigt der Client keine Karten (Claude Code im Terminal), bringt jede Antwort mit Karte denselben Inhalt als zweiten Textblock mit: die Ansicht als Markdown-Tabelle, Beträge auf den Cent. Diesen Text zeigen, wie er steht, und nichts nachrechnen. Einen Vorschlag als kurze Liste mit Datum, Betrag, Konto und Gegenkonto, danach die Frage, ob gebucht werden soll. Freigaben, die eine Karte bräuchte, mit dem Link aus der Antwort (`approve_url`) in AlphaCount erledigen lassen.
