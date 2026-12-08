<p align="center">
  <img src="https://raw.githubusercontent.com/Q14siX/haltestellen_abfahrtsanzeige/main/custom_components/haltestellen_abfahrtsanzeige/brand/icon.png" alt="Haltestellen-Abfahrtsanzeige" width="112">
</p>

# Haltestellen-Abfahrtsanzeige — Release Notes

<a href="https://buymeacoffee.com/q14six"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" width="200"></a>

**Version `20261208.124900` · 8. Dezember 2026 / 8 December 2026 · Home Assistant 2026.9.0+**

[Deutsch](#deutsch) · [English](#english) · [Documentation / Dokumentation](README.md)

---

<a id="deutsch"></a>
## 🇩🇪 Deutsch

### Neu in Version `20261208.124900` (8. Dezember 2026)

**Erweiterte Verkehrsmittel-Unterstützung**

- **Acht auswählbare Verkehrsmittelgruppen:** Bus, Fernbus, Straßenbahn, S-Bahn, U-Bahn, Regionalbahn (einschließlich schneller Regionalzüge), Fernverkehr (einschließlich Hochgeschwindigkeits- und Nachtzügen) sowie Fähren.
- **Verkehrsmittel je Haltestelle festlegen:** Der Einrichtungsassistent bietet eine Mehrfachauswahl. Die von Transitous an einer Haltestelle gemeldeten Verkehrsarten dienen als Vorauswahl. Mindestens eine Gruppe muss ausgewählt sein.
- **Später anpassbar:** Die Auswahl der Verkehrsarten kann in den Optionen des jeweiligen Integrationseintrags geändert werden, gemeinsam mit der Abfahrtenanzahl und dem Aktualisierungsmodus.
- **Gezielte Fahrplanabfrage:** Die ausgewählten Verkehrsmittel werden als Modi an die Transitous/MOTIS-Abfrage übergeben. Abfahrtsdatensätze enthalten zusätzlich die Verkehrsart (`verkehrsmittel`); die Verarbeitung von Verkehrshinweisen und Streckengeometrien ist auf die unterstützten Verkehrsarten erweitert.
- **Home-Assistant-Theme optional übernehmen:** Im visuellen Karteneditor lässt sich die Verwendung des Dashboard-Themes aktivieren. Alternativ in YAML: `use_home_assistant_theme: true`. Standardmäßig bleibt das eigenständige Kartendesign aktiv.
- **Benutzeroberfläche und Dokumentation:** Deutsche und englische Bezeichnungen, Fehlermeldungen, Automationsbeschreibungen und die README wurden an die verkehrsmittelübergreifende Nutzung angepasst.

**Kompatibilität:** Bereits konfigurierte Haltestellen ohne eigene Verkehrsmittelauswahl verwenden weiterhin Bus und Fernbus als Standard. Bestehende Dashboards bleiben grundsätzlich verwendbar; das neue Theme-Verhalten wird nur bei ausdrücklicher Aktivierung eingeschaltet.

**Aktualisierung:** Über HACS aktualisieren oder die Integration manuell austauschen und anschließend Home Assistant neu starten. Die aktualisierte Dashboard-Ressource erhält über die neue Versionsnummer einen neuen Cache-Schlüssel.

### Vorherige Version `20261023.234716` (23. Oktober 2026)

#### Recorder-Korrektur / Wartungsupdate

- Sensorattribute werden auf ein Recorder-schonendes Größenbudget begrenzt, damit keine Überschreitungen der 16-KiB-Grenze auftreten.
- Die mitgelieferte Lovelace-Karte erhält weiterhin sämtliche Abfahrten, Folgehaltestellen und Verkehrshinweise über eine authentifizierte und entitätsberechtigte WebSocket-Abfrage der bereits zwischengespeicherten Daten.
- Native Automationsauslöser prüfen weiterhin alle verfügbaren Abfahrten; zusätzliche Transitous-Abfragen entstehen nicht.
- Bestehende Haltestellen und Dashboard-Konfigurationen bleiben erhalten. Andere Karten oder Templates, die ausschließlich Sensorattribute auswerten, erhalten künftig eine gekürzte Vorschau.

### Erstveröffentlichung (`20261023.114618`)

**Haltestellen-Abfahrtsanzeige** bringt Bus- und Fernbusabfahrten auf Dein Home-Assistant-Dashboard. Die Integration verwendet Fahrplandaten der öffentlichen **Transitous/MOTIS-API** und verbindet Haltestellensensoren mit einer frei konfigurierbaren Lovelace-Karte, Diagnosedaten und nativen Automationsauslösern.

### Funktionsumfang dieser Veröffentlichung

- **Haltestellenverwaltung:** Ortsbasierte Suche, eigene Sensoren je Haltestelle und gemeinsame Darstellung beliebig vieler eingerichteter Haltestellen über eine durchsuchbare Mehrfachauswahl.
- **Vier Dashboard-Ansichten:** Tabelle, Liste, digitaler Abfahrtsmonitor und interaktive Fahrtverlaufskarte.
- **Abfahrts- und Fahrtinformationen:** Linien, Ziele, Sollzeiten, Prognosen, Countdown, Verspätungen, Ausfälle sowie verfügbare Folgehalte, Steige und Verkehrsunternehmen.
- **Störungen und Datenqualität:** Anzeige größerer Verspätungen, Ausfälle und bereitgestellter Verkehrshinweise einschließlich Kennzeichnung veralteter Daten.
- **Flexibler Karteneditor:** Klar gegliederte Einstellungen, abhängige Anzeigeoptionen, individuelle Spalten und Beschriftungen sowie umfassendes Ein- und Ausblenden einzelner Oberflächenelemente.
- **Schnellfilter und Favoriten:** Direkte Filterung nach Linie und Ziel, browserlokale Linienfavoriten und vollständig deaktivierbare Schnellfilter-Leiste.
- **Präsentationsmodi:** Helle und dunkle Themes, responsive Darstellung, Vollbild und Kiosk-Anzeige für Tablets oder Wanddisplays.
- **Automationen:** Native Auslöser für bevorstehende Abfahrten, Verspätungsschwellen und ausgefallene Fahrten.
- **Intelligente Abfragen:** Dynamisches, datensparendes oder festes Aktualisierungsprofil, Fehler-Backoff und Beachtung serverseitiger Wartezeiten.
- **Diagnose und Zugänglichkeit:** API-Status, Abrufdauer, Diagnoseexport, Tastatur- und Screenreader-Unterstützung sowie deutsche und englische Benutzeroberfläche.

### Installation

**HACS:** Repository als benutzerdefiniertes Repository vom Typ **Integration** hinzufügen, Integration installieren und Home Assistant neu starten.

**Manuell:** Den Ordner `custom_components/haltestellen_abfahrtsanzeige` vollständig in die Home-Assistant-Konfiguration kopieren und Home Assistant neu starten.

Anschließend unter **Einstellungen → Geräte & Dienste** mindestens eine Haltestelle konfigurieren und die Karte `custom:haltestellen-abfahrtsanzeige` zum Dashboard hinzufügen. Die vollständige Anleitung und YAML-Beispiele stehen in der [README.md](README.md).

### Voraussetzungen und Hinweise

- **Home Assistant 2026.9.0 oder neuer** und Zugriff auf `https://api.transitous.org`.
- Für Transitous gelten die [API-Nutzungsbedingungen](https://transitous.org/api/) einschließlich der Vorgaben für quelloffene und nichtkommerzielle Nutzung.
- Echtzeitprognosen, Störungsmeldungen und Streckengeometrien hängen von der jeweiligen Datenquelle ab; ihre Verfügbarkeit kann regional unterschiedlich sein.
- © [OpenStreetMap-Mitwirkende](https://www.openstreetmap.org/copyright). Die Originaldatenquellen und deren Lizenzhinweise sind im [Transitous-Quellenverzeichnis](https://transitous.org/sources/) aufgeführt.
- Der Integrationscode steht unter der [MIT-Lizenz](LICENSE); die Rechte an externen Daten bleiben davon unberührt.

---

<a id="english"></a>
## 🇬🇧 English

### New in version `20261208.124900` (8 December 2026)

**Expanded transport mode support**

- **Eight selectable transport groups:** Bus, coach, tram, suburban rail, subway, regional rail (including regional fast rail), long-distance rail (including high-speed and night rail), and ferry.
- **Choose modes per stop:** The configuration flow provides multi-selection with modes reported by Transitous for the selected stop preselected. At least one group is required.
- **Change selections later:** Transport modes can be updated in each integration entry's options along with the departure limit and polling profile.
- **Mode-specific API requests:** Selected modes are passed to Transitous/MOTIS. Departure records now expose the transport mode (`verkehrsmittel`), and service-alert and route-geometry processing supports the expanded set of modes.
- **Optional Home Assistant theme:** A new visual card-editor option applies the dashboard's theme; the YAML equivalent is `use_home_assistant_theme: true`. The card's own design remains the default.
- **Interface and documentation:** German and English labels, validation errors, automation descriptions and README instructions have been updated for multimodal departures.

**Compatibility:** Existing stops without a saved mode selection continue to default to bus and coach. Existing dashboard configurations remain usable; Home Assistant theme inheritance is opt-in.

**Updating:** Upgrade via HACS or replace the integration manually, then restart Home Assistant. The updated frontend resource receives a new versioned cache key.

### Previous version `20261023.234716` (23 October 2026)

#### Recorder compatibility fix / maintenance update

- Entity attributes now use a Recorder-safe byte budget, preventing the 16-KiB attribute-size warning.
- The bundled Lovelace card still displays the complete timetable, following stops, and service notices through an authenticated, entity-authorized WebSocket read of already cached data.
- Native automation triggers still evaluate all known departures without additional Transitous API calls.
- Existing stop and dashboard configurations remain compatible. Third-party cards or templates reading entity attributes only receive a compact preview.

### Initial public release (`20261023.114618`)

**Haltestellen-Abfahrtsanzeige (Bus Stop Departure Board)** brings local and long-distance bus departures to your Home Assistant dashboard. The integration uses the public **Transitous/MOTIS API** to combine stop sensors, a configurable Lovelace card, diagnostics, and native automation triggers.

### Included in this release

- **Stop management:** City-based search, one sensor per configured stop, and combined departure boards with a searchable multi-select for any number of configured stops.
- **Four dashboard views:** Table, list, digital departure monitor, and interactive trip map.
- **Departure and trip details:** Routes, destinations, scheduled and predicted times, countdown, delays, cancellations, and available following stops, platforms, and operators.
- **Service alerts and data quality:** Significant delays, cancelled departures, available operator notices, and warnings about stale data.
- **Flexible card editor:** Clearly grouped settings, context-aware options, customizable columns and labels, and granular show/hide controls for individual UI elements.
- **Quick filters and favorites:** On-card route and destination filtering, browser-local favorite routes, and a fully optional quick-filter bar.
- **Display modes:** Light and dark themes, responsive layout, fullscreen, and kiosk presentation for tablets and wall displays.
- **Automations:** Native triggers for approaching departures, delay thresholds, and trip cancellations.
- **Smart polling:** Adaptive, economy, or fixed refresh intervals, error backoff, and server-specified retry delays.
- **Diagnostics and accessibility:** API health, request duration, diagnostics export, keyboard and screenreader support, plus a German/English interface.

### Installation

**HACS:** Add the repository as a custom repository of type **Integration**, install it, and restart Home Assistant.

**Manual:** Copy the entire `custom_components/haltestellen_abfahrtsanzeige` folder into your Home Assistant configuration and restart Home Assistant.

Next, configure at least one stop under **Settings → Devices & services** and add the `custom:haltestellen-abfahrtsanzeige` card to a dashboard. Complete setup instructions and YAML examples are available in [README.md](README.md).

### Requirements and important notes

- **Home Assistant 2026.9.0 or later** and access to `https://api.transitous.org`.
- The [Transitous API policy](https://transitous.org/api/) applies, including its open-source and noncommercial usage conditions.
- Realtime predictions, service alerts, and route geometries depend on upstream data feeds; regional availability varies.
- © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). Original data sources and licenses are listed in the [Transitous source directory](https://transitous.org/sources/).
- The integration code is distributed under the [MIT License](LICENSE); external data retains its own licensing requirements.
