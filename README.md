# CrowdSec-Whitelist für Matrix/Synapse

Zwei enge Whitelists für [CrowdSec](https://www.crowdsec.net/), die bekannte Fehlalarme durch legitimen Matrix/Synapse-Traffic verhindern, ohne Matrix pauschal freizugeben.

Beide Regeln sind seit Dezember 2026 offiziell im [CrowdSec Hub](https://github.com/crowdsecurity/hub/pull/1726) enthalten. Dieses Repo spiegelt den Stand aus dem Hub.

| Regel | Typ | Verhindert |
|---|---|---|
| [`pscriptos/matrix-whitelist`](postoverflows/s01-whitelist/matrix-whitelist.yaml) | Postoverflow (`s01-whitelist`) | `crowdsecurity/http-probing` durch Clients und Federation (404 auf Raum-Status, Events, Dehydrated Device, 403 auf Relations) |
| [`pscriptos/matrix-media-whitelist`](parsers/s02-enrich/matrix-media-whitelist.yaml) | Parser (`s02-enrich`) | `crowdsecurity/http-crawl-non_statics` durch Thumbnail-Bursts (Avatare und Vorschaubilder) |

Freigegeben werden nur genau beschriebene Anfragen (Methode, Status und exakter Pfad). Login, `/_synapse/`, schreibende Anfragen und alles mit Scanner-Payloads im Pfad oder Query-String laufen weiter ganz normal durch alle Szenarien.

## Schnellstart

Ich empfehle die Installation über den Hub, dann kommen Updates automatisch mit `cscli hub upgrade`:

```bash
docker exec crowdsec cscli postoverflows install pscriptos/matrix-whitelist
docker exec crowdsec cscli parsers install pscriptos/matrix-media-whitelist
docker kill -s HUP crowdsec
```

Funktioniert mit allen HTTP-Logs, die CrowdSec mit `http_path`, `http_verb` und `http_status` versieht (z. B. Traefik, NPMplus, nginx).

Manuelle Installation, Prüfung und Umstieg von v1: [docs/installation.md](docs/installation.md)

## Warum nicht mehr `/_matrix/` pauschal?

Version 1.0.0 hat alles unter `/_matrix/`, `/_synapse/` und `/.well-known/matrix/` schon im Parser verworfen. Damit war Matrix für CrowdSec komplett unsichtbar, auch für Brute-Force auf den Login, die Admin-API oder Scanner wie `GET /_matrix/.env`. Die neuen Regeln geben nur noch frei, was nachweislich Fehlalarme ausgelöst hat.

---

<p align="center">
  <img src="https://assets.techniverse.net/f1/git/graphics/gray0-catonline.svg" alt="">
</p>

<p align="center">
<img src="https://assets.techniverse.net/f1/logos/small/license.png" alt="License" width="15" height="15"> <a href="./LICENSE">License</a> | <img src="https://assets.techniverse.net/f1/logos/small/matrix2.svg" alt="Matrix" width="15" height="15"> <a href="https://matrix.to/#/#community:techniverse.net">Matrix</a> | <img src="https://assets.techniverse.net/f1/logos/small/mastodon2.svg" alt="Mastodon" width="15" height="15"> <a href="https://social.techniverse.net/@donnerwolke">Mastodon</a>
</p>
