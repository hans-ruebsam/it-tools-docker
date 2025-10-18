
# IT-Tools (Docker Compose)

Dieses Projekt ermöglicht die einfache Bereitstellung der **IT-Tools** Anwendung mithilfe von Docker Compose.

IT-Tools ist eine Sammlung nützlicher **Entwickler- und Systemadministrator-Tools**, die direkt im Browser verwendet werden können, ohne dass eine externe Verbindung erforderlich ist (offline-fähig).

---

## 🛠️ Was sind IT-Tools?

**IT-Tools** ist eine Open-Source-Webanwendung, die eine Vielzahl von Tools für alltägliche Aufgaben im IT-Bereich bietet. Dazu gehören unter anderem:

* **Formatierung:** JSON, XML, YAML, SQL
* **Konvertierung:** Zeitstempel, Base64, Hex, URL
* **Kryptografie:** Generatoren für Passwörter und UUIDs, Hash-Rechner (MD5, SHA etc.)
* **Netzwerk-Tools:** IP-Adress-Informationen, Port-Scanner
* **Text-Tools:** Regex-Tester, Text-Diff-Checker

Die Anwendung läuft vollständig in Ihrem Browser und ist eine schnelle, einfache Alternative zu vielen Online-Tools.

## 🚀 Installation und Start

Die Bereitstellung erfolgt über eine `compose.yaml`-Datei, die den Dienst schnell und zuverlässig startet.

### 1. `compose.yaml`

Die Konfigurationsdatei basiert auf dem offiziellen `corentinth/it-tools` Docker-Image und richtet den Container mit den notwendigen Einstellungen ein:

```yaml
services:
  it-tools:
    image: corentinth/it-tools:latest
    container_name: it-tools
    restart: unless-stopped
    ports:
      - "8080:80"
````

**Erläuterung der Konfiguration:**

| Parameter | Beschreibung |
| :--- | :--- |
| `image` | Verwendet das offizielle Docker-Image `corentinth/it-tools:latest`. |
| `container_name` | Legt den leicht identifizierbaren Namen `it-tools` für den Container fest. |
| `restart` | Stellt sicher, dass der Container automatisch neu gestartet wird, es sei denn, er wurde manuell gestoppt (`unless-stopped`). |
| `ports` | Leitet den internen Port **80** des Containers auf den externen Host-Port **8080** um. |

### 2\. Starten des Dienstes

Um den Dienst zu starten, speichern Sie die oben genannte Konfiguration als `docker-compose.yml` in einem Verzeichnis und führen Sie den folgenden Befehl aus:

```bash
docker compose up -d
```

  * Der `-d` Parameter (detached mode) startet den Container im Hintergrund.

### 3\. Zugriff

Sobald der Container gestartet ist, können Sie über Ihren Webbrowser auf die IT-Tools-Anwendung zugreifen:

➡️ **[http://<IP_ADRESSE_DOCKER_HOST>:8080](http://<IP_ADRESSE>:8080)**

### 4\. Beenden und Entfernen

Um den Dienst zu stoppen und die erstellten Container und Netzwerke zu entfernen, verwenden Sie:

```bash
docker compose down
```



## 🔗 Nützliche Links

  * [Offizielles IT-Tools GitHub-Repository](https://github.com/CorentinTh/it-tools)
  * [Docker Hub Image](https://hub.docker.com/r/corentinth/it-tools)

