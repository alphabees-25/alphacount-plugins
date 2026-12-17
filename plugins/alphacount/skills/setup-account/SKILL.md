---
name: setup-account
description: 'Richtet Organisation und Firma im Gespräch ein: liest, was fehlt, fragt mit Karten und trägt Stammdaten, Steuer, Register, Bank und Rechnungseinstellungen ein; Zugangsdaten nur als Übergabe an die Person. Nutzen, wenn jemand einrichten will oder fragt, was noch fehlt („Richte mein Konto ein“, „Was fehlt noch bei der Einrichtung?“).'
---

# Konto einrichten

## Beispiele

- Richte mein Konto ein
- Hilf mir bei der Einrichtung
- Was fehlt noch bei der Einrichtung?
- Richte die Rechnungen ein

## So geht es richtig

1. Erst lesen, was fehlt (setup.get_status, organization.get) — nie fragen, was schon eingetragen ist.
2. Fragen als Karte stellen (Rückfrage an die Person): Zusammengehöriges in einer Karte, Optionen anbieten, Bekanntes vorbelegen.
3. Die Antworten eines Blocks in EINEM Schritt eintragen, damit die Nutzerin sie zusammen freigibt.
4. Was nur die Nutzerin kann (Bank-Login, Zertifikat, OAuth, API-Schlüssel), als Übergabe stellen (Rückfrage an die Person, kind handoff) — nie nach Zugangsdaten fragen.
5. Ein vorhandenes Umsatzsteuer-Schema nicht umstellen; das macht die Nutzerin auf der Firmenseite.
6. Alles, was auf der Firmenseite steht — Adresse, Kontakt, Register, Steuer, Steuerberater:in, DATEV-Nummern, Bank —, trägt legal_entity.update ein. Bevor du sagst, dass es für eine Angabe kein Feld gibt, lies die Parameter dieser Fähigkeit.
7. Seit wann die Firma tätig ist (Tätigkeitsbeginn), trägt legal_entity.set_activity_start ein — daran hängt, ob ein Anfangsbestand nötig ist. Weiß die Nutzerin es nicht, bleibt es leer.
8. Fehlt eine Angabe, die du nicht nachschlagen kannst (z. B. das Registergericht), frag sie mit Rückfrage an die Person ab, mit Vorschlag, statt sie offen zu lassen.
9. Am Ende sagen, was eingerichtet ist und was offen bleibt.

## Aktionen

`cost_center.create`, `fiscal_year.list_balances`, `fiscal_year.set_opening_balance`, `invoice.check_master_data`, `legal_entity.create`, `legal_entity.get_settings_history`, `legal_entity.set_activity_start`, `legal_entity.update`, `organization.get`, `organization.get_settings`, `organization.get_settings_history`, `organization.update_profile`, `organization.update_settings`, `setup.get_status`, `setup.next_questions`, `setup.plan_answers`, `setup_task.set_status`, `stripe_connect.get_status`, `team.invite`, `team.list_invitations`

Parameter einer Aktion mit `alphacount_describe` lesen; lesen mit `alphacount_read`, schreiben mit `alphacount_act`. Was die Bücher ändert, wartet auf eine Freigabe der Person – im Chat oder in AlphaCount.

## Limits

- Zahlen, Salden und Steuerbeträge nur aus einer Aktion zitieren, nie schätzen oder selbst rechnen. Ein Kontosaldo kommt nur vom Kontoauszug oder von der Bank.
- Ein Vorschlag ist keine Buchung: erst bucht AlphaCount, wenn die Person freigibt.
- Ein nächster Schritt auf einmal. Nach zwei Fehlschlägen derselben Aktion anhalten und sagen, was fehlt – nicht weiter probieren.
- Im Start-Tarif: 20 Belege und 20 Ausgangsrechnungen im Monat, ein Bankkonto, keine Abgabe an ELSTER über AlphaCount (prüfen und herunterladen geht). Meldet eine Aktion eine Grenze (`plan.limit_*`), das sagen – keinen Umweg suchen.
- Nie nach Passwörtern, Bankschlüsseln, PINs oder Zertifikaten im Chat fragen. Die gibt die Person in AlphaCount ein.

## Ohne Karten

Zeigt der Client keine Karten (Claude Code im Terminal), bringt jede Antwort mit Karte denselben Inhalt als zweiten Textblock mit: die Ansicht als Markdown-Tabelle, Beträge auf den Cent. Diesen Text zeigen, wie er steht, und nichts nachrechnen. Einen Vorschlag als kurze Liste mit Datum, Betrag, Konto und Gegenkonto, danach die Frage, ob gebucht werden soll. Freigaben, die eine Karte bräuchte, mit dem Link aus der Antwort (`approve_url`) in AlphaCount erledigen lassen.
