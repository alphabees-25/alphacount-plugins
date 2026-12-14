---
name: write-to-tax-office
description: 'Schreibt von sich aus über ELSTER an das Finanzamt — Nachricht, Antrag oder Formular (Fristverlängerung, Herabsetzung der Vorauszahlungen, SEPA-Mandat, Einspruch, Stundung) als Entwurf, geprüft mit ERiC, gesendet nur nach Freigabe — und zeigt den Posteingang. Nutzen, wenn jemand ein eigenes Anliegen ans Finanzamt hat. Ein eingegangenes Schreiben prüfen und beantworten: handle_authority_letter.'
---

# An das Finanzamt schreiben

## Beispiele

- Schreib dem Finanzamt wegen der Umsatzsteuer 2025
- Das Finanzamt soll die Steuern per Lastschrift von unserem Geschäftskonto einziehen
- Beantrage eine Fristverlängerung für die Steuererklärung
- Beantrage die Herabsetzung der Vorauszahlungen
- Lege Einspruch gegen den Bescheid ein
- Passe meine Einkommensteuer-Vorauszahlungen an mein Wohnsitz-Finanzamt an
- Mein Finanzamt soll meine Einkommensteuer per Lastschrift von meinem Privatkonto einziehen
- Beantrage Stundung meiner Einkommensteuer-Nachzahlung
- Schreib als Steuerberatung für Anna wegen ihrer Einkommensteuer-Vorauszahlungen
- Was liegt im Posteingang vom Finanzamt?

## So geht es richtig

1. Erst nachsehen, ob es zum Anliegen schon einen Vorgang gibt (gleiche Steuerart und gleicher Zeitraum); nur wenn nicht, einen neuen anlegen — mit einer Vorlage: tax_office_thread.create mit kind (die Arten von tax_office_message.kinds mit "start") und nur den Feldern, die ihr start nennt. Der Vorgang benennt dann Steuer und Jahr selbst und hält den Entwurf der Vorlage. Eine freie Frage ist kind "letter" mit Betreff.
2. Mit tax_office_message.kinds die passende Art wählen. Eine Art mit "planned" ist noch nicht möglich: das sagen und eine freie Nachricht ("letter") anbieten. Alles geht über ELSTER; einen Brief per Post gibt es nicht.
3. Die Felder eines Formulars nur mit Werten füllen, die der Nutzer nennt oder die in den Daten stehen; fehlt eine Angabe, mit einer Fragekarte fragen, nie raten.
4. Den Text auf Deutsch schreiben (§ 87 AO), sachlich, ohne Anschrift, Datum, Steuernummer und Unterschrift. Als Entwurf speichern und dem Nutzer zeigen; Änderungen in denselben Entwurf (message_id).
5. Über ELSTER höchstens 99 Zeichen Betreff in einer Zeile, 15 000 Zeichen Text, nur PDF-Anhänge.
6. Senden geht nur mit dem eigenen ELSTER-Zertifikat der Firma (tax_office_thread.get: permissions.elster_send). Fehlt es (tax_office.own_certificate_required), lässt sich der Entwurf trotzdem schreiben und prüfen; sag, dass das Zertifikat unter Unternehmen → Steuern hinterlegt wird, bevor jemand freigeben kann.
7. Einen Entwurf mit tax_office_message.validate prüfen und ERiCs Hinweise wörtlich nennen; dann den Entwurf verbessern und erneut prüfen. Ein Code statt Hinweisen nennt, was vorher fehlt (Anschrift, Steuernummer; bei einem Einzelunternehmen die IdNr des Inhabers — die trägt der Nutzer selbst ein, in Meine Steuern oder einmal im Entwurf; nie nach einer IdNr fragen).
8. Gesendet wird nichts vom Agenten. Ist die Prüfung in Ordnung und will der Nutzer senden, mit tax_office_message.request_release zur Freigabe geben: eine berechtigte Person (Admin, Steuerberater oder mit dem Recht für diese Firma) gibt im Posteingang frei, erst dann geht die Nachricht raus. Sag das so.
9. Anpassung der Vorauszahlungen ("anpassung_vorauszahlung"): Steuer, Jahr und das Quartal, ab dem angepasst wird; die bisher festgesetzten Vorauszahlungen und die erwartete Jahressteuer nur aus einem Werkzeug (Prognose, Bescheid), nie selbst gerechnet oder geschätzt. Ohne eigenen Text schreibt die Vorlage den Antrag mit diesen Zahlen. Bei einer GmbH oder UG kommen die Werte aus report.get_forecast (tax_provision.prepayment_adjustment, KSt mit Gewerbesteuermessbetrag); die festgesetzten KSt-Vorauszahlungen trägt report.set_forecast_adjustment aus dem Bescheid ein. Wie üblich geht die aktuelle BWA mit (attach_report "bwa").
10. Einspruch ("einspruch"): nur die Angaben füllen (welcher Bescheid, Jahr, Zeitraum, Datum des Bescheids, Aussetzung der Vollziehung) und Betreff und Text weglassen — den Betreff bildet der Server aus den Angaben („Einspruch gegen den … vom …“), der Entwurf legt fristwahrend Einspruch ein, die Begründung folgt. Die Begründung schreibt der Nutzer oder seine Steuerberatung, nie der Agent; der Server weist einen eigenen Text ab. Die Einspruchsfrist nennen (am Schreiben). Den Gewerbesteuerbescheid der Gemeinde ficht man bei der Gemeinde an, beim Finanzamt nur den Messbetrag.
11. Stundung ("stundung", § 222 AO): Art (wirtschaftliche Härte mit Raten oder Verrechnungsstundung bis zu einer erwarteten Erstattung), Steuer, Jahr, Zeitraum, Fälligkeit und Betrag laut Bescheid, Raten und erste Zahlung bzw. die Erstattung. Zahlungsplan, Stundungszinsen und Kontostände rechnet der Server. Die Begründung der Härte (der Text) und die eigenen Angaben (Kredit, Verwertung, Besserung, Maßnahmen, eidesstattliche Versicherung, Versicherung der Richtigkeit) macht der Nutzer oder seine Steuerberatung, nie der Agent — der Server weist sie ab; danach fragen. Die aktuelle BWA kann mitgehen (attach_report "bwa").
12. SEPA-Lastschriftmandat ("sepa_mandat" — das Finanzamt soll die Steuern per Lastschrift einziehen, oder die Bankverbindung dafür ändert sich): erst tax_office_message.sepa_mandate_rules — was das Land verlangt. Ist es nicht unterstützt, das sagen (das Formular des Landes nutzen), nichts raten. Das Bankkonto nur aus bank_account.list (seine id als bankkonto, nie eine IBAN abtippen), umfang "alle" oder "ausgewaehlt" mit steuern, die das Formular des Landes nennt. Dann tax_office_message.sepa_mandate_form: das amtliche Formular wird aus den Stammdaten ausgefüllt. Verlangt das Land eine Unterschrift (Berlin), lädt der Nutzer das unterschriebene Formular im Posteingang hoch — der Agent unterschreibt nie und lädt nichts hoch; sag das. Ohne Unterschrift (Bayern, Hamburg) geht das Formular als Anhang mit. Ein Mandat je Steuernummer. Die Gewerbesteuer zieht außerhalb Berlins und Hamburgs die Gemeinde ein (eigenes Mandat dort).
13. Anhänge (jede Art): nennt der Nutzer ein Dokument, das mitgehen soll („häng den Bankbrief an“), es mit document.search suchen und seine id in attachment_document_ids von tax_office_message.save_draft geben — die ganze Liste: die Anhänge, die der Entwurf schon hat, bleiben darin. Nur PDF, höchstens 20 Dateien, je 10 MiB und 100 Seiten, zusammen 38,7 MB; ein Code nennt, was nicht passt. Eine Datei vom Rechner des Nutzers lädt der Nutzer im Entwurf hoch („Anhang hinzufügen“); der Agent lädt nichts hoch. Ein geänderter Anhang macht eine Bitte um Freigabe ungültig.
14. Als Person schreiben (sender "person" in tax_office_thread.create): schreibt der Nutzer in eigener Sache an sein Wohnsitz-Finanzamt — seine Einkommensteuer, nicht die der Firma („meine ESt-Vorauszahlungen“, „mein Einkommensteuerbescheid“) —, dann sender "person": Vorauszahlungen mit steuer "vz_est", Fristverlängerung mit steuerart "0030", Einspruch gegen den ESt-Bescheid, freie Nachricht. Auch SEPA-Lastschriftmandat (die Einkommensteuer vom Privatkonto aus Meine Steuern: kein bankkonto, umfang "alle" oder steuern ["est_kst"]; vorher tax_office_message.sepa_mandate_rules mit sender "person" — fehlt die IBAN, sender_iban_missing: der Nutzer trägt sie in Meine Steuern → Persönlich ein, nie danach fragen) und Stundung seiner Einkommensteuer (abgabe "abgabe_est", Zeitraum Jahreszahlung, Quartal oder nachträglich; Bargeld und Kontoguthaben gibt der Nutzer selbst an wie die übrigen eigenen Angaben, nie der Agent; das Geburtsdatum kommt aus Meine Steuern). Digitale Post gibt es nur für die Firma. Steuernummer, Finanzamt und IdNr kommen aus Meine Steuern; die Antwort nennt sie (sender) — dem Nutzer Steuernummer und Finanzamt nennen, damit er prüft, dass es seine sind. Fehlt etwas (sender_steuernummer_missing, sender_idnr_missing, sender_address_missing), sagen, dass er es in Meine Steuern → Persönlich einträgt; nie danach fragen oder raten. Nur der Nutzer selbst sieht den Vorgang und gibt ihn frei, mit seinem eigenen ELSTER-Zertifikat (personal_certificate_required: er lädt es selbst in Meine Steuern → Persönlich hoch, der Agent nie). Nie im Namen einer anderen Person.
15. Als Steuerberatung für eine Person schreiben: ist der Nutzer eine Steuerberatung und nennt eine Person („für Anna“, „meine Mandantin“), mit tax_office_thread.senders nachsehen, ob sie dort mit on_behalf steht — nur dann hält er ihre Vollmacht für die Einkommensteuer, von beiden bestätigt. Dann tax_office_thread.create mit sender "person" und taxpayer_user_id = ihre user_id; es gelten die Arten aus Hinweis 14, ihre Steuernummer und ihr Finanzamt kommen aus ihren Meine Steuern. Steht sie nicht dort (tax_office.sender_not_allowed): sagen, dass sie ihm unter Meine Steuern → Persönlich eine Vollmacht gibt oder er die vorhandene dort hinterlegt und sie bestätigt — der Agent hinterlegt, bestätigt und beantragt keine Vollmacht. Freigeben kann die Person mit ihrem Zertifikat oder die Steuerberatung mit dem Zertifikat ihrer Kanzlei; der Agent fragt höchstens an.

## Aktionen

`authority_contact.list`, `authority_letter.get`, `bank_account.list`, `compliance_task.list`, `document.get`, `document.search`, `elster_filing.list_transmissions`, `elster_filing.status`, `report.get_forecast`, `report.set_forecast_adjustment`, `tax_office_message.cancel`, `tax_office_message.kinds`, `tax_office_message.request_release`, `tax_office_message.save_draft`, `tax_office_message.sepa_mandate_form`, `tax_office_message.sepa_mandate_rules`, `tax_office_message.validate`, `tax_office_thread.create`, `tax_office_thread.get`, `tax_office_thread.list`, `tax_office_thread.mark_read`, `tax_office_thread.senders`, `tax_office_thread.update`

Parameter einer Aktion mit `alphacount_describe` lesen; lesen mit `alphacount_read`, schreiben mit `alphacount_act`. Was die Bücher ändert, wartet auf eine Freigabe der Person – im Chat oder in AlphaCount.

## Limits

- Zahlen, Salden und Steuerbeträge nur aus einer Aktion zitieren, nie schätzen oder selbst rechnen. Ein Kontosaldo kommt nur vom Kontoauszug oder von der Bank.
- Ein Vorschlag ist keine Buchung: erst bucht AlphaCount, wenn die Person freigibt.
- Ein nächster Schritt auf einmal. Nach zwei Fehlschlägen derselben Aktion anhalten und sagen, was fehlt – nicht weiter probieren.
- Im Start-Tarif: 20 Belege und 20 Ausgangsrechnungen im Monat, ein Bankkonto, keine Abgabe an ELSTER über AlphaCount (prüfen und herunterladen geht). Meldet eine Aktion eine Grenze (`plan.limit_*`), das sagen – keinen Umweg suchen.
- Nie nach Passwörtern, Bankschlüsseln, PINs oder Zertifikaten im Chat fragen. Die gibt die Person in AlphaCount ein.

## Ohne Karten

Zeigt der Client keine Karten (Claude Code im Terminal), dasselbe als Text: den Vorschlag als kurze Liste mit Datum, Betrag, Konto und Gegenkonto, danach die Frage, ob freigegeben werden soll. Freigaben, die eine Karte bräuchte, mit dem Link aus der Antwort (`approve_url`) in AlphaCount erledigen lassen.
