## 1. Informieren

### Welches Problem soll die Datenbank lösen?
Bei uns landen alle Anfragen an die IT-Abteilung per E-Mail. Dadurch gehen viele Anliegen unter, und man sieht nicht, wer gerade was bearbeitet oder wie dringend etwas ist. Deshalb wollen wir ein zentrales Ticketportal, in dem jede Anfrage als Ticket gespeichert und bis zum Abschluss verfolgt wird.

### Welche Daten liegen vor und welche werden zusätzlich benötigt?
Aus den E-Mails haben wir bisher nur den Absender, den Betreff, die Beschreibung des Problems und das Datum.
Zusätzlich brauchen wir für jedes Ticket:
- den Typ (Störung oder Anfrage)
- die Kategorie (z. B. Hardware oder Netzwerk)
- die Priorität
- den Status
- den zuständigen IT-Mitarbeiter
- das Datum, an dem das Ticket geschlossen wurde

### Wer soll die Datenbank nutzen?
- Mitarbeiter: erstellen Tickets und sehen ihre eigenen Tickets
- IT-Mitarbeiter: bearbeiten die Tickets, ändern Status und Priorität und weisen sich Tickets zu

### Was soll mit den Daten geschehen?
Folgende Auswertungen sind geplant:
- alle offenen Tickets, sortiert nach Priorität
- alle Tickets eines bestimmten Mitarbeiters bzw. IT-Mitarbeiters
- Anzahl der Tickets pro Kategorie
- durchschnittliche Bearbeitungsdauer eines Tickets

---

## 2. Planen

### Tabellen, Attribute und Datentypen

**ticket**

| Attribut         | Datentyp     | Bemerkung                            |
| ---------------- | ------------ | ------------------------------------ |
| ticket_id        | INT          | Primärschlüssel, AUTO_INCREMENT      |
| title            | VARCHAR(100) | kurzer Betreff                       |
| description      | TEXT         | genaue Beschreibung des Problems     |
| type_id          | INT          | Fremdschlüssel auf ticket_type       |
| category_id      | INT          | Fremdschlüssel auf category          |
| state_id         | INT          | Fremdschlüssel auf state             |
| priority_id      | INT          | Fremdschlüssel auf priority          |
| caller_id        | INT          | Fremdschlüssel auf users (Melder)    |
| assigned_user_id | INT          | Fremdschlüssel auf users, darf leer sein |
| created_at       | DATETIME     | Erstellungsdatum                     |
| closed_at        | DATETIME     | Abschlussdatum, darf leer sein       |
*VARCHAR(100) begrenzt die Zeichen-Obergrenze

**users**

| Attribut   | Datentyp     | Bemerkung                       |
| ---------- | ------------ | ------------------------------- |
| user_id    | INT          | Primärschlüssel, AUTO_INCREMENT |
| first_name | VARCHAR(50)  |                                 |
| last_name  | VARCHAR(50)  |                                 |
| email      | VARCHAR(100) |                                 |
| role_id    | INT          | Fremdschlüssel auf role         |

**Wertetabellen**

Die folgenden Tabellen bestehen jeweils nur aus einer ID (INT, Primärschlüssel) und einem Namen (VARCHAR(30)):

| Tabelle     | Werte                                  |
| ----------- | -------------------------------------- |
| ticket_type | incident, request                      |
| category    | hardware, software, network, permissions |
| state       | new, in progress, on hold, closed      |
| priority    | critical, high, medium, low            |
| role        | employee, it                           |

### Werden die Daten atomar erfasst?
Ja, da in jedem Feld nur noch ein Wert steht und alle Attribute in einzelnen Tabellen aufgeteilt ist.
### Beziehungen und Kardinalitäten
Alle Beziehungen sind 1:n:
- Ein Benutzer kann mehrere Tickets erstellen, jedes Ticket hat genau einen Melder.
- Ein IT-Mitarbeiter kann mehrere Tickets bearbeiten, ein Ticket hat höchstens einen Bearbeiter (am Anfang noch keinen).
- Eine Rolle kann mehrere Benutzer haben, jeder Benutzer hat genau eine Rolle.
- Ein Typ, eine Kategorie, ein Status und eine Priorität können jeweils zu vielen Tickets gehören, jedes Ticket hat aber genau einen davon.

Zwischen **users** und **ticket** gibt es also zwei Beziehungen: einmal als Melder und einmal als Bearbeiter. Dafür brauchen wir keine eigenen Tabellen, sondern nur zwei Fremdschlüssel in der Tabelle **ticket**.

```mermaid
erDiagram
    ROLE ||--o{ USERS : hat
    USERS ||--o{ TICKET : meldet
    USERS |o--o{ TICKET : bearbeitet
    TICKET_TYPE ||--o{ TICKET : hat
    CATEGORY ||--o{ TICKET : hat
    STATE ||--o{ TICKET : hat
    PRIORITY ||--o{ TICKET : hat
```

### Primär- und Fremdschlüssel
- <u>Primärschlüssel</u>: ticket_id, user_id, type_id, category_id, state_id, priority_id, role_id
- *Fremdschlüssel* in ticket: type_id, category_id, state_id, priority_id, caller_id, assigned_user_id
- *Fremdschlüssel* in users: role_id

Relationales Modell:
- **ticket** (<u>ticket_id</u>, title, description, *type_id*, *category_id*, *state_id*, *priority_id*, *caller_id*, *assigned_user_id*, created_at, closed_at)
- **users** (<u>user_id</u>, first_name, last_name, email, *role_id*)
- **ticket_type** (<u>type_id</u>, name)
- **category** (<u>category_id</u>, name)
- **state** (<u>state_id</u>, name)
- **priority** (<u>priority_id</u>, name)
- **role** (<u>role_id</u>, name)

### Welche Daten müssen eingegeben und welche können berechnet werden?
Eingegeben werden Titel, Beschreibung, Typ und Kategorie beim Erstellen eines Tickets. Status, Priorität und Bearbeiter werden von der IT gesetzt. 
Die Benutzerdaten werden einmalig angelegt.

Automatisch gesetzt werden die IDs, das Erstellungsdatum und der Melder (der Benutzer, der gerade angemeldet ist). 
Neue Tickets bekommen automatisch den Status „new“.

Berechnet und nicht gespeichert werden die Bearbeitungsdauer (closed_at minus created_at) und die Anzahl der Tickets pro Kategorie.

### Wie vermeiden wir Mehrfachspeicherung und widersprüchliche Daten?
Werte wie Kategorie, Status oder Priorität stehen nur einmal in ihrer eigenen Tabelle. Im Ticket wird nur die ID gespeichert. So kann es keine Schreibfehler wie „Netzwerk“ und „network“ nebeneinander geben, und eine Änderung muss nur an einer Stelle gemacht werden. Auch die Benutzerdaten stehen nur in der Tabelle users. Durch die Fremdschlüssel kann ein Ticket außerdem nur auf Benutzer oder Kategorien verweisen, die es wirklich gibt.

### Brauchen Benutzer unterschiedliche Zugriffsrechte?
Ja, wir haben zwei Rollen:
- employee: darf Tickets erstellen und nur die eigenen Tickets sehen
- it: darf alle Tickets sehen und bearbeiten, also Status, Priorität und Bearbeiter ändern

### Sind zusätzliche Attribute für Sortierungen nötig?
Ja, created_at, damit man die Tickets nach Alter sortieren kann. Für die Sortierung nach Priorität legen wir die Prioritäten in der richtigen Reihenfolge an (critical = 1, high = 2, medium = 3, low = 4). Dann kann man einfach nach priority_id sortieren und braucht kein zusätzliches Feld.

---

## 3. Entscheiden

### Ziel
Alle IT-Anfragen sollen an einer Stelle gesammelt werden, damit nichts mehr verloren geht und jederzeit klar ist, wer ein Ticket bearbeitet und wie der Stand ist.

### Wahl des Datenbanksystems
Wir verwenden MySQL. Unsere Daten lassen sich gut in Tabellen darstellen und über Schlüssel verbinden, deshalb passt eine relationale Datenbank. MySQL ist kostenlos, unterstützt Fremdschlüssel und Benutzerrechte und kann von mehreren Personen gleichzeitig benutzt werden. 
### Wichtige Entwurfsentscheidungen
- Typ, Kategorie, Status, Priorität und Rolle werden als eigene Tabellen angelegt und nicht als freier Text gespeichert.
- Es gibt nur eine Benutzertabelle für alle. Ob jemand normaler Mitarbeiter oder IT-Mitarbeiter ist, entscheidet die Rolle.
- Melder und Bearbeiter sind zwei Fremdschlüssel in der Tabelle ticket.
- Werte, die man berechnen kann, wie die Bearbeitungsdauer, werden nicht gespeichert.

### Vorgesehene Auswertungen
- offene Tickets, sortiert nach Priorität und Alter
- Tickets eines bestimmten Mitarbeiters oder IT-Mitarbeiters
- Anzahl der Tickets pro Kategorie
- durchschnittliche Bearbeitungsdauer der geschlossenen Tickets

### Umsetzungsplanung
1. Grobkonzept abgeben
2. Datenbank und Tabellen in MySQL anlegen
3. Wertetabellen befüllen (Typen, Kategorien, Status, Prioritäten, Rollen)
4. Testdaten eintragen (einige Benutzer und Tickets)
5. Abfragen für die Auswertungen schreiben und testen
6. Benutzerrechte einrichten
7. Dokumentation erstellen
