# IT-Sicherheitsanalyse des Heimnetzes

Dieses Repository dokumentiert die Sicherheitsbetrachtung eines privaten Heimnetzes mit Schwerpunkt auf einer **Tapo-C230-IP-Kamera** und der Absicherung weiterer Netzwerkgeräte. Als Grundlage dienen die Bestandsaufnahme, die Risiko- und Schutzzielbetrachtung, die TOM, ein Netzplan, Konfigurationsnachweise sowie lokale Nmap-Scans.

Betrachtete Komponenten sind insbesondere:

- FRITZ!Box 7590 AX als Router und Firewall
- FRITZ!Repeater im Mesh-Betrieb
- separates WLAN/Gastnetz mit dem Namen `IoT-Netz`
- Tapo C230 als IP-Kamera mit microSD-Speicher
- Brother MFC-J6510DW als Netzwerkdrucker

Die Dokumentation orientiert sich an den BSI-IT-Grundschutz-Bausteinen **NET.1.1 (Netzarchitektur und -design)**, **NET.3.2 (Firewall)** und **SYS.4.4 (Allgemeines IoT-Gerät)**. Sie ist eine private Sicherheitsbetrachtung und kein formaler Nachweis einer vollständigen BSI- oder ISO-Konformität.

## Dateiverzeichnis

### Projekt- und Bestandsdokumentation

| Datei | Inhalt und Zweck |
|---|---|
| `projektarbeit_lf11b.pdf` | Aufgaben- bzw. Planungsunterlage zur Projektarbeit LF11b. Sie enthält die Struktur für Projektbeschreibung, Schutzziele, Systemarchitektur, Nutzergruppen, Zielobjekte, Schutzbedarfsfeststellung, Risikoanalyse und Risikobehandlung. Sie dient als Rahmen für die Projektdokumentation. |
| `Risiken-und-Ziele.docx` | Dokumentation der betrachteten Schutzziele und Risiken. Hier werden die wesentlichen Gefährdungen des Heimnetzes bzw. der Kamera eingeordnet und die daraus abgeleiteten Schutzmaßnahmen festgehalten, welche nach dem Projektabschluss noch nicht behandelt wurden bzw. noch nicht umgesetzt wurden. |
| `Strukturanalyse.docx` | Bestandsaufnahme der betrachteten Zielobjekte und ihrer Beziehungen. Dazu gehören unter anderem Kamera, Router/Firewall, Heimnetz und Endgerät. Außerdem enthält das Dokument die Schutzbedarfsfeststellung und die Zuordnung der BSI-Bausteine. Angaben zu Firmwareständen und Netzparametern sind als dokumentierter Stand zu verstehen und bei Änderungen zu aktualisieren. |
| `Netzplan.xlsx` | Übersicht der Netzwerkstruktur mit Geräten, Rollen, IP-Adresszuordnungen und Repeatern. Der Plan dient dazu, die logische Struktur und die Zuordnung der Geräte zum Heimnetz bzw. IoT-Netz nachvollziehen zu können. Nach Änderungen an Geräten, Adressen oder WLAN-Verbindungen sollte er aktualisiert werden. |
| `TOM_Heimnetz.docx` | Technische und organisatorische Maßnahmen zur Behandlung der festgestellten Risiken. Das Dokument beschreibt unter anderem Netzwerksperren, Firewall-Einstellungen, Zugriffsschutz, physische Maßnahmen, Updates und Dokumentationsaufgaben. Offene bzw. noch zu prüfende Punkte sind nicht als bereits umgesetzt zu verstehen. |
| `Quellen.docx` | Quellen- und Literaturverzeichnis der Projektarbeit. Es dient dazu, verwendete Herstellerinformationen, technische Dokumentationen und BSI-Unterlagen nachvollziehbar zu belegen. |

### BSI-IT-Grundschutz-Checklisten

| Datei | Inhalt und Zweck |
|---|---|
| `Kopie von Checkliste_NET.1.1.xlsx` | Checkliste zum Baustein NET.1.1 „Netzarchitektur und -design“. Sie betrachtet Anforderungen an die Planung, Dokumentation, Segmentierung und Gestaltung des gesamten Heimnetzes. |
| `Kopie von Checkliste_NET.3.2.xlsx` | Checkliste zum Baustein NET.3.2 „Firewall“. Sie betrachtet die Anforderungen an Firewall-Regeln, Filterung, erlaubte Kommunikationsbeziehungen und den sicheren Betrieb der FRITZ!Box-Firewall. |
| `Kopie von Checkliste_SYS.4.4.xlsx` | Checkliste zum Baustein SYS.4.4 „Allgemeines IoT-Gerät“. Sie betrachtet die Absicherung der Tapo-Kamera als IoT-Gerät, zum Beispiel Authentisierung, Updates und Einschränkung des Netzwerkzugriffs. |

> **Qualitätshinweis zu den Checklisten:** Die drei Checklisten sind derzeit **qualitativ schlecht bzw. nicht ausreichend belastbar ausgefüllt**. Insbesondere sind einzelne Anforderungen als „entbehrlich“ markiert, ohne dass die Begründung die konkrete Anforderung ausreichend bewertet. Teilweise fehlen Umsetzungsangaben oder es wird eine Umsetzung angenommen, ohne sie durch eine konkrete Konfiguration oder einen Nachweis zu belegen. Die Checklisten sind daher als **vorläufige Arbeitsstände** zu verstehen und nicht als Nachweis, dass die Anforderungen vollständig erfüllt sind. Vor einer abschließenden Bewertung müssen die Anforderungen einzeln auf Anwendbarkeit geprüft, nachvollziehbar begründet und mit einem belegten Umsetzungsstatus versehen werden.

### FRITZ!Box- und WLAN-Konfiguration

| Datei | Inhalt und Zweck / was damit dokumentiert wird |
|---|---|
| `Anfangsconfig.png` | Zeigt die Auswahlmöglichkeiten zur Internetnutzung eines Geräts in der FRITZ!Box. Die rot markierte letzte Auswahl **„Gerät gesperrt“** wurde gewählt, um den Internetzugriff der Tapo-Kamera zu unterbinden. Laut Hinweis der FRITZ!Box wird dadurch die Internetnutzung sofort gesperrt; die Kommunikation mit anderen Geräten im Heimnetz bleibt jedoch weiterhin möglich. Die Abbildung dokumentiert also die gewählte Maßnahme und zugleich deren Einschränkung: Sie ist keine vollständige Trennung der Kamera vom lokalen Heimnetz. |
| `Ansicht-Fritzbox-nach-sperrung.png` | Zeigt den Zustand nach der Einstellung. In der Geräteliste wird die Kamera als `PetCam` geführt und bei der Internetnutzung steht **„Internetzugang gesperrt“**. Das Bild dokumentiert, wie die FRITZ!Box-Oberfläche nach dem Setzen der Sperre aussieht. Es ist der Konfigurationsnachweis für die aktivierte Internetsperre. |
| `Ansicht_Fritz!Box.png` | Zeigt die Mesh- bzw. Netzwerkübersicht der FRITZ!Box mit den verbundenen Repeatern und Endgeräten. Auf der Routerseite ist außerdem das Gastfunknetz **`IoT-Netz`** aufgeführt. Die Abbildung dient als Überblick über die WLAN-/Mesh-Struktur und dokumentiert, dass das IoT-WLAN als Gastnetz eingerichtet wurde. |
| `firewall stealth.png` | Zeigt die aktivierte Option **„Firewall im Stealth Mode“**. Im beschriebenen Modus verwirft die FRITZ!Box unerwartete Anfragen aus dem Internet, statt auf diese mit ICMP-Kontrollnachrichten zu antworten. Die Einstellung erschwert die Erkennung des Routers bei Portscans, ersetzt aber keine gezielten Filterregeln oder die Prüfung von Portfreigaben. |
| `gast 1.png` | Screenshot aus dem Einrichtungsprozess des IoT-Netzes. Er dokumentiert die Aktivierung des Gastzugangs und die Auswahl des **privaten WLAN-Gastzugangs**. Diese Abbildung zeigt die grundlegende Einrichtung des WLANs, das als `IoT-Netz` verwendet wird. |
| `Gast 2.png` | Zweiter Screenshot aus dem Einrichtungsprozess des IoT-Netzes. Er dokumentiert die zugehörigen Gastnetz-Einstellungen: **„WLAN-Geräte dürfen untereinander kommunizieren“ ist nicht aktiviert**, sodass Gastgeräte nicht direkt untereinander kommunizieren dürfen. **„Internetanwendungen beschränken“ ist aktiviert**; die FRITZ!Box beschränkt damit die Internetanwendungen der Gastnetzgeräte auf Surfen und Mailen. Dies sind die Einstellungen des IoT-Gastnetzes zum Zeitpunkt seiner Einrichtung. Sie sind von der individuellen Option „Gerät gesperrt“ für die Kamera zu unterscheiden. |

### Kamera: physische bzw. hardwarebezogene Absicherung

| Datei | Inhalt und Zweck |
|---|---|
| `kamera pov.jpg` | Zeigt die Kameraperspektive auf das Terrarium. Das Bild dokumentiert eine **physische/hardwarebezogene Schutzmaßnahme**: Durch die Positionierung und Ausrichtung der Kamera wird der erfasste Bereich auf das gewünschte Objekt begrenzt. Die Maßnahme erfolgt über Aufstellort und Blickrichtung der Kamera und nicht über eine Software-Einstellung. Der Screenshot dient als visueller Nachweis des tatsächlich erfassten Bildbereichs. |

### Drucker-Konfiguration

| Datei | Inhalt und Zweck / was damit dokumentiert wird |
|---|---|
| `Drucker IP Filter.png` | Screenshot der Administrationsoberfläche des Brother MFC-J6510DW. Das Druckermodell bietet die Möglichkeit, einen **IPv4-IP-Filter** einzurichten. Damit können IP-Adressen zugelassen oder abgelehnt werden. Im Screenshot ist der IP-Filter aktiviert und „Folgende Adressen erlauben“ ausgewählt; die Adress- und Maskenfelder sind jedoch leer. Das Bild dokumentiert daher die vorhandene Filterfunktion und die aufgerufene Konfigurationsseite, aber noch keine fertig konfigurierte Positivliste. Vor der Aktivierung einer wirksamen Positivliste müssen die benötigten Clients und die Administrator-IP eingetragen und die Erreichbarkeit getestet werden, damit der Zugriff auf die Druckerverwaltung nicht versehentlich verloren geht. |

### Nmap-Scans

Die folgenden Nmap-Bilder zeigen Scans aus dem lokalen Netzwerk. Ein dort als `open` angezeigter Port bedeutet zunächst, dass der Dienst vom verwendeten Scan-Rechner aus erreichbar war. Das ist **kein Beweis**, dass derselbe Dienst aus dem Internet erreichbar ist. Die angezeigten Dienstnamen sind Nmaps Zuordnungen und sollten bei Bedarf durch eine gezielte Dienstidentifikation überprüft werden.

| Datei | Ergebnis des gezeigten Scans | Was damit gemacht werden sollte |
|---|---|---|
| `nmap-cam.png` | Lokaler Scan der Tapo C230 vom **01.12.2026**. Im gezeigten Scan sind TCP **443 (HTTPS)** und **8800** offen; Nmap bezeichnet Port 8800 als `sunwebadmin`. 998 weitere geprüfte TCP-Ports werden als geschlossen angezeigt. | Dokumentiert die lokal erreichbaren Dienste der Kamera. Prüfen, wofür Port 8800 tatsächlich verwendet wird und ob beide Dienste für die gewünschte lokale Nutzung erforderlich sind. Nicht benötigte Dienste sollten – sofern die Kamera dies ermöglicht – deaktiviert oder durch Netzsegmentierung/Firewall-Regeln auf notwendige Quellgeräte beschränkt werden. Der Scan allein sagt nichts über eine Erreichbarkeit aus dem Internet aus. |
| `nmap-printer.png` | Lokaler Scan des Brother-Druckers vom **03.12.2026**. Offen sind TCP **21 (FTP)**, **23 (Telnet)**, **80 (HTTP)**, **515 (Printer/LPD)**, **631 (IPP)** und **9100 (JetDirect)**. 994 weitere geprüfte TCP-Ports werden als geschlossen angezeigt. | Dokumentiert mehrere lokal erreichbare Druckerdienste. Besonders FTP und Telnet sollten darauf geprüft werden, ob sie benötigt werden; beide sind ältere Protokolle und sollten bei Nichtbedarf deaktiviert werden. Auch die unverschlüsselte HTTP-Verwaltung sollte geprüft werden, sofern das Gerät eine sichere Alternative anbietet. Druckprotokolle, die tatsächlich zum Drucken benötigt werden, dürfen nicht ungeprüft deaktiviert werden. Danach erneut scannen und die verbleibenden offenen Dienste dokumentieren. |

## Einordnung der zentralen Konfigurationsmaßnahmen

Die Dokumentation enthält zwei unterschiedliche Maßnahmen, die nicht miteinander verwechselt werden sollten:

1. **IoT-Gast-WLAN (`IoT-Netz`):** Die Screenshots `gast 1.png` und `Gast 2.png` halten die Einstellungen fest, die während der Einrichtung des IoT-Gastnetzes gewählt wurden. Das Gastnetz ist ein separates WLAN-Profil der FRITZ!Box. Die Option zur Kommunikation zwischen Gastgeräten ist deaktiviert; Internetanwendungen sind eingeschränkt.
2. **Individuelle Internetsperre der Kamera:** In `Anfangsconfig.png` ist die Auswahl „Gerät gesperrt“ markiert. `Ansicht-Fritzbox-nach-sperrung.png` zeigt anschließend den Status „Internetzugang gesperrt“. Diese Einstellung blockiert den Internetzugriff des betreffenden Geräts. Die FRITZ!Box weist ausdrücklich darauf hin, dass die lokale Kommunikation mit anderen Heimnetzgeräten weiterhin möglich bleibt.

Die Screenshots dokumentieren die Oberfläche und den eingestellten Zustand. Für einen vollständigen Wirksamkeitsnachweis sollten die gewünschten Kommunikationswege zusätzlich praktisch getestet werden, zum Beispiel der Internetzugriff der Kamera sowie der Zugriff auf die Kamera aus dem normalen Heimnetz und aus dem IoT-Netz.

## Offene Prüf- und Verbesserungsaufgaben

- **Checklisten überarbeiten:** Anforderungen einzeln auf Anwendbarkeit prüfen, „entbehrlich“ nachvollziehbar begründen und Umsetzungsstatus nur mit konkretem Nachweis setzen.
- **IoT-Netz testen:** Prüfen, welche Geräte tatsächlich mit dem IoT-Netz verbunden sind und ob die gewünschte Trennung vom normalen Heimnetz funktioniert.
- **Kamera prüfen:** Lokale offene Ports 443 und 8800 zuordnen und nicht benötigte Dienste einschränken. Zusätzlich prüfen, ob Mikrofon und weitere nicht benötigte Funktionen deaktiviert werden können.
- **Drucker härten:** FTP und Telnet auf Notwendigkeit prüfen, IP-Filter mit einer bewusst festgelegten Positivliste konfigurieren und die Druckfunktion anschließend testen.
- **Dokumentation aktuell halten:** Änderungen an Router, Repeatern, IP-Adressen, Firmwareständen und Filterregeln in Netzplan, Strukturanalyse und TOM nachführen.

## Hinweise zur Interpretation

- Ein Screenshot belegt zunächst den dargestellten Konfigurationszustand, nicht automatisch die vollständige Wirksamkeit einer Sicherheitsmaßnahme.
- Ein lokaler Nmap-Scan beschreibt die Erreichbarkeit aus Sicht des verwendeten Rechners und Netzes. Er ersetzt keinen separaten Test von außen.
- Eine Internetsperre eines einzelnen Geräts ist nicht gleichbedeutend mit einer vollständigen Isolation dieses Geräts vom Heimnetz.
- Die Kameraausrichtung ist eine physische/hardwarebezogene Schutzmaßnahme. Sie ergänzt technische Einstellungen, ersetzt aber weder Zugriffsschutz noch Netzwerksegmentierung.
- Die BSI-Checklisten sind in ihrem aktuellen Zustand nur Arbeitsgrundlage und müssen vor einer belastbaren Bewertung qualitativ überarbeitet werden.
