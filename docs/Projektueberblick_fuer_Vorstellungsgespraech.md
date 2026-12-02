# PLATO Application Demo: Projektüberblick

## Zweck dieses Dokuments

Diese Notizen erklären den aktuellen Stand des Repositories und helfen bei der Vorbereitung auf ein Gespräch. Sie beschreiben den Code, wie er jetzt vorliegt. Der Prototyp ist ein eigenständiger Demonstrator: Er greift weder auf interne PLATO-Systeme noch auf PLATO-Messdaten zu und bildet kein offizielles PLATO-Datenbankschema ab.

## Das Projekt in einem Satz

Eine kleine Streamlit-Anwendung lädt einen fest gespeicherten öffentlichen Exoplaneten-Katalogsnapshot in eine relationale SQLite-Datenbank, zeigt Planetenparameter samt Herkunft und Unsicherheiten an und berechnet daraus einige abgeleitete Größen sowie eine begrenzte felsige Masse-Radius-Näherung.

## Was die Anwendung macht

1. Beim Start wird die lokale Datenbank initialisiert.
2. Die Startseite lädt Planeten aus der Datenbank und bietet Suche nach Name oder Katalog-ID.
3. Ein logarithmisches Masse-Radius-Diagramm zeigt Planeten, für die Masse und Radius bekannt sind. Fehlerbalken erscheinen, wenn die Eingangsunsicherheiten vorhanden sind. Ein Klick auf einen Punkt öffnet die Detailseite.
4. Der Bereich **Models** zeigt abgeleitete Dichte und Oberflächengravitation sowie das Zwei-Schichten-Modell.
5. Die Detailseite zeigt Planeten- und Sternparameter, Quellenangaben, Bahngrößen, berechnete Größen und gespeicherte Beobachtungen. Fehlende Werte werden als **Unknown** angezeigt.
6. Berechnete Analysewerte können ausdrücklich über **Save analysis results** als Modelllauf und Modellresultate in SQLite gespeichert werden.

## Daten: Was ist öffentlich und was synthetisch?

### Öffentlicher Katalogsnapshot

Die Datei `data/public_confirmed_planets.csv` enthält 1.000 bestätigte Planeten aus der Tabelle *Planetary Systems Composite Parameters* des NASA Exoplanet Archive. Der Snapshot ist statisch im Repository enthalten. Die Anwendung lädt beim Start keine Daten aus dem Internet nach. In der Datenbank werden die importierten Einträge mit `is_synthetic=False`, Herkunft, Katalog-URL und Snapshotkennung markiert. Fehlende Katalogwerte bleiben fehlend und werden in der Oberfläche als **Unknown** dargestellt.

### Synthetische Demonstrationsdaten

Zusätzlich legt `database/seed.py` einen erfundenen Demo-Stern mit einem Demo-Planeten, ein synthetisches L2- und L3-Datenprodukt sowie eine synthetische Beobachtung an. Diese Einträge sind als synthetisch gekennzeichnet. Sie dienen nur dazu, Beziehungen und Datenprodukt-Metadaten im Schema zu demonstrieren. Sie sind keine PLATO-Beobachtungen.

### Wichtige Abgrenzung

Die NASA-Katalogwerte sind öffentliche Exoplanetenwerte, keine PLATO-Daten. Die Tabellen `data_products`, `observations` und das gesamte Schema sind ein projektspezifisches Beispiel, kein originales PLATO-Schema. Die Anwendung ist nicht offiziell mit der ESA verbunden.

## Wie die Datenbank funktioniert

SQLAlchemy bildet Python-Klassen auf SQLite-Tabellen ab (ORM: *Object-Relational Mapper*). Das Schema liegt in `models/entities.py`; Verbindungsaufbau und Initialisierung sind in `database/db.py`; Import und Seed-Daten liegen in `database/seed.py`.

| Tabelle | Aufgabe und Verknüpfungen |
|---|---|
| `stars` | Sterne mit Katalog-ID, optionalen Parametern, Fehlern und Herkunft |
| `planets` | Planetenparameter samt optionalen Fehlern; Fremdschlüssel zum Hoststern |
| `observations` | Messwert, Einheit, optionale Unsicherheit und Bezug zu Planet/Datenprodukt |
| `data_products` | Produktmetadaten, L2/L3-Stufe, Version und Herkunft |
| `model_runs` | Welcher Modelllauf für welchen Planeten ausgeführt wurde, Modellversion und Status |
| `model_results` | Numerische Ergebnisse und optionale symmetrische/asymmetrische Fehler eines Modelllaufs |

Primärschlüssel identifizieren Zeilen eindeutig. Fremdschlüssel verbinden Planeten mit Sternen, Beobachtungen mit Planeten und optionalen Datenprodukten sowie Ergebnisse mit Modellläufen. SQLite-Fremdschlüsselprüfungen werden pro Verbindung eingeschaltet. Messunsicherheiten sind eigene optionale Felder; positive und negative Fehlerseiten können getrennt bleiben.

`init_db()` erstellt Tabellen, ergänzt bestimmte Spalten älterer lokaler Datenbanken und seedet eine leere Datenbank. Die Seed-Funktion liest die mitgelieferte CSV und arbeitet idempotent anhand der Katalog-IDs. Ein bestehender Datenbankbestand wird also nicht bei jedem Streamlit-Neuladen nochmals vollständig dupliziert.

## Wissenschaftliche Berechnungen

### 1. Mittlere Dichte

Aus Masse und Radius in Einheiten der Erde wird berechnet:

\[
\rho = \rho_\oplus \frac{M/M_\oplus}{(R/R_\oplus)^3},
\qquad \rho_\oplus = 5.514\;\mathrm{g\,cm^{-3}}.
\]

### 2. Oberflächengravitation

\[
g = g_\oplus \frac{M/M_\oplus}{(R/R_\oplus)^2},
\qquad g_\oplus = 9.80665\;\mathrm{m\,s^{-2}}.
\]

Das sind direkte Umrechnungen aus den katalogisierten Masse- und Radiuswerten. Sie sind keine unabhängigen Messungen.

### Unsicherheiten: Monte-Carlo-Fehlerfortpflanzung

Wenn Masse und Radius jeweils eine positive und negative Unsicherheit haben, erzeugt `analysis/planet_models.py` 20.000 mögliche Masse-Radius-Paare. Für Masse und Radius werden asymmetrische zweiseitige Normalverteilungen angenähert; Masse und Radius werden mangels Kovarianz unabhängig gezogen. Dichte und Gravitation werden für jedes Paar neu berechnet. Das 16. und 84. Perzentil der Resultate bilden das angezeigte ungefähre 68%-Intervall. Ein festgelegter Zufalls-Seed macht den Durchlauf reproduzierbar.

Diese Monte-Carlo-Ziehungen sind **kein eigenes Planetenmodell**. Sie propagieren die angegebenen Messunsicherheiten durch nichtlineare Formeln. Fehlt eine der vier Fehlerangaben, wird der Zentralwert berechnet, aber kein Unsicherheitsintervall ausgewiesen. Die Methode berücksichtigt weder Korrelationen der Katalogparameter noch Modellfehler.

### 3. Felsiges Zwei-Schichten-Modell und CMF

Das einzige Innenstrukturmodell ist eine vereinfachte, semi-empirische Masse-Radius-Beziehung nach Zeng et al. (2016), DOI: [10.3847/0004-637X/819/2/127](https://doi.org/10.3847/0004-637X/819/2/127):

\[
\frac{R}{R_\oplus} = (1.07 - 0.21\,\mathrm{CMF})
\left(\frac{M}{M_\oplus}\right)^{1/3.7}.
\]

Hier ist **CMF** der Massenanteil des Eisenkerns am Gesamtplaneten. Das Modell nimmt einen Eisenkern und einen Silikatmantel an. Es enthält keine Wasser- oder H/He-Hülle und ist deshalb keine passende Beschreibung für jede Exoplanetenklasse.

Der Code invertiert die Beziehung, um aus Masse und Radius eine CMF-Schätzung zu erhalten. Er verwendet sie nur innerhalb des hier festgelegten Gültigkeitsbereichs von **1–8 Erdmassen und CMF 0–0,4 (0–40 %)**. Die Benutzeroberfläche bietet einen Regler von 0 bis 100 % zur Exploration; oberhalb von 40 % wird jedoch keine Kurve berechnet oder extrapoliert. Angezeigte Referenzkurven sind Modellvorhersagen für fest gewählte CMF-Werte, keine Messdaten.

Falls vollständige Masse- und Radiusfehler vorliegen, werden auch diese durch 20.000 Ziehungen auf die invertierte Beziehung übertragen. Nur Ziehungen innerhalb des zulässigen Massen- und CMF-Bereichs gehen in das Intervall ein; ihr Anteil wird angezeigt. Wenn zu wenige Ziehungen gültig sind, ist das Intervall entsprechend eingeschränkt bzw. wird als nicht ausreichend ausgewiesen. Das Resultat bleibt eine **modellabhängige Schätzung**: Ein einzelnes Masse-Radius-Paar legt die Zusammensetzung nicht eindeutig fest. Die Unsicherheit der Näherungsformel selbst und alternative innere Zusammensetzungen sind im angezeigten Intervall nicht enthalten.

### 4. Bahndistanz und Geschwindigkeit

`analysis/orbital_kinematics.py` bevorzugt die katalogisierte große Halbachse \(a\). Fehlt sie, wird sie aus Umlaufperiode und Sternmasse mit Keplers drittem Gesetz abgeleitet. Die Kreisbahngeschwindigkeit am Abstand \(a\) wird aus der Zweikörperbeziehung berechnet. Liegt die Exzentrizität \(e\) vor, berechnet der Code zusätzlich:

\[
r_\mathrm{peri}=a(1-e), \qquad r_\mathrm{apo}=a(1+e),
\]

und die Geschwindigkeiten an diesen Punkten über die Vis-Viva-Gleichung. Eine elliptische Bahn hat keine überall gleiche Geschwindigkeit; deshalb sind die Kreisbahngeschwindigkeit und die Periastron-/Apoastronwerte klar getrennte Angaben. Für diese Bahngrößen werden derzeit keine Unsicherheiten fortgepflanzt.

## Wie der Code organisiert ist

| Datei/Ordner | Inhalt |
|---|---|
| `app.py` | Streamlit-Startseite, Suche, Diagramm, Modell-Tabs und DB-Zugriff |
| `pages/1_Planetendetails.py` | Detailansicht, Bahn- und Planetenberechnungen, Speichern von Modellresultaten |
| `models/entities.py` | Tabellen und Beziehungen als SQLAlchemy-Modelle |
| `database/db.py` | SQLite-Engine, Schemaerstellung, einfache Migrationen, Session-Fabrik |
| `database/seed.py` | öffentliche CSV importieren und synthetische Beispieldatensätze einfügen |
| `analysis/planet_models.py` | Dichte, Gravitation, Unsicherheitsfortpflanzung und CMF-Näherung |
| `analysis/orbital_kinematics.py` | Kepler-/Vis-Viva-Bahnnäherungen |
| `analysis/visualization.py` | Plotly-Masse-Radius-Diagramm und Auswahl eines Planetpunkts |
| `analysis/formatting.py` | einheitliche Darstellung fehlender Werte und Fehler |
| `ui/theme.py` | lokales Hintergrundbild als Seitenhintergrund |
| `tests/` | Tests für Datenbankschema/Seed, Modellformeln, Diagramm und Bahnberechnungen |

### Klickpfad in der Anwendung

- Die Suche vergleicht den eingegebenen Text ohne Beachtung der Groß-/Kleinschreibung mit Planetenname und Katalog-ID.
- Das Ergebnis speichert die Planet-ID in `st.session_state` und öffnet die Detailseite.
- Das Diagramm speichert die Datenbank-ID eines Punkts in Plotlys `customdata`. Bei Auswahl liest Streamlit diese ID aus und öffnet dieselbe Detailseite.
- Die Detailseite lädt den Planeten samt Hoststern und Beobachtungen. Rechenfunktionen erhalten normale Zahlenwerte und liefern strukturierte Ergebnisse zurück; Darstellung und Berechnung sind dadurch getrennt.
- Beim Speichern wird ein `ModelRun` erstellt und darunter werden die Werte als `ModelResult` abgelegt. Dadurch bleiben Eingangskatalogdaten und abgeleitete Resultate in unterschiedlichen Tabellen.

## Tests und technische Grenzen

Die Tests unter `tests/` decken beispielhaft ab:

- Schemaerstellung und Seed mit einer isolierten temporären SQLite-Datenbank
- korrektes Kennzeichnen der 1.000 öffentlichen Katalogplaneten und synthetischen Beispieldaten
- Dichte-/Gravitationsreferenzwerte für die Erde und Unsicherheitsfortpflanzung
- Gültigkeitsgrenzen und Referenzkurven des Zwei-Schichten-Modells
- logarithmische Diagrammachsen und Extraktion einer Planet-ID aus der Diagrammauswahl
- Bahndistanz und Geschwindigkeit für Kreis- und Ellipsennäherungen
- Darstellung fehlender Werte als **Unknown**

Die Tests belegen grundlegende Rechen- und Datenbankeigenschaften; sie validieren keine astrophysikalische Eignung des Modells für jeden Planeten und ersetzen keine unabhängige wissenschaftliche Validierung.

Weitere Grenzen des Prototyps:

- keine Live-Synchronisation mit NASA oder ESA; die Daten sind ein statischer Snapshot
- keine PLATO-Daten, kein offizielles ESA-Schema und keine produktive Datenpipeline
- keine vollständige thermodynamische Innenstruktur- oder Entwicklungsrechnung
- keine Wasser-/Gas-Hüllenmodelle, kein Bayesianisches Retrieval und keine eindeutige Zusammensetzungsbestimmung
- keine Unsicherheitsfortpflanzung für die Bahnberechnungen
- SQLite eignet sich für den Demonstrator; für einen gemeinsamen produktiven Mehrbenutzerbetrieb wären Architektur und Datenbankbetrieb neu zu bewerten

## Gesprächsvorbereitung: die eigene Rolle ehrlich beschreiben

Eine faire Beschreibung des Beitrags könnte lauten:

> „Ich habe die Projektidee und die wissenschaftlichen Anforderungen definiert und die Entwicklung des Demonstrators iterativ gesteuert. Den Python-Code habe ich mit Unterstützung eines KI-Coding-Agenten generieren lassen. Ich mache mich derzeit mit Architektur, Rechenwegen und Grenzen vertraut und kann erklären, welche Daten und Annahmen in die Funktionen eingehen. Der Prototyp ist für mich ein konkreter Einstieg, um meine Programmierkenntnisse weiter auszubauen.“

Nur verwenden, was deiner tatsächlichen Rolle entspricht. Im Gespräch ist es besser, die KI-Unterstützung offen zu benennen und die wissenschaftlichen Einschränkungen sauber zu erklären, als eigenständige Implementierungserfahrung zu behaupten, die du noch nicht hast.

### Häufige Fragen in einem Satz

- **Ist das ein PLATO-Katalog?** Nein. Es ist ein unabhängiger Demonstrator mit einem öffentlichen NASA-Snapshot und erfundenen Beispieldaten.
- **Was ist CMF?** Der Massenanteil des Eisenkerns am Gesamtplaneten.
- **Warum Monte Carlo?** Um Fehler in Masse und Radius durch nichtlineare Formeln in Fehler von Dichte, Gravitation und der modellabhängigen CMF-Schätzung fortzupflanzen.
- **Sind 20.000 Ziehungen 20.000 Messungen?** Nein. Es sind simulierte Werte aus den angegebenen Messunsicherheiten.
- **Was bedeutet die CMF-Ausgabe?** Sie ist die Zusammensetzung, die innerhalb der vereinfachten Eisenkern-Silikatmantel-Beziehung zu Masse und Radius passt; andere Zusammensetzungen können dieselben Beobachtungen erklären.
- **Warum SQL/SQLite?** SQL speichert strukturierte, verknüpfte Datensätze; SQLite ist für einen lokal ausführbaren Prototyp einfach einzurichten. SQLAlchemy hält Tabellenzugriff und Python-Code in klaren Modellen.
- **Was wäre der nächste wissenschaftliche Schritt?** Unsicherheiten und Kovarianzen der Eingangsdaten besser behandeln, weitere physikalische Zusammensetzungen und Modelle vergleichen und Ergebnisse gegen unabhängige Referenzfälle validieren.

## Dateien und Start

Die Webanwendung startet im Projektordner mit:

```bash
streamlit run app.py
```

Die lokale Datenbank liegt standardmäßig unter `data/plato_demo.db` und wird beim ersten Start angelegt. Die vollständige Python-Umgebung ist in `requirements.txt` aufgeführt. Die Test-Suite kann mit `pytest` gestartet werden.

Wichtige Projektdateien: [Startseite](../app.py), [Planetenmodell](../analysis/planet_models.py), [Bahnberechnungen](../analysis/orbital_kinematics.py), [Datenbankschema](../models/entities.py), [Datenbankinitialisierung](../database/db.py), [Dateneinlesung](../database/seed.py), [Tests](../tests/).

## Referenz

Zeng, L., Sasselov, D. & Jacobsen, S. (2016), “Mass-Radius Relation for Rocky Planets Based on PREM”, *The Astrophysical Journal*, 819(2), 127. [https://doi.org/10.3847/0004-637X/819/2/127](https://doi.org/10.3847/0004-637X/819/2/127).
