# SubwaySim 2 – Bauarbeiten am Nollendorfplatz (Ansagen-Mod für U1 & U3)

**Fahrzeuge:** HK (IBIS) · A3E / A3L92 / GI (FB7)  
**Autor:** nurisoleil  

Ansagen-Paket für den Pendelverkehr auf der Berliner **U1** und **U3** bei Bauarbeiten rund um den Nollendorfplatz – orientiert an der abgeschlossenen Sanierung von Januar bis Mai 2026.

---

## ✨ Enthaltene Durchsagen & Besonderheiten

* **U1 (`Uhlandstraße → Wittenbergplatz`):**
  * Eigene Informationsansage vor dem Wittenbergplatz sowie Endbahnhof-Durchsage bei der Ankunft am Wittenbergplatz.
* **U3 (`Krumme Lanke → Spichernstraße`):**
  * Eigene Informationsansagen vor dem Fehrbelliner Platz (Umfahrung U7 / SEV U4) sowie vor der Spichernstraße (Umfahrung U9 & U2 / SEV U4) und Endbahnhof-Durchsage bei der Ankunft an der Spichernstraße.
  * *Hinweis: Der Abschnitt `Warschauer Straße → Gleisdreieck` ist aktuell noch nicht enthalten.*
* **Stimmen & Aufbau:**
  * Die Ansagen sind KI-generiert (nicht die Originalstimme von Philippa Jarke, da hierfür keine Rechte vorliegen).
  * Aufbau wie im Original: Zuerst die deutsche Durchsage, anschließend die englische Version mit deutsch ausgesprochenen Stationsnamen.

---

## 📦 1. Inhalt dieses Pakets (`Bauarbeiten Np v1.0.0.zip`)

**Ordner `Mods`:**
* `U1_U_Wt_Bauarbeiten_Np` *(Lua-Skripte für U1 Pendelverkehr)*
* `U3_K_Sno_Bauarbeiten_Np` *(Lua-Skripte für U3 Pendelverkehr)*

**Ordner `Paks`:**
* `U1_U_Wt_Bauarbeiten_Np_v1.pak` *(Audio-Dateien U1)*
* `U3_K_Sno_Bauarbeiten_Np_v1.pak` *(Audio-Dateien U3)*

---

## 🛠️ 2. Installation

1. **Mods-Ordner:** Kopiere die beiden Ordner aus `Mods` in den offiziellen Mod-Ordner von *SubwaySim 2*:
   * **Windows:** `C:\Users\<DeinName>\Dokumente\My Games\SubwaySim 2\Mods\`
   * **macOS:** `~/Documents/My Games/SubwaySim 2/Mods/`  
   *(Falls der Ordner `Mods` noch nicht existiert, bitte einfach neu anlegen.)*
2. **Paks-Ordner:** Kopiere die beiden `.pak`-Dateien aus `Paks` in den `Paks`-Ordner deiner Spielinstallation:
   * `...\SubwaySim 2\SubwaySim2\Content\Paks\`

---

## ▶️ 3. Spielmodus & Aktivierung

1. **Spielmodus wählen:**
   * **Sandboxmodus (empfohlen):** Starte auf der U1 oder U3 in Berlin und stelle dir deinen Fahrweg im Pendelverkehr selbst ein.
   * **Fahrplanmodus:** Ebenfalls nutzbar – sinnvoll ist hier vor allem **U3 Kurs 9 um 20:25 Uhr** (`Krumme Lanke → Spichernstraße`).
   * **Wichtig:** Achte darauf, dass dein Zug bereits auf dem richtigen Abfahrtsgleis bzw. in der richtigen Fahrtrichtung steht (siehe Abschnitt 5)!
2. **Ansagen-Set umschalten:**
   * Drücke im Führerstand die Taste zum Wechseln der Ansagen-Sets (Standard: **`Shift + Y`**), bis oben die jeweilige Baustelle angezeigt wird:
     * `"Baustelle Np - U1 U > Wt"`
     * `"Baustelle Np - U3 K > Sno"`

---

## 🎛️ 4. Bedienung & Routencodes (nur in Richtung Baustelle!)

### Baureihe HK (IBIS)
Linie, Start und Ziel direkt im IBIS auswählen:
* **U1 (`Uhlandstraße → Wittenbergplatz`):** Linie `U1` | Start: `Uhlandstraße` | Ziel: `Wittenbergplatz`
* **U3 (`Krumme Lanke → Spichernstraße`):** Linie `U3` | Start: `Krumme Lanke` | Ziel: `Spichernstraße`

### Baureihen A3E / A3L92 / GI (FB7)
Code eintippen und mit **`ET`** bestätigen (richtiges Abfahrtsgleis beachten, siehe Abschnitt 5):
* **U1 (`Uhlandstraße → Wittenbergplatz`):** **`1761` + `ET`**
* **U3 (`Krumme Lanke → Spichernstraße`):** **`3334` + `ET`** *(bzw. `3330` + `ET`, falls entsprechend eingetragen)*

---

## ⚠️ 5. Wichtig für Startbahnhöfe, Rückfahrten & normale Fahrten

* **Flexibilität je nach Fahrzeug:**
  * **HK (IBIS):** Sehr flexibel – wenn du auf der U3 an einer Zwischenstation in den Pendelverkehr einsteigen möchtest, wähle trotzdem die Route `K > Sno` und spule unten rechts im IBIS einfach bis zu deiner aktuellen Haltestelle vor.
  * **Altbaufahrzeuge (A3E / A3L92 / GI):** Müssen direkt am Startbahnhof (**Uhlandstraße** bzw. **Krumme Lanke**) auf dem regulären Abfahrtsgleis bereitgestellt werden, damit die Stationsweiterschaltung ohne manuelles Türöffnen an den Vorstationen sauber funktioniert.
* **Rückfahrten & regulärer Betrieb:**
  * Die Baustellen-Sets sind ausschließlich für die **Hinfahrt** in den Pendelverkehr (`Uhlandstraße → Wittenbergplatz` bzw. `Krumme Lanke → Spichernstraße`) ausgelegt.
  * Schalte vor der **Rückfahrt** (`Wittenbergplatz → Uhlandstraße` mit `1760 + ET` bzw. `Spichernstraße → Krumme Lanke` mit `3330 + ET`) sowie für alle regulären Fahrten auf der gesamten Linie mit **`Shift + Y`** wieder auf **`"Standard"`** zurück!

---

**Gute Fahrt!** 🚇
