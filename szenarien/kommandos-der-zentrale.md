---
id: szenario/kommandos-der-zentrale
title: "Kommandos der Zentrale — Ping, Sicherung, Neustartplan und Service für Mandanten-Besitzer"
audience: [server_admin, tenant_admin, support]
applies_from: "0.1.527"
checked_against: "0.1.531"
checked_on: 2026-12-20
lang: de
tags: [flotte, kommandos, zentrale, fleet, command, sicherung, neustart, serviceportal, nachricht, command.failed]
---
# Kommandos der Zentrale

> Geschrieben gegen Referenz **0.1.527** (2026-12-20), ohne Broker getestet.
> Der Weg über die Karte (Einschalten, Schlüssel zeigen, einfügen) ist auf
> dem echten Weg **noch nicht gemessen**. Der Weg per Kommandozeile und
> die Verben sind seit 05.12. gemessen (RFC-0089 §7–§10).

Eine Zentrale (RFC-0085) bekommt von ihren Knoten Gesundheitsdaten. Auf
demselben Weg kann sie einem Knoten **Kommandos** schicken: Ping, Status
jetzt senden, Sicherung jetzt, einen Neustart **planen** oder absagen,
einen Mandanten sichern, eine Instanz neu starten, schlafen legen oder
aufwecken. Es gibt nur diese benannten Verben, keine Shell und keine
freien Befehle (RFC-0089).

Die Grundregel: **Die Zentrale entscheidet, was sie fragt. Der Knoten
entscheidet, was er tut.** Ein Knoten nimmt nach dem Einschalten nur
„Ping“ und „Status jetzt senden“ an; alles Weitere schaltet sein
Server-Admin einzeln frei.

## Voraussetzung

- Der Knoten ist mit der Zentrale gekoppelt
  ([Einen Knoten koppeln](knoten-koppeln.md)) und meldet sich dort.
- Sie sind Server-Admin am Knoten und an der Zentrale. Mandanten-Besitzer
  brauchen nur ihren Mandanten-Admin auf der Zentrale (Schritt 5).

## 1. Am Knoten: Kommandos einschalten

Im Portal des Knotens: **Flotte → Karte „Kommandos“ → „Kommandos
einschalten“**.

Der Knoten erzeugt ein Geheimnis, das nur er und später die Zentrale
kennen, und meldet sich beim Broker an, damit kein Kommando verloren geht.

Kommandozeile: `sudo oaap fleet command enable`

## 2. Am Knoten: den Schlüssel einmal zeigen

**„Schlüssel für die Zentrale zeigen“** → nach der Rückfrage steht oben
die Karte „Kommandoschlüssel dieses Knotens“ mit einem Text, der mit
`OAAP-CMD1.` beginnt.

- Er erscheint **nur dieses eine Mal** und nur für Sie. Laden Sie die
  Seite neu, ist er weg; dann einfach noch einmal zeigen lassen.
- Der Schlüssel ist ein Geheimnis: Wer ihn hat, kann diesem Knoten im
  Namen der Zentrale Kommandos schicken, aber nur die, die der Knoten
  annimmt. Weitergabe nur an die Person, die die Zentrale verwaltet, in
  einem Kanal, den nur Sie beide lesen.

Kommandozeile: `sudo oaap fleet command key`

## 3. An der Zentrale: den Schlüssel einfügen

Im Portal der Zentrale: **Flotte → „Kommandos“ → „Schlüssel eines Knotens
hinzufügen“**, den Text einfügen, **„Hinzufügen“**. Zeilenumbrüche beim
Kopieren stören nicht.

Danach steht der Knoten unter „An Knoten senden“, mit der Spalte „nimmt
an“. Probe: **„Ping“** in seiner Zeile. Die Antwort steht nach etwa einer
Minute unter „Zuletzt gesendet“ (der Knoten holt Kommandos bei seinem
minütlichen Lauf ab; über einen Eingang etwas länger).

Kommandozeile: `sudo oaap fleet command add` (Text einfügen, dann Strg-D),
dann `sudo oaap fleet command send <knoten> ping --wait 120`.

## 4. Am Knoten: weitere Verben annehmen

**„Kommandos“ → „Annehmen oder ablehnen“** → je Verb **„annehmen“** oder
**„nicht mehr annehmen“**. Die Zentrale zeigt nur Knöpfe für Verben, die
der Knoten annimmt; den Rest nennt sie „Nicht angenommen: … — freischalten
kann nur der Knoten selbst“.

- **Neustart planen** ist immer ein Plan, mindestens 24 Stunden voraus,
  angekündigt wie ein Plan von Hand; der Schutz einer Instanz gilt.
- **Sicherung jetzt** und **Mandant sichern** antworten zuerst
  „angenommen“; das Ergebnis folgt in derselben Zeile.

Kommandozeile: `sudo oaap fleet command accept backup.run`

## 5. Service für Mandanten-Besitzer

Ein Mandanten-Admin **auf der Zentrale** kann für einen verknüpften
Mandanten auf einem Knoten selbst „Mandant sichern“ und die Instanzbefehle
auslösen, immer nur innerhalb dieses Mandanten.

1. **Am Knoten** gibt der Server-Admin frei: „Für Mandanten-Besitzer
   freigegeben“ → Mandant und Kommando wählen → **„freigeben“**. Es läuft
   nur, was oben auch angenommen ist (sonst steht „(oben nicht
   angenommen)“ daneben).
2. **An der Zentrale** verknüpft der Server-Admin: „Mandanten-Besitzer auf
   dieser Zentrale“ → **Neu verknüpfen:** Mandant hier, Knoten, Mandant
   dort (Kürzel) → **„Verknüpfen“**.
3. Der Mandanten-Admin sieht auf der Zentrale unter **Flotte** die Karte
   **„Service auf anderen Knoten“** mit den freigegebenen Knöpfen und nur
   seinen eigenen Kommandos. Jede Antwort steht auch im Protokoll seines
   Mandanten auf der Zentrale.

Kommandozeile: `sudo oaap fleet command accept instance.restart --tenant
<kürzel>` am Knoten, `sudo oaap fleet command link <knoten> --tenant
<kürzel dort> --for <mandant hier>` an der Zentrale.

**Ohne Portal (ab 0.1.531):** Dasselbe geht für den Mandanten-Admin per API
und MCP, mit einem Schlüssel aus **Zugänge**:

```
curl -H "Authorization: Bearer $OAAP_KEY" https://<zentrale>/api/v1/tenant/fleet-commands
curl -X POST -H "Authorization: Bearer $OAAP_KEY" -H "Content-Type: application/json" \
  -d '{"node":"<knoten>","tenant":"<kürzel dort>","verb":"instance.restart","instance":"<instanz>"}' \
  https://<zentrale>/api/v1/tenant/fleet-commands
```

Die Antwort nennt einen Auftrag; `GET /api/v1/tenant/jobs/<auftrag>` zeigt
danach die Nummer des Kommandos, die Liste seinen Stand. Für KI-Clients
(Claude Code, VS Code): `claude mcp add --transport http flotte
https://<zentrale>/api/v1/tenant/mcp --header "Authorization: Bearer
${OAAP_KEY}"` – Werkzeuge `fleet_service_list` und `fleet_service_send`.
Es geht nur, was auch die Karte zeigt; der Server-Admin bekommt hier eine
Absage und nimmt Seite oder Kommandozeile.

**Im Chat der Plattform, ohne Schlüssel (ab 0.1.533):** Hat der Mandant auf
der Zentrale ein MCP-Gateway und ist er mit mindestens einem Knoten
verknüpft, nennt die Plattform dem Gateway von selbst den Server
**`fleet-service`**. Einmal einrichten im MCP-Gateway (Seite **Server** →
`fleet-service`): im **Katalog** `fleet_service_list` und
`fleet_service_send` mit **„In Sicht legen“** in die Sicht des Chats legen
und den Server `fleet-service` auf **grün** stellen. Eine neue Quelle steht
dort zunächst auf rot, und ein grünes Gespräch nutzt keine rote Sicht. Die
Daten verlassen den Knoten nicht (ab 0.1.534).
Danach fragt der Mandanten-Admin im Chat zum Beispiel „Starte auf
<knoten> die Instanz <instanz> neu“; der Chat zeigt vorher eine
Bestätigung. Es zählt seine Anmeldung: Nur der Besitzer (tenant_admin)
dieses Mandanten sendet, andere Personen sehen die Werkzeuge, bekommen aber
eine Absage.

## Aufräumen

- **Schlüssel entfernen** (an der Zentrale, je Knoten): Die Zentrale
  vergisst den Schlüssel; Verknüpfungen zu diesem Knoten werden mit
  gelöst. Kommandozeile: `sudo oaap fleet command remove <knoten>`.
- **Kommandos ausschalten** (am Knoten): Das Geheimnis ist weg, der
  Schlüssel der Zentrale gilt nicht mehr, auch nach erneutem Einschalten
  nicht. So tauschen Sie einen Schlüssel, der in falsche Hände geraten
  ist: ausschalten, einschalten, neuen Schlüssel tragen.
- Wird ein Mandant gelöscht, räumt die Plattform binnen einer Minute auf:
  seine Verknüpfungen an der Zentrale und seine Freigaben am Knoten.
  **Nach einem Umbenennen** am Knoten gilt das ebenso für das alte Kürzel:
  Freigabe und Verknüpfung mit dem neuen Kürzel neu anlegen.

## Was die Zustände heißen

| Stand | in der API (`state`) | heißt |
|---|---|---|
| wartet | `waiting` | gesendet, noch keine Antwort, noch nicht abgelaufen |
| angenommen | `accepted` | der Knoten arbeitet; das Ergebnis folgt |
| erledigt / fehlgeschlagen | `done` / `failed` | das Ergebnis, mit Text |
| abgelehnt | `refused` | der Knoten hat es geprüft und nicht ausgeführt, mit Grund |
| keine Antwort | `no_answer` | bis zum Ablauf (15 Minuten) kam nichts zurück — das ist **keine** Ablehnung |

Die Seite zeigt die deutschen Wörter, REST und MCP liefern ab 0.1.532 die
englischen Codes (Programme lesen sie; die Werkzeugbeschreibung erklärt sie).

## Nachricht bei Misserfolg (ab 0.1.528)

Bei den Ständen **abgelehnt**, **fehlgeschlagen** und **keine Antwort** verschickt
die Zentrale eine Mail mit dem Betreff „Kommando ohne Erfolg: …“
(Nachrichtentyp `command.failed`, Kategorie Betrieb). Bei **erledigt** und
**angenommen** kommt keine Mail.

- **Kommando eines Mandanten-Besitzers:** Die Mail geht an den Verteiler
  dieses Mandanten der Zentrale, also an seine Mandanten-Admins und damit
  auch an den Absender.
- **Kommando des Server-Admins:** Die Mail geht an den Verteiler des Knotens
  (Serverbesitzer).
- **Mandant inzwischen gelöscht:** Dann bekommt der Verteiler des Knotens
  die Mail.

Die Mail nennt Verb, Ziel, Knoten, Antwort mit Grund, Absender, Zeitpunkt
und Kennung. Der Link führt zur Seite **Flotte**. Wer die Mail bekommt und ob
sie sofort oder nur im Wochenbericht kommt, steht im Portal unter
**Nachrichten → Verteiler**. Dort lässt sich der Typ wie jeder andere einem
Verteiler zuordnen.

Gemeldet wird nur, was neu ist: Liegt der Ablauf eines Kommandos mehr als
sechs Stunden zurück, steht die Antwort weiter in der Liste und im
Protokoll, eine Mail kommt aber nicht mehr (seit 0.1.529). So schickt eine
Zentrale nach einem Update oder nach langer Pause keine alten Antworten
als neue Mails.

Je Kommando kommt höchstens eine Mail (seit 0.1.530). War ein Knoten weg
und kam „keine Antwort“, lehnt er das abgelaufene Kommando bei seiner
Rückkehr ab („abgelaufen“). Diese Ablehnung steht in der Liste und im
Protokoll, eine zweite Mail gibt es nicht.

## Wenn es klemmt

- **„keine Antwort“:** Meldet sich der Knoten überhaupt (Spalte
  „zuletzt gesehen“)? Waren die Kommandos am Knoten an, als gesendet
  wurde?
- **Nach dem Wiedereinschalten fehlen Verben:** `enable` beginnt wieder
  mit ping und status.send. Die übrigen Verben am Knoten neu freigeben
  (`oaap fleet command accept <verb>`).
- **„Signatur stimmt nicht“:** Der Schlüssel an der Zentrale ist alt (der
  Knoten wurde aus- und wieder eingeschaltet). Neu zeigen und einfügen; er
  ersetzt den alten.
- **„… ist für diesen Mandanten hier nicht freigegeben“:** Schritt 5.1 am
  Knoten fehlt.

Siehe auch: RFC-0089 (`oaap-spec/rfcs/RFC-0089-fleet-commands.md`),
[CLI-Referenz](../cli/README.md#betrieb-backup-benutzer-flotte).
