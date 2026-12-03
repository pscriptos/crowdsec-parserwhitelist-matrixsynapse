# Installation & Konfiguration

## Voraussetzungen

- CrowdSec (als Docker-Container oder nativ installiert)
- Reverse Proxy mit Access-Log, das CrowdSec parst (z. B. Traefik, NPMplus, nginx)
- Für die Szenarien `crowdsecurity/http-probing` und `crowdsecurity/http-crawl-non_statics` (Collection `crowdsecurity/base-http-scenarios`)

## Installation über den Hub (empfohlen)

```bash
docker exec crowdsec cscli hub update
docker exec crowdsec cscli postoverflows install pscriptos/matrix-whitelist
docker exec crowdsec cscli parsers install pscriptos/matrix-media-whitelist
docker kill -s HUP crowdsec
```

Updates kommen dann mit:

```bash
docker exec crowdsec cscli hub update
docker exec crowdsec cscli hub upgrade
```

## Manuelle Installation

Die Dateien aus diesem Repo in die passenden Stufen kopieren. Bei Docker liegen die Verzeichnisse im gemappten Config-Volume, z. B. `./data/crowdsec/config/`.

```bash
cp postoverflows/s01-whitelist/matrix-whitelist.yaml /etc/crowdsec/postoverflows/s01-whitelist/01-matrix-whitelist.yaml
cp parsers/s02-enrich/matrix-media-whitelist.yaml /etc/crowdsec/parsers/s02-enrich/04-matrix-media-whitelist.yaml
```

Konfiguration prüfen und neu laden:

```bash
docker exec crowdsec crowdsec -t
docker kill -s HUP crowdsec
```

Manuell kopierte Dateien tauchen in `cscli` als `local` auf und bekommen keine Updates aus dem Hub.

## Umstieg von v1.0.0

Die alte Parser-Whitelist `my/matrix-whitelist` (alles unter `/_matrix/` pauschal) muss entfernt werden, sonst greift sie weiterhin vor allen Szenarien:

```bash
rm /etc/crowdsec/parsers/s02-enrich/01-matrix-whitelist.yaml
```

Danach die neuen Regeln wie oben installieren und CrowdSec neu laden.

## Überprüfung

### Geladene Regeln

```bash
docker exec crowdsec cscli postoverflows list | grep matrix
docker exec crowdsec cscli parsers list | grep matrix
```

### Parser testen

Mit `cscli explain` lässt sich prüfen, ob eine Thumbnail-Anfrage aus dem eigenen Log vom Parser freigegeben wird (Beispiel Traefik):

```bash
grep '/thumbnail/' /pfad/zum/traefik/access.log \
  | grep '"DownstreamStatus":200' \
  | tail -n 1 \
  | docker exec -i crowdsec cscli explain -f- --type traefik
```

In der Ausgabe sollte die Whitelist als Treffer erscheinen:

```
├ s02-enrich
|	├ 🟢 pscriptos/matrix-media-whitelist (~2 [whitelisted])
```

Der Postoverflow wirkt erst auf ein fertiges Alert und lässt sich deshalb nicht mit einer einzelnen Zeile testen. Seine Wirkung zeigen die Metriken.

### Metriken

```bash
docker exec crowdsec cscli metrics show whitelists
```

## Funktionsweise

### `pscriptos/matrix-whitelist` (Postoverflow)

Der Postoverflow prüft ein fertiges Alert von `crowdsecurity/http-probing`. Verworfen wird es nur, wenn **alle** Anfragen darin `GET` sind und auf eine dieser Regeln passen:

| Status | Pfad | Grund |
|---|---|---|
| `404` | `/_matrix/client/(r0\|v3)/rooms/{roomId}/state/m.room.encryption` | Clients fragen für jeden Raum den Verschlüsselungsstatus ab, unverschlüsselte Räume antworten laut Spec mit `404`. |
| `404` | `/_matrix/client/(r0\|v3)/rooms/{roomId}/event/{eventId}` | Clients lösen den Ursprung von Antworten und Threads auf. Unbekannte oder nicht sichtbare Events antworten mit `404`. |
| `403` | `/_matrix/client/v1/rooms/{roomId}/relations/{eventId}[/{relType}[/{eventType}]]` | Kommt zusammen mit der Anfrage oben. Für Räume, in denen der Nutzer nicht (mehr) ist, antwortet Synapse mit `403` (`M_FORBIDDEN`). |
| `404` | `/_matrix/client/unstable/org.matrix.msc3814.v1/dehydrated_device` | Clients prüfen beim Start, ob ein Dehydrated Device existiert ([MSC3814](https://github.com/matrix-org/matrix-spec-proposals/pull/3814)). |
| `404` | `/_matrix/federation/v1/event/{eventId}` | Andere Homeserver holen Events nach, die dieser Server nicht kennt. |

Ist auch nur eine andere Anfrage im Alert (z. B. `GET /_matrix/.env`), wird es ganz normal ausgelöst.

### `pscriptos/matrix-media-whitelist` (Parser)

Matrix-Clients laden die Avatare und Vorschaubilder eines Raums auf einen Schlag. Die Thumbnails haben keine Dateiendung und gelten daher nicht als statische Ressourcen, was `crowdsecurity/http-crawl-non_statics` auslöst.

Freigegeben werden nur `GET`-Anfragen mit Status `200` oder `304` auf:

| Pfad | Hinweis |
|---|---|
| `/_matrix/client/v1/media/thumbnail/{serverName}/{mediaId}` | aktueller Endpunkt |
| `/_matrix/media/v3/thumbnail/{serverName}/{mediaId}` | veraltet, wird von Clients (z. B. Element) für ältere Medien noch genutzt |

Servername, Media-ID und Query-String sind auf die Zeichen beschränkt, die die Spec erlaubt (`width`, `height`, `method`, `animated`, `allow_remote`, `timeout_ms`, `allow_redirect`). Anfragen mit Scanner-Payloads, fehlgeschlagene Thumbnails (`4xx`) und alle anderen Pfade laufen normal durch alle Szenarien.

Das ist bewusst ein Parser und kein Postoverflow: `http-crawl-non_statics` behält von einem Alert nur die letzten 5 Anfragen (`cache_size: 5`), ein Postoverflow könnte den Crawl also nicht vollständig prüfen.

### Bewusst nicht freigegeben

- `/_matrix/client/*/login` und alle anderen Anmelde-Endpunkte
- `/_synapse/` (Synapse Admin-API)
- Anfragen, die nicht `GET` sind
- `403` auf allen anderen Pfaden: Die stammen oft vom Reverse Proxy oder Bouncer und nicht von Synapse selbst.

## Eigene Erweiterungen

Neue Pfade bitte nur mit einer echten Log-Zeile als Beleg ergänzen und eng halten (Methode, Status, exakter Pfad inkl. optionalem Query-String). Traefik schreibt den Query-String mit in `http_path`, ein `$` am Ende greift sonst nicht.
