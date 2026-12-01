# Normen: Klimaüberwachung im Serverraum (Temperatur & Luftfeuchtigkeit)

## 1. Die wichtigsten Normen und Richtlinien

| Norm / Richtlinie                                                                                        | Inhalt                                                                        | Bezug zur Klimaüberwachung                                                                                                                     |
| -------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| **DIN EN 50600-2-3:2019-08** (VDE 0801-600-2-3)                                                          | Europäische Rechenzentrumsnorm, Teil „Regelung der Umgebungsbedingungen“      | Regelt Temperatur, Luftfeuchte, Luftströmung, Staubpartikel und Vibration sowie die zugehörige Überwachung. Für Deutschland die zentrale Norm. |
| **ISO/IEC 22237-4**                                                                                      | Internationales Gegenstück zur EN 50600-2-3 (Klimatisierung im Rechenzentrum) | Gleicher Inhalt in der ISO-Fassung                                                                                                             |
| **ASHRAE TC 9.9 „Thermal Guidelines for Data Processing Environments“** (5. Ausgabe, 2021)               | US-Richtlinie und weltweiter Industriestandard für Grenzwerte                 | Liefert die konkreten Zahlen (siehe unten). Hersteller und die EN 50600 berufen sich darauf.                                                   |
| **BSI IT-Grundschutz, Baustein INF.2** „Rechenzentrum sowie Serverraum“ (und **INF.5** für Technikräume) | Sicherheitsanforderungen                                                      | Fordert Klimatisierung, Überwachung von Temperatur und Feuchte sowie Alarmierung bei Grenzwertverletzung                                       |
| **ISO/IEC 27001:2022, Anhang A 7.5 / A 7.11**                                                            | Informationssicherheit                                                        | Schutz vor Umweltbedrohungen und Absicherung der Versorgungseinrichtungen, wozu auch die Klimatechnik gehört                                   |
| **VDI 2054**                                                                                             | Raumlufttechnik für Räume der Datenverarbeitung                               | Planung und Betrieb der Klimaanlage                                                                                                            |
| **DIN EN 50600-4-x** (z. B. 4-2 PUE, 4-7 Kühleffizienz)                                                  | Kennzahlen (KPIs)                                                             | Effizienz der Kühlung messen                                                                                                                   |


## 2. Typische Grenzwerte nach ASHRAE (gemessen an der Zuluft vor dem Server)

- **Empfohlener Temperaturbereich:** 18–27 °C (Klassen A1–A4)
- **Klasse H1** (Hochleistungsgeräte mit hoher Packungsdichte): empfohlen 18–22 °C
- **Luftfeuchtigkeit:** Obergrenze etwa 60–70 % relative Feuchte. Bei verschmutzter Luft gilt eher maximal 50 %.
- **Taupunkt:** obere Grenze etwa 15 °C
- **Zu trockene Luft** führt zu elektrostatischen Entladungen (ESD, siehe DIN EN 61340-5-1). **Zu feuchte Luft** führt zu Kondenswasser und Korrosion.

> [!note] Die Feuchtewerte unterscheiden sich je nach Quelle etwas. Für eine Prüfung mit den Unterrichtsunterlagen abgleichen.

## 3. Gesetzlicher Bezug: Energieeffizienzgesetz (EnEfG, § 11)

- Im **Gesetzentwurf** war eine Mindest-Zulufttemperatur von 27 °C vorgesehen. Im **verabschiedeten § 11 steht keine Temperatur- oder Feuchtevorgabe**.
- Geregelt werden stattdessen:
  - der **PUE-Wert**: Bestand ≤ 1,5 ab 1.7.2027 und ≤ 1,3 ab 1.7.2030, Neubauten ≤ 1,2
  - der Anteil an Abwärmenutzung
  - der Anteil an Ökostrom: 100 % ab 1.1.2027
- Derzeit läuft eine Novelle des EnEfG. Die Werte können sich also noch ändern.

## 4. Was davon die Überwachung selbst betrifft

- Sensoren an der **Zuluft (Kaltgang)** und an der **Abluft (Warmgang)** anbringen, verteilt oben, in der Mitte und unten im Rack
- **Schwellwerte mit Alarmierung**, z. B. per SNMP, E-Mail oder SMS. Das fordern BSI INF.2 und EN 50600.
- **Messwerte protokollieren**, um Trends zu erkennen und Nachweise für Audits zu haben

## Quellen

- [DIN Media – DIN EN 50600-2-3](https://www.dinmedia.de/en/standard/din-en-50600-2-3/306272704)
- [VDE Verlag – DIN EN 50600-2-3](https://www.vde-verlag.de/standards/0800215/din-en-50600-2-3-vde-0801-600-2-3-2015-03.html)
- [ASHRAE Journal Mai 2022 (Thermal Guidelines 5. Ausgabe)](https://nxtbook.com/nxtbooks/ashrae/ashraejournal_REMKLS/index.php?startid=56)
- [greencalculus – ASHRAE TC 9.9 Übersicht](https://greencalculus.com/standards/ashrae-tc-9-9-thermal-guidelines/)
- [§ 11 EnEfG – gesetze-im-internet.de](https://www.gesetze-im-internet.de/enefg/__11.html)
- [Taylor Wessing – Entwurf EnEfG (27 °C)](https://www.taylorwessing.com/de/insights-and-events/insights/2022/12/herausforderungen-fuer-datencenterbetreiber)
- [Bitkom Leitfaden EnEfG für Rechenzentren](https://www.bitkom.org/sites/main/files/2024-01/bitkom-leitfaden-energieeffizienzgesetz-fuer-rechenzentren.pdf)
