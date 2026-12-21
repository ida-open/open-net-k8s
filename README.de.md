# Open NET Kubernetes Adapter

**Sprache:** [English](README.md)

## Was ist Open NET Kubernetes Adapter?

Der Open NET Kubernetes Adapter soll eine unabhängig veröffentlichbare
Bibliothek zur Provisionierung genehmigter Kommunikationsregeln in Kubernetes
über die Kubernetes-API (REST) werden. Open NET bestimmt Sollzustand, Freigaben,
Übernahme und Verifikation; der Adapter soll den produktunabhängigen Zielvertrag
des Open-NET-Frameworks implementieren, ohne eigene Runtime, eigene Datenbank
oder Änderungen am Kern. Er verwaltet NetworkPolicy-Objekte für erlaubte
Kommunikation in freigegebenen Namespaces; Workload-Verwaltung, Services,
Ingress-Routen und allgemeine Cluster-Verwaltung sind nicht Gegenstand.

## Was kann ich heute tun?

Regeln dieser Sektion: ehrlicher Ist-Stand — was **jetzt** läuft, nicht was
geplant ist. Keine Erfolgsmeldung ohne lauffähigen Beleg.

Aktueller Stand: Das Lastenheft ist als Draft vorhanden; Adapter-Code,
ausgefüllte Technik- und Architektursichten sowie ADRs fehlen noch. Vorhanden
sind die Harness-Kommandos:

- `make help` listet die vorhandenen Make-Targets.
- `make baseline-verify` prüft die vendored Baseline `v7.2.0` netzlos auf
  Integrität und Vollständigkeit.
- `make environment-check` prüft die deklarierten Host-Werkzeuge gegen
  `tools/harness/environment-inventory.txt`.
- `make docs-check-host` prüft Doku-Referenzen, sobald `d-check` durch
  `make dcheck-fetch` bereitgestellt wurde.

## Warum Open NET Kubernetes Adapter?

Open NET formuliert genehmigte Kommunikationsregeln; Kubernetes setzt sie als
erlaubende NetworkPolicies um, deren Wirkung von Pod-Selektoren, additiven
Fremdregeln und dem CNI abhängt. Dieser Adapter soll genau diese Regeln in
freigegebenen Namespaces verwalten, ohne Workloads oder das CNI zu konfigurieren.
Fremde additive NetworkPolicies, die eine Isolationszusage beeinträchtigen,
werden erkannt und gemeldet.

## Kerngedanke

Open NET bleibt führend für Sollzustand, Freigaben und Verifikation; der Adapter
setzt ausschließlich die freigegebene Zielvorgabe um. Verwaltete NetworkPolicies
werden über Labels und Annotationen mit festem Schlüssel gekennzeichnet und über
ihre UID identifiziert; Namensgleichheit allein führt nicht zur Übernahme
fremder Regeln.

## Was macht es vertrauenswürdig?

- **Prozess:** [`AGENTS.md`](AGENTS.md) (Hard Rules), [`harness/README.md`](harness/README.md) (Source Precedence, Gates).
- **Verträge:** [`spec/lastenheft.md`](spec/lastenheft.md) (`LH-*`-IDs mit Akzeptanzkriterien); die technischen und architektonischen Sichten liegen in [`spec/specification.md`](spec/specification.md) und [`spec/architecture.md`](spec/architecture.md).
- **Gates:** `make baseline-verify` (Baseline-Integrität), `make environment-check` (Host-Werkzeuge), `make docs-check-host` (Doku-Referenzen) und `make gates` (Gesamtlauf); die Targets und ihre Voraussetzungen zeigt `make help`.
- **Auditierbarkeit:** Entscheidungen in `docs/plan/adr/`, Planung in `docs/plan/planning/`.
