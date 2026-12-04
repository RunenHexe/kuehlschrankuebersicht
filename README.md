# 🧊 Kühlschrank-Inhaltsübersicht (PWA)

Eine mobile-optimierte, installierbare Progressive Web App (PWA) zur einfachen Verwaltung des Kühlschrank-Vorrats – **100% lokal, datenschutzfreundlich und ohne Server**.

Die App berechnet die verbleibende Restmenge deiner Lebensmittel anhand deines individuellen Konsumverhaltens (gleitender Durchschnitt der letzten 5 Verbräuche) und sortiert deinen Vorrat automatisch nach Dringlichkeit.

---

## 🚀 Features

- **📱 Mobile First UI:** Entwickelt für die nahtlose Touch-Bedienung auf Smartphones.
- **📊 Automatische Restmengen-Berechnung:** 
  - Errechnung der Haltbarkeit basierend auf einem 5-Verbräuche-Durchschnitt.
  - Sonderbehandlung für den Erstkauf (Anzeige von **`?`**).
  - Farbcodierter Fortschrittsbalken (Grün > 50%, Gelb 20–50%, Rot < 20%).
- **🔄 Verbraucht & Nachgekauft Workflows:** 
  - Aufbrauchen aktualisiert automatisch das historische Verbrauchsmuster.
  - Nachkaufen setzt das Kaufdatum schnell auf den heutigen Tag.
- **📲 Installierbare PWA:** Kann auf iOS (Safari -> *Zum Home-Bildschirm*) und Android (Chrome Prompt) direkt als native App installiert werden.
- **📴 100% Offline-fähig:** Funktioniert dank lokalem Browser-Speicher (`localStorage`) und Service Worker ohne Internetverbindung.
- **🔍 Suche & Filterung:** Schnellsuche für vorhandene Lebensmittel.

---

## 🧮 Logik der Restmengen-Berechnung

1. **Erstkauf (Kaltstart):**
   Solange noch keine historischen Verbrauchsdaten existieren (`history = []`), wird die Restmenge als **`?`** gekennzeichnet und am Ende der aktiven Liste einsortiert.

2. **Folgekäufe (ab dem 1. Verbrauch):**
   - **Verbrauchs-Durchschnitt ($T_{durchschnitt}$):** Mittelwert der letzten maximal 5 Verbrauchszeiträume in Tagen:
     $$T_{durchschnitt} = \frac{\sum \text{history}}{\text{Anzahl Einträge (max 5)}}$$
   - **Vergangene Zeit ($T_{vergangen}$):** Differenz zwischen aktuellem Datum und Kaufdatum:
     $$T_{vergangen} = \text{Heute} - \text{Kaufdatum}$$
   - **Restmenge (%):**
     $$\text{Restmenge (\%)} = \max\left(0, \frac{T_{durchschnitt} - T_{vergangen}}{T_{durchschnitt}} \times 100\right)$$

---

## 📦 Installation & Benutzung

Da die Anwendung in einer einzigen `index.html`-Datei gebündelt ist, sind keine Build-Tools oder Node.js erforderlich.

1. **Lokal ausführen:**
   - Lade die `index.html` herunter.
   - Öffne die Datei direkt in einem modernen Browser (z. B. Chrome, Safari, Firefox, Edge).

2. **Auf dem Smartphone installieren:**
   - Hoste die `index.html` auf einem beliebigen Webspace / GitHub Pages (HTTPS ist für PWAs zwingend erforderlich).
   - Öffne die URL auf deinem Smartphone.
   - **iOS (Safari):** Tippe auf das Teilen-Symbol und wähle **„Zum Home-Bildschirm“**.
   - **Android (Chrome):** Tippe auf den Banner **„App installieren“** im Header oder über das Drei-Punkte-Menü.

---

## 💾 Datenstruktur (JSON)

Alle Daten werden im `localStorage` unter dem Schlüssel `kuehlschrank_items_v1` im folgenden Format abgelegt:

```json
[
  {
    "id": "demo-1",
    "name": "Hafermilch 1L",
    "stueckzahl": 2,
    "kaufdatum": "2026-12-01",
    "history": [6, 7, 5],
    "status": "active"
  }
]
```

---

## 🛠️ Verwendete Technologien

- **HTML5 & Vanilla JavaScript (ES6+):** Reines JavaScript ohne Framework-Overhead.
- **Tailwind CSS:** Modernes Utility-First CSS Framework via CDN.
- **Lucide Icons:** Schlanke Open-Source Icon-Bibliothek.
- **Service Worker & Web App Manifest:** Für PWA-Funktionalität und Offline-Support.
```
