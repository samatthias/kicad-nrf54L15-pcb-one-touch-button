# nRF54L15 One-Button Touch Switch

Eine kompakte, batteriebetriebene Funk-Taster-Platine auf Basis des **Seeed Studio XIAO nRF54L15** (BLE / Thread / Matter) und des kapazitiven Touch-Controllers **TP223-6BA**.

![3D-Ansicht der Platine](docs/nrf54l15-one-button-switch_top_layer.png)
![3D-Ansicht der Platine](docs/nrf54l15-one-button-switch_bottom_layer.png)


## Hardware-Übersicht

* **Mikrocontroller:** Seeed Studio XIAO nRF54L15 (SMD-Montage)
* **Eingabe:** Kapazitiver Touch-Sensor über **TP223-6BA** (SOT-23-6)
* **Platinen-Spezifikationen:** 2-lagiges PCB, optimiert für die Fertigung & SMD-Bestückung bei JLCPCB
* **CAD-Tool:** KiCad (inklusive aller projektspezifischen Bibliotheken und 3D-Modelle)

## Repository-Struktur

```text
├── docs/               # Datenblätter, Bilder und Schaltplan-PDFs
├── hardware/           # KiCad-Projektdateien (.kicad_pro, .kicad_sch, .kicad_pcb)
│   └── libs/           # Projektspezifische Symbole, Footprints (.pretty) & 3D-Modelle
├── .gitignore          # Schließt Backups, Cache-Dateien und lokale Build-Ordner aus
├── LICENSE             # Open-Hardware-Lizenz
└── README.md           # Projektübersicht
```

## Fertigungsdaten (Gerber, BOM & CPL)

Generierte Fertigungsdaten (`production/`) werden nicht im `main`-Branch versioniert, um saubere Git-Diffs zu erhalten. 

Fertige, geprüfte Produktionspakete (`gerber.zip`, `bom.csv`, `positions.csv`) für die direkte Bestellung bei **JLCPCB** findest du unter **[Releases](../../releases)**.

## Projekt lokal öffnen

1. Repository klonen:
   ```bash
   git clone https://github.com
   ```
2. Die Datei `hardware/nrf54l15-one-button-switch.kicad_pro` in **KiCad 10.x** öffnen.
3. Alle verwendeten Symbole, Footprints und 3D-Modelle sind relativ über `${KIPRJMOD}` eingebunden und stehen ohne zusätzliche Konfiguration direkt zur Verfügung.
