# databricks_spark-declarative-Pipeline_bike_Share
## Git-Integration
Technische Ziel ist es: der Code von Anfang an versioniert und könnte man ihn über GitHub verwalten

**Das Projekt: Zu lösendes Problem:**
Ein Fahrradverleihunternehmen erfasst täglich Millionen von Mietvorgängen – die Abholung und Rückgabe von Fahrrädern an Hunderten von Stationen –, doch diese Daten sind unvollständig; sie enthalten doppelte Fahrten und fehlende Stations-IDs. Mein Ziel ist es, eine zuverlässige Pipeline zu entwickeln, die Rohdaten in verlässliche Analysedaten umwandelt. Dies ermöglicht es mir, Fragen zu beantworten wie: Wie viele Fahrten absolviert jedes Fahrrad pro Tag? Welchen Umsatz erzielt jedes Fahrrad? Und an welchen Stationen beginnen und enden die Fahrten der einzelnen Fahrräder?

**Projektziel?**
Entwicklung einer vollständigen, deklarativen Spark-Pipeline, die Rohdaten aus der Quelle einliest, zu sauberen, strukturierten Tabellen aufbereitet und zu geschäftsrelevanten Analyseergebnissen aggregiert.

Unter der Annahme, dass die CSV-Datei kontinuierlich von der Quelle hochgeladen wird:
Schritte
-- Einrichtung der Umgebung: Standardspeicherort für Daten-Assets vs. (Katalog & Schema) im Konfigurationsbereich
  Standardspeicherort für Daten-Assets (oberer Bereich): Standard-Katalog: `mycatalog`, Standard-Schema: `myschema`. Dies sind Einstellungen auf Pipeline-Ebene, die der Pipeline-Engine mitteilen, wo meine Datensätze       veröffentlicht werden sollen.Diese definieren den Metadaten-Namensraum, in dem meine Tabellen registriert und abfragbar gemacht werden. Beispiel: `catalog=main`, `schema=bronze` → Tabellen erscheinen als `main.bronze.my_table`.Hier erscheint die Tabelle im Unity Catalog für Abfragen, Governance und Auffindbarkeit.
-- Schreiben einer Python-Datei, die die deklarative Spark-Pipeline definiert.
