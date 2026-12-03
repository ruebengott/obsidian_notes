%%
Aufgabenstellung (wird im PDF-Export nicht angezeigt):
![[Pasted image 20261202100308.png]]
%%

# Projektdokumentation: Lumotix – ein minimalistisches Ticketsystem

| | |
|---|---|
| **Projekt** | Lumotix – Datenbank für ein IT-Ticketportal |
| **Team** | Moritz Holst & Lukas Brüggert |
| **Lernfeld** | LF8 – Daten systemübergreifend bereitstellen (Datenbanken) |
| **Klasse / Lehrkraft** | _<ergänzen>_ |
| **Abgabe** | Abgabe 2 – Projektdokumentation, _<Datum ergänzen>_ |

---

## Inhaltsverzeichnis

1. Projektüberblick
2. Informieren
3. Planen und Entscheiden
4. Ausführen
5. Kontrollieren
6. Bewerten
7. Quellen und Hilfsmittel

---

## 1. Projektüberblick

### 1.1 Titel
**Lumotix** – ein minimalistisches Ticketsystem für IT-Anfragen

### 1.2 Team
| Name | Aufgaben im Projekt |
|---|---|
| Moritz Holst | _<ergänzen, z. B. Datenmodell, SQL-Umsetzung>_ |
| Lukas Brüggert | _<ergänzen, z. B. Testdaten, Abfragen, Dokumentation>_ |

### 1.3 Problemstellung
Alle Anfragen an die IT-Abteilung kommen bisher per E-Mail. Dadurch gehen Anliegen unter und nichts wird einheitlich dokumentiert. Außerdem sieht niemand, wer gerade welche Anfrage bearbeitet und wie dringend sie ist. Je mehr Anfragen eingehen, desto schwerer wird es, den Überblick zu behalten.

### 1.4 Zielsetzung
Wir entwickeln eine relationale Datenbank, die als Grundlage für ein zentrales Ticketportal dient. Sie soll Folgendes leisten:

- Jede IT-Anfrage wird als **Ticket** gespeichert und bis zum Abschluss verfolgt.
- Zu jedem Ticket ist erkennbar, **wer es gemeldet hat, wer es bearbeitet, wie dringend es ist und in welchem Status es sich befindet**.
- Es werden **nur die nötigsten personenbezogenen Daten** gespeichert (Datenminimierung).
- Typische **Auswertungen** sind möglich, z. B. offene Tickets nach Priorität oder die durchschnittliche Bearbeitungsdauer.

---

## 2. Informieren

### 2.1 Ausgangssituation
Die IT-Abteilung erhält täglich viele Anfragen per E-Mail. Daraus ergeben sich mehrere Probleme:

- Anfragen gehen im Postfach unter oder werden doppelt bearbeitet.
- Es ist nicht festgehalten, wer eine Anfrage übernommen hat.
- Dringende Störungen lassen sich nicht von normalen Anfragen unterscheiden.
- Es gibt keine Auswertungen, z. B. darüber, wie viele Anfragen es pro Bereich gibt oder wie lange die Bearbeitung dauert.

Deshalb soll ein Ticketportal eingeführt werden. Unser Projekt liefert die Datenbank dafür.

### 2.2 Vorhandene Daten
Aus den bisherigen E-Mails liegen nur folgende Daten vor:

- Absender
- Betreff
- Beschreibung des Problems
- Datum

### 2.3 Zusätzlicher Datenbedarf
Damit Tickets sinnvoll verwaltet werden können, brauchen wir zusätzlich:

| Information | Zweck |
|---|---|
| Typ (Störung / Anfrage) | Unterscheidung zwischen *incident* und *request* |
| Kategorie (z. B. Hardware, Netzwerk) | Zuordnung zum Fachbereich, Auswertung pro Kategorie |
| Priorität | Festlegen der Bearbeitungsreihenfolge |
| Status | Verfolgen des Bearbeitungsstands |
| Zuständiger IT-Mitarbeiter | Klare Verantwortlichkeit |
| Erstellungs- und Abschlussdatum | Sortierung nach Alter, Berechnung der Bearbeitungsdauer |

### 2.4 Nutzergruppen
| Rolle | Beschreibung | Rechte |
|---|---|---|
| **Mitarbeiter** (`employee`) | Meldet Probleme und Anfragen | Tickets erstellen, eigene Tickets einsehen |
| **IT-Mitarbeiter** (`it`) | Bearbeitet die Tickets | Alle Tickets einsehen, Status, Priorität und Bearbeiter ändern |

### 2.5 Anforderungen

**Funktionale Anforderungen**
- **F1:** Mitarbeiter können Tickets mit Titel, Beschreibung, Typ und Kategorie anlegen.
- **F2:** Neue Tickets erhalten automatisch den Status *new* und das aktuelle Erstellungsdatum.
- **F3:** IT-Mitarbeiter können Tickets sich selbst zuweisen und Status sowie Priorität ändern.
- **F4:** Mitarbeiter sehen nur ihre eigenen Tickets, IT-Mitarbeiter sehen alle.
- **F5:** Folgende Auswertungen sind möglich:
  - offene Tickets, sortiert nach Priorität und Alter
  - Tickets eines bestimmten (IT-)Mitarbeiters
  - Anzahl der Tickets pro Kategorie
  - durchschnittliche Bearbeitungsdauer der geschlossenen Tickets

**Nicht-funktionale Anforderungen**
- **N1 – Minimalismus:** Ein schlankes Datenmodell, das nur die nötigsten Tabellen und Attribute enthält.
- **N2 – Datenminimierung:** Es werden so wenig personenbezogene Daten wie möglich gespeichert (vgl. Art. 5 DSGVO). Pro Person sind das nur Vorname, Nachname, E-Mail-Adresse und Rolle.
- **N3 – Datenkonsistenz:** Keine Mehrfachspeicherung und keine widersprüchlichen Werte, abgesichert durch Normalisierung und Fremdschlüssel.
- **N4 – Mehrbenutzerbetrieb:** Mehrere Personen können gleichzeitig mit unterschiedlichen Rechten auf die Datenbank zugreifen.

---

## 3. Planen und Entscheiden

### 3.1 Grobkonzept
Das ausführliche Grobkonzept wurde mit **Abgabe 1** eingereicht. Kurz zusammengefasst:

- Im Mittelpunkt steht die Tabelle **ticket**.
- Alle Personen stehen in **einer** Tabelle **users**. Ob jemand Mitarbeiter oder IT-Mitarbeiter ist, legt die Rolle fest.
- Feste Auswahlwerte (Typ, Kategorie, Status, Priorität, Rolle) liegen in eigenen **Wertetabellen**.
- Die Auswertungen werden per SQL-Abfrage berechnet und nicht gespeichert.

### 3.2 Datenmodell

Wir haben uns für ein **relationales Datenmodell** entschieden.

#### Entity-Relationship-Diagramm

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

*Abbildung 1: ER-Diagramm des Ticketsystems.* Alle Beziehungen sind vom Typ 1:n. Zwischen **users** und **ticket** gibt es zwei Beziehungen: Ein Benutzer kann ein Ticket **melden** (genau ein Melder pro Ticket) und ein Ticket **bearbeiten** (höchstens ein Bearbeiter pro Ticket, bei neuen Tickets noch keiner).

#### Relationenschema
Primärschlüssel sind <u>unterstrichen</u>, Fremdschlüssel *kursiv*.

- **ticket** (<u>ticket_id</u>, title, description, *type_id*, *category_id*, *state_id*, *priority_id*, *caller_id*, *assigned_user_id*, created_at, closed_at)
- **users** (<u>user_id</u>, first_name, last_name, email, *role_id*)
- **ticket_type** (<u>type_id</u>, name)
- **category** (<u>category_id</u>, name)
- **state** (<u>state_id</u>, name)
- **priority** (<u>priority_id</u>, name)
- **role** (<u>role_id</u>, name)

#### Tabellen, Attribute und Datentypen

**Tabelle `ticket`**

| Attribut | Datentyp | Schlüssel | Bemerkung |
|---|---|---|---|
| ticket_id | INT | PK | AUTO_INCREMENT |
| title | VARCHAR(100) | | Kurzer Betreff, höchstens 100 Zeichen |
| description | TEXT | | Ausführliche Problembeschreibung |
| type_id | INT | FK → ticket_type | |
| category_id | INT | FK → category | |
| state_id | INT | FK → state | Standardwert: *new* |
| priority_id | INT | FK → priority | |
| caller_id | INT | FK → users | Melder |
| assigned_user_id | INT | FK → users | Bearbeiter, darf leer sein (NULL) |
| created_at | DATETIME | | Wird automatisch gesetzt |
| closed_at | DATETIME | | Abschlussdatum, darf leer sein (NULL) |

**Tabelle `users`**

| Attribut | Datentyp | Schlüssel | Bemerkung |
|---|---|---|---|
| user_id | INT | PK | AUTO_INCREMENT |
| first_name | VARCHAR(50) | | |
| last_name | VARCHAR(50) | | |
| email | VARCHAR(100) | | |
| role_id | INT | FK → role | |

**Wertetabellen**

Alle Wertetabellen haben denselben Aufbau: eine ID (INT, Primärschlüssel) und einen Namen (VARCHAR(30)).

| Tabelle | Werte |
|---|---|
| ticket_type | incident, request |
| category | hardware, software, network, permissions |
| state | new, in progress, on hold, closed |
| priority | critical (1), high (2), medium (3), low (4) |
| role | employee, it |

#### Eingegebene, automatisch gesetzte und berechnete Daten
| Art | Daten |
|---|---|
| **Eingabe durch Mitarbeiter** | Titel, Beschreibung, Typ, Kategorie |
| **Eingabe durch IT** | Status, Priorität, Bearbeiter |
| **Einmalig angelegt** | Benutzerdaten, Inhalte der Wertetabellen |
| **Automatisch gesetzt** | IDs, Erstellungsdatum, Melder (angemeldeter Benutzer), Status *new* |
| **Berechnet, nicht gespeichert** | Bearbeitungsdauer (`closed_at − created_at`), Anzahl der Tickets pro Kategorie |

#### Normalisierung und Datenkonsistenz
- **Atomare Werte:** In jedem Feld steht genau ein Wert (1. Normalform).
- **Keine Mehrfachspeicherung:** Kategorie, Status, Priorität usw. stehen nur einmal in ihrer Wertetabelle. Im Ticket wird nur die ID gespeichert. Dadurch kann es keine abweichenden Schreibweisen wie „Netzwerk“ und „network“ geben, und eine Änderung ist nur an einer Stelle nötig.
- **Referenzielle Integrität:** Durch die Fremdschlüssel kann ein Ticket nur auf Benutzer und Werte verweisen, die tatsächlich existieren.
- **Sortierung:** Die Prioritäten werden in fester Reihenfolge angelegt (critical = 1 … low = 4). Deshalb kann direkt nach `priority_id` sortiert werden, ein zusätzliches Sortierfeld ist nicht nötig.

### 3.3 Systemwahl

| Werkzeug | Einsatzzweck |
|---|---|
| **MySQL** | Relationales Datenbankmanagementsystem (DBMS) |
| **DBeaver** | Grafischer Datenbank-Client zum Verwalten der Datenbank, Ausführen von SQL und Darstellen des ER-Diagramms, auch über eine Remote-Verbindung |

**Begründung für MySQL**
- Die Daten lassen sich gut in Tabellen darstellen und über Schlüssel verknüpfen, deshalb passt ein relationales System.
- MySQL ist kostenlos, weit verbreitet und gut dokumentiert.
- MySQL unterstützt **Fremdschlüssel** (Engine InnoDB) und damit referenzielle Integrität.
- MySQL bietet eine **Benutzer- und Rechteverwaltung** (`GRANT`/`REVOKE`), mit der sich die Rollen *employee* und *it* umsetzen lassen.
- Als Client-Server-System erlaubt MySQL den **gleichzeitigen Zugriff mehrerer Benutzer**. SQLite kann das nicht und hat außerdem keine eigene Benutzerverwaltung.

**Begründung für DBeaver**
- Kostenlose, übersichtliche Oberfläche für viele Datenbanksysteme
- Erzeugt ER-Diagramme automatisch aus der Datenbank, die wir als Abbildungen für die Dokumentation nutzen können
- Ermöglicht Verbindungen zu einem entfernten Datenbankserver (Remote-Verbindung)

### 3.4 Wichtige Entwurfsentscheidungen
| Entscheidung | Begründung |
|---|---|
| Wertetabellen statt Freitext für Typ, Kategorie, Status, Priorität und Rolle | Einheitliche Werte, keine Tippfehler, Änderungen nur an einer Stelle |
| Eine gemeinsame Benutzertabelle mit Rolle | Einfacheres Modell. Wechselt ein Mitarbeiter in die IT, muss nur die Rolle geändert werden. |
| Melder und Bearbeiter als zwei Fremdschlüssel in `ticket` | Keine zusätzliche Zwischentabelle nötig, weil es sich um zwei 1:n-Beziehungen handelt |
| `assigned_user_id` und `closed_at` dürfen leer sein | Neue Tickets haben noch keinen Bearbeiter und kein Abschlussdatum |
| Bearbeitungsdauer wird berechnet statt gespeichert | Vermeidet redundante und möglicherweise veraltete Werte |
| Nur Name, E-Mail und Rolle pro Person | Datenminimierung (Anforderung N2) |

### 3.5 Änderungen gegenüber der Vorabplanung
Bei der Ausarbeitung des Grobkonzepts haben wir unsere erste Planung an mehreren Stellen geändert:

| Vorabplanung | Grobkonzept | Begründung |
|---|---|---|
| `user` mit einem Feld `contact` | `users` mit `first_name`, `last_name`, `email` | Atomare Werte statt eines Sammelfelds. `user` ist in MySQL außerdem ein problematischer Name. |
| Rollen `customer` und `admin` | Rollen `employee` und `it` | Passt besser zum internen Einsatz. „Admin“ wäre missverständlich, weil gemeint sind IT-Mitarbeiter und nicht Datenbankadministratoren. |
| `short_information` / `information` | `title` / `description` | Eindeutigere Bezeichnungen |
| Priorität `middle` | Priorität `medium` | Korrekte englische Bezeichnung, außerdem feste Reihenfolge für die Sortierung |
| Keine Zeitangaben | `created_at` und `closed_at` ergänzt | Nötig für die Sortierung nach Alter und für die Berechnung der Bearbeitungsdauer |
| Wertefelder direkt im Ticket | Fremdschlüssel (`type_id`, `category_id` …) auf Wertetabellen | Normalisierung, keine Mehrfachspeicherung |

### 3.6 Umsetzungsplanung
1. Grobkonzept abgeben (Abgabe 1) ✅
2. Datenbank und Tabellen in MySQL anlegen
3. Wertetabellen befüllen
4. Fiktive Testdaten eintragen (Benutzer und Tickets)
5. Abfragen für die Auswertungen schreiben und testen
6. Benutzerrechte für die Rollen einrichten
7. Testen und Soll-Ist-Vergleich durchführen
8. Dokumentation fertigstellen und als PDF exportieren (Abgabe 2)

---

## 4. Ausführen

> [!todo] Noch zu ergänzen
> Hier kommen die tatsächlich ausgeführten SQL-Anweisungen und Screenshots aus DBeaver hinein. Jeder Screenshot bekommt eine Bildunterschrift und eine kurze Erklärung, was er zeigt.

### 4.1 Anlegen der Datenbank und Tabellen
_<Kurze Beschreibung der Vorgehensweise>_

```sql
-- CREATE DATABASE …
-- CREATE TABLE für die Wertetabellen (role, ticket_type, category, state, priority)
-- CREATE TABLE users …
-- CREATE TABLE ticket … (inkl. FOREIGN KEY, DEFAULT für state_id und created_at)
```

_<Screenshot: ER-Diagramm aus DBeaver>_
*Abbildung 2: …*

### 4.2 Befüllen der Wertetabellen
```sql
-- INSERT INTO role / ticket_type / category / state / priority …
```

### 4.3 Testdaten
Für die Tests verwenden wir ausschließlich **fiktive Personen und Tickets**.

```sql
-- INSERT INTO users …
-- INSERT INTO ticket …
```

### 4.4 Abfragen für die Auswertungen

#### a) Offene Tickets, sortiert nach Priorität und Alter
```sql
-- SELECT …
```
_<Screenshot des Ergebnisses und Erläuterung>_

#### b) Tickets eines bestimmten (IT-)Mitarbeiters
```sql
-- SELECT …
```
_<Ergebnis und Erläuterung>_

#### c) Anzahl der Tickets pro Kategorie
```sql
-- SELECT … GROUP BY …
```
_<Ergebnis und Erläuterung>_

#### d) Durchschnittliche Bearbeitungsdauer
```sql
-- SELECT AVG(TIMESTAMPDIFF(…)) …
```
_<Ergebnis und Erläuterung>_

### 4.5 Benutzerrechte
```sql
-- CREATE USER / CREATE ROLE …
-- GRANT … TO …
```
_<Erläuterung, welche Rolle welche Rechte erhält>_

---

## 5. Kontrollieren

> [!todo] Noch zu ergänzen
> Die Testfälle sind aus den Anforderungen in Kapitel 2.5 abgeleitet. Die Spalten „Ist“ und „Ergebnis“ werden nach den Tests ausgefüllt.

### 5.1 Testfälle und Soll-Ist-Vergleich

| Nr. | Anforderung | Testfall | Soll | Ist | Ergebnis |
|---|---|---|---|---|---|
| T1 | F1 | Ticket mit allen Pflichtfeldern anlegen | Ticket wird gespeichert | | ⬜ |
| T2 | F2 | Neues Ticket ohne Angabe von Status und Datum anlegen | Status = *new*, `created_at` = aktueller Zeitpunkt | | ⬜ |
| T3 | N3 | Ticket mit einer nicht existierenden `category_id` anlegen | Fehlermeldung wegen Fremdschlüssel, kein Eintrag | | ⬜ |
| T4 | F3 | IT-Mitarbeiter weist sich ein Ticket zu und ändert den Status | `assigned_user_id` und `state_id` werden aktualisiert | | ⬜ |
| T5 | F4 | Benutzer mit Rolle *employee* versucht, ein Ticket zu ändern | Zugriff verweigert | | ⬜ |
| T6 | F5a | Abfrage offener Tickets | Nur nicht geschlossene Tickets, nach Priorität und Alter sortiert | | ⬜ |
| T7 | F5c | Abfrage der Tickets pro Kategorie | Korrekte Anzahl je Kategorie | | ⬜ |
| T8 | F5d | Durchschnittliche Bearbeitungsdauer abfragen | Mittelwert nur über geschlossene Tickets | | ⬜ |
| T9 | N3 | Benutzer löschen, der noch Tickets hat | Löschen wird verhindert, keine verwaisten Tickets | | ⬜ |

### 5.2 Behobene Fehler
| Fehler | Ursache | Lösung |
|---|---|---|
| _<ergänzen>_ | | |

### 5.3 Verbleibende Fehler und Einschränkungen
- _<ergänzen>_

---

## 6. Bewerten

> [!todo] Noch zu ergänzen

### 6.1 Zielerreichung
_<Wurden die Ziele aus Kapitel 1.4 und die Anforderungen aus Kapitel 2.5 erreicht? Am besten Punkt für Punkt.>_

### 6.2 Reflexion des Arbeitsprozesses
_<Was lief gut? Wo gab es Schwierigkeiten? Wie hat die Aufgabenteilung im Team funktioniert? Wurde der Zeitplan eingehalten?>_

### 6.3 Verbesserungsmöglichkeiten und Ausblick
_<Mögliche Erweiterungen, z. B. Kommentare oder Verlauf pro Ticket, Dateianhänge, Weboberfläche, E-Mail-Benachrichtigung>_

---

## 7. Quellen und Hilfsmittel

### 7.1 Literatur und Internetquellen
- MySQL 8.0 Reference Manual. Oracle. https://dev.mysql.com/doc/refman/8.0/en/ (abgerufen am _<Datum>_)
- DBeaver Dokumentation. https://dbeaver.com/docs/ (abgerufen am _<Datum>_)
- Verordnung (EU) 2016/679 (DSGVO), Art. 5 – Grundsätze für die Verarbeitung personenbezogener Daten
- Unterrichtsmaterialien LF8, Moodle BBZ RD-ECK
- _<weitere ergänzen>_

### 7.2 Werkzeuge
| Werkzeug | Verwendung |
|---|---|
| MySQL | Datenbankmanagementsystem |
| DBeaver | Datenbank-Client, ER-Diagramm |
| Obsidian | Planung und Dokumentation, PDF-Export |
| _<ergänzen>_ | |

### 7.3 KI-Unterstützung
| Werkzeug | Wofür eingesetzt |
|---|---|
| Claude (Anthropic) | Sprachliche und strukturelle Überarbeitung der Projektdokumentation |
| _<ergänzen>_ | |
