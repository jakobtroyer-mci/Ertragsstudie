import matplotlib.pyplot as plt
import pandas as pd

# =============================================================================
# SCHRITT 1: Excel-Tabelle einlesen & Ertragsdaten bereinigen
# =============================================================================
# Was passiert hier?
# - Wir überspringen die ersten 12 Zeilen (skiprows=12), da dort Metadaten/Header stehen.
# - Wir lesen genau 26 Zeilen ein (nrows=26), was dem Zeitraum 2000 bis 2025 entspricht.
# - Spalten ohne Namen werden über Indizes angesprochen (header=None).
ertrag_excel = pd.read_excel("Tabelle Grünland Ertrag 2000-2025.xlsx", skiprows=12, nrows=26, header=None)

# Das Jahr steht in der zweiten Spalte (Index 1) und wird als Ganzzahl definiert
jahr = ertrag_excel[1].astype(int)

# Warum ersetzen wir Bindestriche?
# Rohdaten enthalten oft "-" für fehlende Werte oder Null-Erträge. Da man mit Text 
# nicht rechnen kann, ersetzen wir das "-" durch "0" und konvertieren die Spalten 
# mit 'pd.to_numeric' in echte Zahlen für die 3 Schnitte: Heu, Gruimat (Grummet) und Pofl.
wiesenzweimähdig = pd.to_numeric(ertrag_excel[5].astype(str).str.replace("-", "0"))
wiesendreimähdig = pd.to_numeric(ertrag_excel[6].astype(str).str.replace("-", "0"))
streuwiesen = pd.to_numeric(ertrag_excel[7].astype(str).str.replace("-", "0"))

# Alles zusammenrechnen, um den jährlichen Gesamtertrag zu erhalten
gesamt_ertrag = wiesenzweimähdig + wiesendreimähdig + streuwiesen


# =============================================================================
# SCHRITT 2: Wetter-CSV einlesen & Aggregieren
# =============================================================================
# Was passiert hier?
# - Die Rohdaten der Wetterstationen werden geladen.
wetter_csv = pd.read_csv("Messstationen Jahreswetterdaten.csv")

# Warum extrahieren wir das Jahr?
# Die 'time'-Spalte enthält oft ein langes Datum (z.B. YYYY-MM-DD). Mit '.str[:4]' 
# schneiden wir uns die ersten 4 Zeichen ab, um das reine Jahr zu erhalten.
wetter_csv["Jahr"] = wetter_csv["time"].str[:4].astype(int)

# Warum gruppieren wir?
# Da mehrere Messstationen Daten liefern, berechnen wir mit '.groupby("Jahr")' und 
# '.mean()' den durchschnittlichen Niederschlag ('rr') pro Jahr in ganz Tirol.
regen_pro_jahr = wetter_csv.groupby("Jahr")["rr"].mean().reset_index()


# =============================================================================
# SCHRITT 3: Datenzusammenführung (Merge)
# =============================================================================
# Warum ist das nötig?
# Wir führen die bereinigten Ertragsdaten und die Wetterdaten über die gemeinsame 
# Schlüsselspalte "Jahr" zusammen. Das stellt sicher, dass der Ertrag und der 
# Regen im Diagramm exakt dem richtigen Kalenderjahr zugeordnet sind.
tabelle_ertrag = pd.DataFrame({"Jahr": jahr, "Ertrag": gesamt_ertrag})
daten_fertig = pd.merge(tabelle_ertrag, regen_pro_jahr, on="Jahr")


# =============================================================================
# SCHRITT 4: Datenvisualisierung (Zwei-Achsen-Diagramm)
# =============================================================================
# Warum zwei Y-Achsen (twinx)?
# Ertrag (in Tonnen) und Niederschlag (in mm) haben komplett unterschiedliche Skalen. 
# Würde man beide auf einer Achse zeichnen, wäre eine Kurve flach und unlesbar.
fig, ax1 = plt.subplots(figsize=(10, 6))

# Linke Achse: Grüne Balken für den Ertrag
ax1.bar(daten_fertig["Jahr"], daten_fertig["Ertrag"], color="green", alpha=0.5, label="Ertrag (t)")
ax1.set_xlabel("Jahr")
ax1.set_ylabel("Ertrag (Tonnen)", color="green")
ax1.tick_params(axis='y', labelcolor='green')

# Rechte Achse spiegeln für den Niederschlag
ax2 = ax1.twinx()
# Blaue Linie mit Punkten für den Regen
ax2.plot(daten_fertig["Jahr"], daten_fertig["rr"], color="blue", marker="o", label="Niederschlag (mm)")
ax2.set_ylabel("Niederschlag (mm)", color="blue")
ax2.tick_params(axis='y', labelcolor='blue')

# Titel und Diagramm-Layout anpassen
plt.title("Tirol: Korrelation Grünlandertrag vs. Niederschlag (2000-2025)")
fig.tight_layout()

# Diagramm anzeigen
plt.show()