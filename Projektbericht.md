# Management Summary
# Vision Statement
# Vorgehensmodell
# Ausgangslage
## Produktfunktionalitäts-Anforderungen
## Weitere Anforderungen
# Konzept
# Marktanalyse
# Nutzeranalyse
# Lastenheft
## ▪ "Assemblia" | Team 7
## ▪ Versionshistorie
Version 0.5 / 25.05.22 / Team 7 / Erste Version nach ANSI/IEEE 830
## 1. Einleitung
### 1. Zweck 
Dieses Lastenheft dient zur Spezifikation der, durch den Auftraggeber gestellten, Anforderungen an die Software.
### 2. Umfang
Bei der zu entwickelnden Software handelt es sich um ein 2D-Rollenspiel im Singleplayer. 

Der Spieler soll einer vordefinierten Geschichte durch verschiedene Level folgen. Die Handlung wird durch Quests und im Gespräch mit NPCs erfahren. Dabei wird der Spieler mit unterschiedlichen Gegnern konfrontiert, die in einem rundenbasierten Kampfsystem bekämpft werden. Sowohl der Spieler als auch die Gegner sollen im Besitz mehrerer Waffen sein, die an unterschiedlichen Körperteilen ausgerüstet werden können.

### 3. Erläuterungen zu Begriffen und / oder Abkürzungen

- Dungeon: Ein spezielles Level, in dem Gegner und jeweils ein Endgegner vorhanden sind. 
- Item: Ein Objekt in der Spielwelt, welches vom Spieler eingesammelt und auf verschiedene Arten benutzt werden kann.
- Miniflow: Eine minimale 2D Game Engine welche speziell für Assemblia entwickelt wurde.
- NPC: Non-Playable Character. Eine Figur im Spiel, die nicht vom Spieler kontrolliert werden kann.
- Overworld: Das hauptsächliche Level des Spiels, von welchem aus alle anderen Level (Dungeons) zugänglich sind.
- Protagonist: Eine einzigartige Figur im Spiel, welche vom Spieler kontrolliert wird.
- Spieler: Die menschliche Person, welche das Produkt nutzt.
- TPS: Ticks Per Second; Bezeichnet die Anzahl von Updates die der Code von Assemblia in einer Sekunde durchläuft.

### 4. Verweise auf sonstige Ressourcen oder Quellen

Link zu Vulkan-Spezifikationen: https://www.khronos.org/registry/vulkan/specs/1.3-extensions/html/vkspec.html ///Namen, Patente, Standards
### 5. Übersicht
Dieses Lastenheft folgt der ANSI/IEEE 830 Norm und beschreibt daher im nächsten Abschnitt zuerst das Softwareprodukt an sich näher. Dabei soll auf Produktperspektive und -funktionen, Benutzermerkmale, Einschränkungen auf der Entwicklerseite, und Annahmen, bzw. Abhängigkeiten, eingegangen werden. Im dritten und letzten Abschnitt werden die spezifischen Anforderungen an das Produkt behandelt, u.a. funktionale sowie nicht-funktionale Anforderungen, externe Schnittstellen, sowie die aus unserem Design resultierenden Einschränkungen. Außerdem beinhaltet sind Anforderungen an Perfomance und Qualität.
## 2. Allgemeine Beschreibung des Softwareprodukts
### 1. Produktperspektive
Videospiele sind heutzutage eine der am weitesten verbreiteten Formen von Entertainment. Assemblia hebt sich von anderen Produkten auf diesem Markt vor allem durch ein ausgeklügeltes Kampf- und Lootsystem ab. In Kämpfen muss der Spieler auf bestimmte Körperteile und dort befestigte Waffen zielen, um Gegner möglichst effizient ausschalten zu können. Besiegte Gegner hinterlassen Waffen, die der Spieler selbst an bestimmten Körperteilen anbringen kann. Durch diese beiden Komponenten und die dadurch entstehenden Möglichkeiten wird unserem Rollenspiel eine große taktische Tiefe hinzugefügt.
### 2. Produktfunktionen
Bewegung:
Der Spieler kann den Protagonisten im Spiel durch die Overworld und Dungeons frei bewegen. Limitiert wird die Bewegung nur durch die Geograhie der Levels.

Inventarsystem:
Der Spieler kann zu jeglicher Zeit durch Knopfdruck ein Inventar öffnen und dort die Items einsehen, welche momentan im Besitz sind. Items sind nach Kategorien sortiert und können durch Mausklick oder Tastendruck ausgewählt werden.

Waffen ausrüsten:
Der Spieler kann verschiedene Waffen an verschiedenen Körperteilen des Protagonisten anbringen oder entfernen.

Kampfsystem:
Der Spieler soll verschiedene Gegner in einem rundenbasierten Kampfsystem bekämpfen können. 

Dialogsystem:
Der Spieler kommuniziert im Spiel über ein Dialogfeld mit verschiedenene NPCs.

## 3. Benutzermerkmale
Spieler:
Unsere Zielgruppe sind Männer und Frauen im Alter von 13-27 Jahren. Die Person ist schon mit den grundlegenden Funktionen von Videospielen vertraut und investiert pro Woche zumindest etwas Zeit in digitale Spiele. Spieler können das Programm nur ausführen, aber nicht selbst modifizieren oder Dateien bearbeiten.
### 4. Einschränkungen
Das Produkt ist nur für PC entwickelt und nicht auf andere Plattformen übertragbar. Der Grafikstil (Pixelart) und die 2D-Perspektive sind vom Auftraggeber vorgegeben.
### 5. Annahmen und Abhängigkeiten
-n/a-
## 3. Spezifische Anforderungen
### 1. Funktionale Anforderungen
--> erst später
### 2. Nicht-funktionale Anforderungen
--> erst später
### 3. Externe Schnittstellen
Das System ist in sich selbst abgeschlossen und hat keinerlei externe Schnittstellen.### 4. Einschränkende Faktoren
Der Artstyle muss in Pixelart gehalten werden, das Kampfsystem muss rundenbasiert sein. Ansonsten wurde den Designern keine weiteren Vorschriften gemacht. 
### 5. Anforderungen an Performance
Wir als Team stellen sehr hohe Anforderungen an unsere Performance, weshalb wir uns auch für daten-orientiertes Design entschieden haben. Der wünschenswerte minimale Standard liegt bei 300 FPS und 64TPS auf einem PC mit folgenden Spezifikationen:
- Vulkan-kompatible GPU, unterstützt mindestens Vulkan 1.1

- 384MB V-RAM

- 512MB RAM

- CPU mit 4 logical cores

- Genug Speicherplatz für das endgültige Produkt und Speicherstände
### 6. Qualitätsanforderungen
Robustheit: Sehr Wichtig

Effizienz: Sehr Wichtig

Korrektheit: Sehr Wichtig

Kompatibilität: Wichtig

Portierbarkeit: Weniger Wichtig

Benutzerfreundlichkeit: Sehr Wichtig

Zuverlässigkeit: Sehr Wichtig
### 7. Sonstige Anforderungen
Unserem Team ist es sehr wichtig neben den bereits genannten Anforderungen die Accessibility unseres Produkts möglichst hoch zu gestalten. Konkret bedeutet dies beispielsweise eine Steuerung, welche auch nur per Maus funktional ist, farbenblindfreundliche Color-Palettes, und deutlich lesbare Schriftgrößen und -arten.
# Aufwandsschätzung
# Angebot
# Vertrag
# Pflichtenfeld
# Software & Systementwurf
# eER-Diagramme