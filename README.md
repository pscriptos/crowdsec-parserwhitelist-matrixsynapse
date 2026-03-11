# CrowdSec Parser-Whitelist für Matrix/Synapse

Eine Parser-Whitelist für [CrowdSec](https://www.crowdsec.net/), die legitimen Matrix/Synapse-Traffic in NPMplus-Logs vom Parsen ausschließt. Damit wird verhindert, dass Federation- und Client-Anfragen fälschlicherweise als verdächtig eingestuft werden.

## Überblick

| Pfad-Muster | Beschreibung |
|---|---|
| `/_matrix/` | Matrix Federation & Client-Server API |
| `/_synapse/` | Synapse Admin & interne Endpunkte |
| `/.well-known/matrix/` | Matrix Server-Discovery |

## Schnellstart

1. Datei kopieren:
   ```bash
   cp 01-matrix-whitelist.yaml /etc/crowdsec/parsers/s02-enrich/01-matrix-whitelist.yaml
   ```

2. CrowdSec neu starten:
   ```bash
   docker restart crowdsec
   ```

3. Funktion prüfen:
   ```bash
   docker exec crowdsec cscli metrics
   ```

Detaillierte Anleitung: [docs/installation.md](docs/installation.md)

---

<p align="center">
  <img src="https://assets.techniverse.net/f1/git/graphics/gray0-catonline.svg" alt="">
</p>

<p align="center">
<img src="https://assets.techniverse.net/f1/logos/small/license.png" alt="License" width="15" height="15"> <a href="./LICENSE">License</a> | <img src="https://assets.techniverse.net/f1/logos/small/matrix2.svg" alt="Matrix" width="15" height="15"> <a href="https://matrix.to/#/#community:techniverse.net">Matrix</a> | <img src="https://assets.techniverse.net/f1/logos/small/mastodon2.svg" alt="Mastodon" width="15" height="15"> <a href="https://social.techniverse.net/@donnerwolke">Mastodon</a>
</p>