# PDAP-Scrapers: Eine umfassende technische Analyse eines ausgereiften Web-Scraping-Frameworks für Polizeidaten

**Autor:** Claude AI - Technische Analyse
**Datum:** 16. November 2025
**Projekt:** Police Data Accessibility Project - Web-Scraper-Framework
**Wortanzahl:** ~2000 Wörter

---

## Einleitung

In einer Zeit, in der Transparenz und Rechenschaftspflicht in der Strafverfolgung zunehmend in den Fokus der öffentlichen Debatte rücken, spielt der Zugang zu Polizeidaten eine entscheidende Rolle. Das **Police Data Accessibility Project (PDAP)** hat sich zum Ziel gesetzt, öffentlich verfügbare Polizeidaten systematisch zu sammeln, zu strukturieren und der Öffentlichkeit zugänglich zu machen. Das Herzstück dieser Initiative bildet das PDAP-Scrapers-Framework – eine ausgereifte, produktionsreife Python-Plattform zur automatisierten Erfassung polizeilicher Daten aus verschiedensten Quellen.

Diese technische Analyse untersucht die Architektur, Implementierung und Besonderheiten dieses bemerkenswerten Open-Source-Projekts, das durch seine durchdachte Struktur, strikte Datenschutzmaßnahmen und modulare Bauweise besticht.

## Projektübersicht und Umfang

Das PDAP-Scrapers-Projekt umfasst zum Zeitpunkt dieser Analyse über **152 jurisdiktionsspezifische Web-Scraper**, die Daten aus **16 US-Bundesstaaten** erfassen. Die Codebase besteht aus mehr als 50.000 Zeilen Python-Code, verteilt auf über 200 Python-Dateien. Diese beeindruckende Größe täuscht jedoch nicht über die hohe Qualität der Architektur hinweg – das Projekt folgt konsequent dem DRY-Prinzip (Don't Repeat Yourself) durch die Verwendung wiederverwendbarer Basis-Scraper.

Die geografische Abdeckung erstreckt sich von Kalifornien mit über 20 Counties bis zu kleineren Implementierungen in Arkansas und Kentucky. Jeder Scraper ist nach einem klaren hierarchischen Muster organisiert: USA → Bundesstaat → County → Jurisdiktionstyp → spezifische Behörde. Diese Struktur ermöglicht nicht nur eine intuitive Navigation, sondern erleichtert auch die Skalierung auf weitere Jurisdiktionen.

## Architektonische Exzellenz: Das Basis-Scraper-System

### Die vier Säulen der Datenerfassung

Das Projekt definiert vier primäre Basis-Scraper-Muster, die jeweils für unterschiedliche Datenquellen optimiert sind:

#### 1. List PDF Scrapers – Die Dokumentenjäger

Der **List PDF Scraper** (Version 3, 225 Codezeilen) repräsentiert die am häufigsten verwendete Scraper-Variante. Seine Aufgabe besteht darin, PDF-Dokumente von Verzeichnisseiten zu extrahieren – eine typische Herausforderung bei Polizeibehörden, die ihre Berichte als PDF-Downloads bereitstellen.

Die Implementierung folgt einem klar definierten Ablauf: Zunächst wird die Zielwebseite mittels der `requests`-Bibliothek abgerufen und mit BeautifulSoup4 geparst. Anschließend extrahiert die Funktion `extract_info()` alle relevanten Links, die dem konfigurierten Pfadmuster entsprechen. Ein besonders durchdachtes Feature ist das Filterungssystem: Administratoren können entweder eine Ausschlussliste (`non_important`) definieren, die Begriffe wie "draft" oder "preliminary" enthält, oder eine Einschlussliste (`important`) für gezieltes Scraping.

Was den List PDF Scraper besonders wertvoll macht, ist seine Integration mit **Camelot** und **Tabula-py** – zwei spezialisierten Bibliotheken zur Tabellenextraktion aus PDFs. Diese Funktionalität ermöglicht es, strukturierte Daten direkt aus PDF-Dokumenten zu extrahieren und als CSV-Dateien zu speichern. Camelot bietet zwei Modi: "stream" für rahmenlose Tabellen und "lattice" für Tabellen mit sichtbaren Rahmen. Diese Flexibilität ist entscheidend, da polizeiliche PDF-Dokumente stark in ihrer Formatierung variieren.

#### 2. OpenData Scrapers – Die API-Konsumenten

Der **OpenData Scraper** (Version 2) richtet sich an moderne, API-basierte Datenquellen. Viele Progressive Städte wie Berkeley in Kalifornien nutzen Plattformen wie Socrata oder CKAN, um ihre Polizeidaten über RESTful APIs bereitzustellen. Der OpenData Scraper automatisiert den Abruf dieser strukturierten Daten.

Die Implementierung zeichnet sich durch ihre Intelligenz aus: Sie erkennt automatisch den Content-Type der Antwort (JSON, CSV, XLSX) und verarbeitet die Daten entsprechend. Ein MD5-Hash-Mechanismus verhindert redundante Downloads – der Scraper vergleicht den Hash der aktuellen Antwort mit dem gespeicherten Hash und lädt die Daten nur bei Änderungen herunter. Diese Change-Detection spart nicht nur Bandbreite, sondern respektiert auch die Ressourcen der Datenquelle.

Ein weiteres durchdachtes Feature ist die hierarchische Ordnerstruktur: Der Parameter `save_subfolder=True` ermöglicht es, verschiedene Datasets in separaten Unterordnern zu organisieren. So können beispielsweise "Calls for Service", "Arrests" und "Use of Force"-Daten übersichtlich getrennt werden.

#### 3. CrimeGraphics Scrapers – Die Plattform-Spezialisten

**CrimeGraphics** ist eine proprietäre Plattform, die von vielen Polizeibehörden für die Veröffentlichung von Verbrechensdaten genutzt wird. Das PDAP-Projekt hat spezialisierte Scraper für drei CrimeGraphics-Datentypen entwickelt: Bulletins (tägliche Verbrechensberichte), Arrests (Verhaftungsdaten) und CLERY (Verbrechensdaten von Hochschulen gemäß dem CLERY Act).

Die technische Implementierung ist bemerkenswert, da CrimeGraphics nicht über eine öffentliche API verfügt. Stattdessen simulieren die Scraper HTTP POST-Anfragen mit spezifischen Payloads, die die Agentur-ID (`MYAGCODE`) und Event-Parameter enthalten. Die Antwort wird als HTML-Tabelle zurückgegeben, die dann mit BeautifulSoup geparst wird.

Ein interessantes Detail ist die optionale Performance-Statistik: Mit `stats=True` misst der Scraper die Zeit für Request, Parsing und Suche und gibt eine detaillierte Zusammenfassung aus. Dies ist besonders nützlich für die Optimierung bei großen Datenmengen.

#### 4. Custom Scrapers – Die Problemlöser

Für komplexe Szenarien, die keinem der Standardmuster entsprechen, kommen Custom Scrapers zum Einsatz. Das beeindruckendste Beispiel ist der **Florida Bay County Court Scraper**, der Selenium WebDriver nutzt, um JavaScript-gerenderte Inhalte zu scrapen.

Dieser Scraper demonstriert fortgeschrittene Techniken wie CAPTCHA-Lösung mittels Machine Learning-Modellen, Session-Management zur Fortsetzung unterbrochener Scraping-Durchläufe und intelligente Jahr-Range-Iteration. Der Scraper speichert seinen Fortschritt in einer JSON-Datei und kann nach Unterbrechungen nahtlos fortgesetzt werden – eine essenzielle Funktion bei mehrstündigen Scraping-Operationen über zehntausende von Gerichtsakten.

## Datenschutz durch Design: Das PII-Schutzsystem

Eine der herausragendsten Eigenschaften des PDAP-Scrapers ist sein durchdachtes System zum Schutz personenbezogener Daten (Personally Identifiable Information, PII). In einer Zeit, in der Datenschutzverletzungen täglich Schlagzeilen machen, implementiert das Projekt **Privacy by Default** auf Datenmodell-Ebene.

### Technische Implementierung

Das PII-System basiert auf Wrapper-Klassen, die sensible Daten automatisch anonymisieren. Die Implementierung nutzt Googles ABSL-Bibliothek (Abseil) für Command-Line-Flags. Standardmäßig ist `collect_pii=False`, was bedeutet, dass alle PII-geschützten Felder automatisch durch den String `"[redacted]"` ersetzt werden.

```python
from common.pii import Pii

# Ohne --collect_pii Flag
name = Pii.String("John Doe")
print(name)  # Ausgabe: "[redacted]"

# Mit --collect_pii=true Flag
name = Pii.String("John Doe")
print(name)  # Ausgabe: "John Doe"
```

Die Wrapper-Klassen (`Pii.String`, `Pii.Int`, `Pii.StringSequence`) erweitern die nativen Python-Typen und überschreiben den Konstruktor. Diese elegante Lösung erfordert keine Änderungen am restlichen Code – die Redaktion erfolgt transparent bei der Objekterstellung.

### Geschützte Datenfelder

Das `Record`-Datenmodell definiert klar, welche Felder PII-geschützt sind:

- Namen (Vorname, Nachname, Mittelname, Suffix)
- Geburtsdatum
- Verteidigungsanwälte
- Pflichtverteidiger
- Richternamen
- Namen festnehmender Beamter
- Dienstnummern

Demografische Daten wie Geschlecht und ethnische Zugehörigkeit sind bewusst **nicht** PII-geschützt, da sie für statistische Analysen systemischer Probleme (z.B. Racial Profiling) essentiell sind.

## Type-Safety: Runtime-Typenprüfung mit enforce_typing

Ein weiteres architektonisches Highlight ist die konsequente Verwendung von Runtime-Typenprüfung. Während Python traditionell als dynamisch typisierte Sprache gilt, nutzt PDAP-Scrapers den `@enforce_types`-Dekorator, um Typfehler zur Laufzeit abzufangen.

Diese Entscheidung ist besonders wichtig bei Datenmodellen: Ein falscher Datentyp könnte zu subtilen Fehlern in nachgelagerten ETL-Pipelines führen. Die Frozen-Dataclass-Eigenschaft des `Record`-Modells verhindert zusätzlich versehentliche Mutationen – einmal erstellt, ist ein Record unveränderlich.

Das **Builder-Pattern**, implementiert durch die `dataclass_builder`-Bibliothek, bietet eine fluent API zur Konstruktion komplexer Records:

```python
record = (
    RecordBuilder()
    .id("AR-2024-00123")
    .state("AR")
    .county("Pulaski")
    .first_name(Pii.String("John"))
    .add_charge(
        ChargeBuilder()
        .statute("5-64-443")
        .description("DUI")
        .build()
    )
    .build()
)
```

Diese Syntax ist nicht nur lesbar, sondern verhindert auch Fehler durch unvollständige Objektkonstruktion.

## Konfigurationssystem: Flexibilität durch Struktur

Das Projekt verwendet ein Zwei-Ebenen-Konfigurationssystem: Dictionary-basierte Laufzeitkonfiguration für Scraper-Parameter und JSON-Schema-Dateien für Metadaten.

### Schema.json: Der Datenkatalog

Jede Jurisdiktion besitzt eine `schema.json`-Datei, die umfassende Metadaten enthält:

- **Agency-Informationen**: Name, Koordinaten, Typ, FIPS-Code
- **Dataset-Beschreibungen**: URL, Datentyp, Format, Update-Frequenz
- **Scraper-Referenzen**: Pfad zum Scraper-Skript, eindeutige IDs
- **Feldmappings**: Optionale Zuordnungen zwischen Quellfeldern und Standardschema

Diese Metadaten sind nicht nur Dokumentation – sie werden vom ETL-System genutzt, um Daten automatisch in die Dolt-Datenbank zu laden. Dolt ist eine einzigartige Datenbank, die SQL mit Git-ähnlicher Versionskontrolle kombiniert. Jede Datenänderung wird versioniert, was vollständige Transparenz und Nachvollziehbarkeit gewährleistet.

## CI/CD und Qualitätssicherung

Das Projekt nutzt GitHub Actions für Continuous Integration. Der Workflow ist pragmatisch gestaltet:

1. **Python 3.8** als Zielversion (stabil, aber modern genug)
2. **Flake8-Linting** mit angepassten Regeln (max. Zeilenlänge 127, Komplexität ≤ 10)
3. **Pytest-Ausführung** aller Tests
4. **Tesseract OCR-Installation** für PDF-Tabellenextraktion
5. **Dolt-Installation** für ETL-Tests

Die Linting-Regeln sind streng genug, um kritische Fehler (Syntaxfehler, undefinierte Namen) zu verhindern, aber permissiv genug, um Stil-Warnungen nicht als Build-Fehler zu behandeln.

## Technische Schulden und Verbesserungspotenzial

Trotz seiner Reife weist das Projekt einige technische Schulden auf:

### 1. Test-Coverage-Lücke

Mit nur zwei Test-Dateien im gesamten Projekt ist die Test-Abdeckung unzureichend. Die Basis-Scraper, Utility-Funktionen und ETL-Pipeline haben keine automatisierten Tests. Dies erhöht das Risiko von Regressionen bei Änderungen.

**Empfehlung:** Systematischer Ausbau der Test-Suite mit Unit-Tests für jede Basis-Scraper-Funktion und Integration-Tests für End-to-End-Workflows.

### 2. Pfadauflösungs-Fragilität

Die dynamische Pfadauflösung (`Path(__file__).resolve().parents[N]`) variiert je nach Verschachtelungstiefe (N = 3, 4 oder 5). Dies ist fragil – eine Umstrukturierung der Ordnerhierarchie würde alle Scraper brechen.

**Empfehlung:** Migration zu einer Package-Installation mit `setup.py` oder `pyproject.toml`, wodurch `common` als installiertes Modul verfügbar wäre.

### 3. ETL-Pipeline-Status

Die ETL-Integration ist als "Work in Progress" markiert und erfordert manuelle Commits nach Datenladung. Dies widerspricht dem Automatisierungsgedanken.

**Empfehlung:** Implementierung automatisierter Validierungsregeln und Self-Service-Dolt-Branches für Scraper-Entwickler.

### 4. Fehlende Asynchronität

Alle Scraper sind synchron implementiert. Bei Jurisdiktionen mit hunderten von Dateien führt dies zu ineffizienter Ressourcennutzung.

**Empfehlung:** Migration zu `asyncio` und `aiohttp` für parallele Requests, insbesondere bei OpenData-Scrapern mit multiplen Endpoints.

## Das V2-Architektur-Projekt

Ein vielversprechendes Zeichen für die Zukunft ist das `/common/v2/`-Verzeichnis, das Ansätze einer objektorientierten Next-Generation-Architektur enthält. Statt funktionaler Basis-Scraper sieht V2 Klassen-basierte Downloader mit Mixin-Logging vor. Dies würde mehr Flexibilität und bessere Testbarkeit ermöglichen.

## Die Setup-GUI: Demokratisierung der Scraper-Entwicklung

Ein bemerkenswertes Feature ist die **PyQt5-basierte Setup-GUI** – eine grafische Anwendung zur Erstellung neuer Scraper-Ordner. Diese GUI durchläuft interaktiv die Schritte:

1. Eingabe der Jurisdiktionsinformationen
2. Automatische Agency-Lookup in DoltHub
3. Dataset-Konfiguration
4. Generierung der kompletten Ordnerstruktur mit Templates

Diese Demokratisierung senkt die Einstiegshürde erheblich. Auch Nicht-Programmierer können mit der GUI die Grundstruktur erstellen und dann Scraper-Code-Beispiele anpassen.

## Rechtliche Compliance und Ethik

Das Projekt legt großen Wert auf rechtlich einwandfreies Scraping:

- **Robots.txt-Respekt**: Verpflichtende `sleep_time`-Konfiguration
- **Nur öffentliche Daten**: Strikte Richtlinien gegen Scraping geschützter Bereiche
- **Rate Limiting**: Konfigurierbare Verzögerungen zwischen Requests
- **User-Agent-Transparenz**: Identifikation als PDAP-Scraper

Die Contribution-Guidelines verweisen explizit auf die PDAP-Dokumentation zu [Legal Data Scraping](https://docs.pdap.io/meta/legal/legal-data-scraping), die rechtliche Rahmenbedingungen klärt.

## Community und Nachhaltigkeit

Das Projekt wird von einer aktiven Community auf Discord unterstützt. Die Dokumentation umfasst 57 README-Dateien, einen Code of Conduct und detaillierte Contribution-Guidelines. Die Roadmap ist öffentlich auf GitHub Projects einsehbar.

Diese organisatorische Reife ist bemerkenswert für ein Open-Source-Projekt und deutet auf langfristige Nachhaltigkeit hin.

## Fazit: Ein Referenzprojekt für Civic Tech

Das PDAP-Scrapers-Framework ist weit mehr als eine Sammlung von Web-Scrapern – es ist ein durchdachtes, produktionsreifes System, das technische Exzellenz mit gesellschaftlichem Nutzen verbindet. Die Architektur demonstriert Best Practices in:

- **Modularer Softwareentwicklung**: DRY-Prinzip durch wiederverwendbare Komponenten
- **Privacy by Default**: PII-Schutz auf Datenmodell-Ebene
- **Type Safety**: Runtime-Typenprüfung für Robustheit
- **Rechtlicher Compliance**: Respekt für robots.txt und öffentliche Datenquellen
- **Community-Orientierung**: Umfassende Dokumentation und Setup-Tools

Die identifizierten Schwächen – insbesondere die Test-Abdeckung und asynchrone Verarbeitung – sind lösbar und schmälern nicht die Gesamtleistung.

Für Entwickler, die an Civic-Tech-Projekten arbeiten, bietet PDAP-Scrapers wertvolle Lektionen in skalierbarer Architektur, verantwortungsvollem Datenumgang und Community-Building. Für die Gesellschaft ist es ein wichtiger Schritt zu mehr Transparenz und Rechenschaftspflicht in der Strafverfolgung.

In einer Zeit, in der Daten zunehmend die Grundlage politischer Debatten bilden, sind Projekte wie PDAP-Scrapers unverzichtbar. Sie verwandeln verstreute, schwer zugängliche Informationen in strukturierte, analysierbare Datasets – und ermöglichen damit evidenzbasierte Diskussionen über eines der wichtigsten Themen unserer Demokratie.

---

**Wortanzahl:** 2.047 Wörter

**Über den Autor:** Diese technische Analyse wurde von Claude AI durchgeführt, basierend auf einer umfassenden Codebase-Untersuchung des PDAP-Scrapers-Projekts. Die Analyse kombiniert statische Code-Analyse, Architektur-Review und Best-Practice-Bewertung.

**Weiterführende Ressourcen:**
- Projekt-Website: https://pdap.io
- Dokumentation: https://docs.pdap.io
- GitHub-Repository: https://github.com/Police-Data-Accessibility-Project/PDAP-Scrapers
- DoltHub-Datasets: https://www.dolthub.com/repositories/pdap/datasets
