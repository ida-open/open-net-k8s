# Lastenheft — Open NET Kubernetes Adapter

**Version:** 0.1.0

**Status:** Draft

**Datum:** 2026-12-19

<!--
**Version:** 0.1.0 (`Major.Minor.Patch`). Ab `Accepted` ist der Bump der
Fußabdruck des Change Requests; **welche Stelle** steigt, deklariert dein Repo
in `harness/conventions.md`.
-->

<!--
**Status:** Draft | In Review | Accepted — gilt dem **Dokument**, nicht der
einzelnen Anforderung. Vor `Accepted` frei änderbar, ohne Change Request, ohne
Historie-Zeile; ab `Accepted` ist jede Änderung eine Vertragsänderung.
-->

## 1. Zweck und Geltungsbereich

Open NET Kubernetes Adapter ist eine unabhängig veröffentlichbare Bibliothek zur Provisionierung
genehmigter Kommunikationsregeln in Kubernetes. Open NET bestimmt Sollzustand, Freigaben, Übernahme
und Verifikation; der Adapter setzt ausschließlich die freigegebene Zielvorgabe um und implementiert
den produktunabhängigen Zielvertrag des Open-Net-Frameworks (LH-FA-13 des Open-Net-Lastenhefts).
Keine eigene Runtime, keine eigene Datenbank, keine Änderungen am Kern.

Der Adapter adressiert Kubernetes **als Netzwerk-Zielsystem** über die Kubernetes-API
(REST, Namespace-bezogen). Er verwaltet erlaubende Kommunikationsregeln als NetworkPolicy-Objekte
in freigegebenen Namespaces; fremde NetworkPolicies und andere Kubernetes-Objekte bleiben
unberührt. Workload-Verwaltung, Ingress-Routen, Service-Objekte und allgemeine
Cluster-Verwaltung sind nicht Gegenstand.

Bezugsgrundlage: <https://github.com/ida-open/open-net> (LH-FA-06, LH-FA-07, LH-FA-08, LH-FA-09,
LH-FA-13 des Open-Net-Lastenhefts; die Port-Verträge der BLF-Provisionierung). 

**Geltungsbereich im Ziel:**

- Ein Kubernetes-Cluster je Zielbindung; der Verwaltungsbereich (Namespaces) ist Bestandteil der
  Bindung.
- Ein Cluster ist kein Open-NET-Mandant; die Mandanten der Open-NET-Installation gehören zu deren
  Datenhaltung, welchen ein Auftrag meint, trägt der Aufruf.
- Physisches Löschen von fremdem Regelbestand ist nicht vorgesehen.

## 2. Stakeholder

| Stakeholder            | Erwartung                                             |
| ---------------------- | ----------------------------------------------------- |
| Maintainer             | Unabhängige Releases                                  |
| Cluster-Betrieb        | Kontrollierte Änderungen und Schutz des Fremdbestands |
| Informationssicherheit | Least Privilege, Entzug, Funktionstrennung            |
| Open-NET-Integratoren  | Stabile Ports, unabhängige Bibliothek                 |
| Auditoren              | Nachvollziehbare Zielzustände                         |

## 3. Funktionale Anforderungen

<!--
Regeln dieser Sektion: ID-Schema `LH-FA-<NN>`. Jede Anforderung trägt drei
Pfade — Happy · Boundary · Negative — plus Out-of-Scope. Eine Anforderung,
deren Bedarf ersatzlos entfällt, wird nicht gelöscht, sondern trägt den
Vermerk *zurückgezogen* im Titel; die Nummer bleibt vergeben.
-->

### LH-FA-01 — Einbindung als Netzwerk-Ziel

**Beschreibung:** Der Adapter implementiert den öffentlichen Zielvertrag des Open-Net-Frameworks
ohne Änderungen am Kern; das Framework stellt das Testkit und den simulierten Netzwerk-Zieladapter
als Nachweisgegenstand, der Adapter das produktkonforme Gegenstück.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Eine kompatible Komposition. Wenn: ein Ziel registriert wird. Dann: ist
  der Zieltyp `k8s` verfügbar.
- **Boundary:** Gegeben: Mehrere Zielbindungen auf verschiedene Cluster. Wenn: Aufträge ausgeführt
  werden. Dann: bleiben Sitzungen und Verwaltungsbereiche getrennt.
- **Negative:** Gegeben: Eine nicht erreichbare oder inkompatible Kubernetes-API. Wenn: die Bindung
  geprüft wird. Dann: wird der Adapter nicht freigegeben.

**Out-of-Scope:** Kernänderungen; clusterübergreifende Aufträge.

### LH-FA-02 — Betreiberbindung, Cluster und Zugang

**Beschreibung:** Zugriffe erfolgen ausschließlich über freigegebene Gegenstellen und delegierte
technische Rechte. Die Zielbindung nennt die Cluster-Adresse, den Verwaltungsbereich (Namespaces)
und die technische Identität; die technische Identität ist ein eigener Service Account mit
Client-Zertifikat oder Token mit minimalen RBAC-Rechten auf NetworkPolicies der gebundenen
Namespaces. Zugangsdaten kommen ausschließlich über den Secret-Port, nie aus Quelltext oder
Repository.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Eine gültige Bindung. Wenn: ein Auftrag ausgeführt wird. Dann: wird nur
  der gebundene Cluster in den gebundenen Namespaces angesprochen.
- **Boundary:** Gegeben: Ein Wechsel des Verwaltungsbereichs im Ziel. Wenn: derselbe Auftrag erneut
  läuft. Dann: bleibt die Zuordnung über die stabile Kennung erhalten.
- **Negative:** Gegeben: Ungültige Zugangsdaten oder ein abgelaufenes Token. Wenn: ein Schreiben
  verlangt wird. Dann: werden keine Änderungen durchgeführt.

**Out-of-Scope:** Verwaltung der Cluster-Administratoren; Verwaltung von Service Accounts, RBAC und
Rollen selbst.

### LH-FA-03 — Abbildungsprüfung

**Beschreibung:** Nicht unterstützte Selektoren, Richtungen und Regelkombinationen werden vor
Ausführung abgelehnt; eine Vorgabe wird nie abgeschwächt, um ausführbar zu werden (LH-FA-07 des
Open-Net-Lastenhefts). NetworkPolicies sind ihrer Natur nach erlaubend; abweisende Regeln sind kein
Verwaltungsgegenstand.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Eine unterstützte Regelvorgabe. Wenn: die Abbildungsprüfung des
  Zielvertrags aufgerufen wird. Dann: wird sie ohne Netzwerk geprüft.
- **Boundary:** Gegeben: Ein Grenzfall. Wenn: der Vertrag ausgeführt wird. Dann: bleiben fehlende
  optionale Angaben unverändert.
- **Negative:** Gegeben: Ein nicht unterstützter Selektor oder eine nicht unterstützte Regelart.
  Wenn: die Vorgabe geprüft wird. Dann: wird sie mit Feldpfad abgewiesen.

**Out-of-Scope:** beliebige Kubernetes-Ressourcen; beliebige Custom Resources; NetworkPolicies
jenseits erlaubender Zugriffsregeln.

### LH-FA-04 — Istzustand und Regelidentifikation

**Beschreibung:** Verwaltete Regeln werden eindeutig identifiziert; Wiederverwendung von Namen oder
Selektoren darf keine fremden Regeln übernehmen. Stabile Kennung ist die UID des
NetworkPolicy-Objekts; Name und Namespace sind Abgleichsmerkmale, nicht Identität.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Eine verwaltete NetworkPolicy. Wenn: der Istzustand gelesen wird. Dann:
  werden Kennungen, Zustand und Differenzen geliefert.
- **Boundary:** Gegeben: Ein umbenanntes Objekt. Wenn: der Vorab-Abgleich läuft. Dann: wird es über
  die stabile Kennung erkannt.
- **Negative:** Gegeben: Mehrdeutige Treffer im Vorab-Abgleich. Wenn: geschrieben werden soll. Dann:
  findet kein Schreiben statt.

**Out-of-Scope:** automatische Übernahmeentscheidung.

### LH-FA-05 — Regelanlage und -pflege

**Beschreibung:** Der Adapter legt erlaubende Regeln als NetworkPolicy-Objekte gemäß Auftrag an und
setzt die freigegebenen Pod-Selektoren, Richtungen, Peers, Ports und Regelkombinationen.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Ein freigegebener Anlageauftrag. Wenn: er ausgeführt wird. Dann: entsteht
  genau das verlangte Objekt im gebundenen Namespace.
- **Boundary:** Gegeben: Ein erneuter Auftrag für dieselbe Regel. Wenn: er erneut ausgeführt wird.
  Dann: entsteht kein zweites Objekt.
- **Negative:** Gegeben: Ein fehlender Eigentumsnachweis. Wenn: ein fremdes Objekt betroffen wäre.
  Dann: verhindert der Adapter die Änderung.

**Out-of-Scope:** Verwaltung von Pods, Services und Workloads; Anlage von Namespaces.

### LH-FA-06 — Entzug und Verbindungsverhalten

**Beschreibung:** Der Adapter entfernt verwaltete NetworkPolicy-Objekte gemäß Auftrag. Der Entzug
wirkt auf nachfolgende Pakete; eine Zusage über die Beendigung bestehender Verbindungen wird nicht
ausgesprochen, sondern das Verhalten des Ziels im Anwendungsfall ausgewiesen (LH-FA-07 des
Open-Net-Lastenhefts).

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Eine verwaltete NetworkPolicy. Wenn: ihr Entzug verlangt wird. Dann: wird
  sie entfernt und der Zielzustand gelesen.
- **Boundary:** Gegeben: Eine bereits entfernte Regel. Wenn: derselbe Auftrag wiederholt wird. Dann:
  erfolgt kein unnötiger Schreibzugriff.
- **Negative:** Gegeben: Eine fremde oder geschützte Regel. Wenn: ihr Entzug verlangt wird. Dann:
  wird sie nicht verändert.

**Out-of-Scope:** aktives Beenden bestehender Verbindungen; Eingriffe in Verbindungsstände
außerhalb des verwalteten Regelumfangs.

### LH-FA-07 — Anwendungsorte

**Beschreibung:** Verwaltete Regeln werden an freigegebenen Anwendungsorten (Namespaces samt
Pod-Selektoren) gebunden und abgeglichen; die Bindung ist Teil der Regelvorgabe und der
Positivliste.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Ein freigegebener Namespace. Wenn: eine Regel gebunden wird. Dann: ist die
  Bindung eingerichtet und lesbar.
- **Boundary:** Gegeben: Ein nicht verwalteter Namespace. Wenn: der Abgleich läuft. Dann: bleibt er
  unverändert.
- **Negative:** Gegeben: Ein nicht freigegebener oder fremder Namespace. Wenn: eine Bindung verlangt
  wird. Dann: wird der Auftrag abgewiesen.

**Out-of-Scope:** Anlage und Konfiguration von Namespaces, Pods, Services und Workloads; Cluster-API
jenseits der gebundenen Namespaces.

### LH-FA-08 — Isolations- und Semantiknachweis

**Beschreibung:** Der Adapter weist je Ziel nach: Regelkombination, Rückverkehr und Wirkung
verwalteter Regeln; fremde additive NetworkPolicies, die eine Isolationszusage beeinträchtigen,
werden erkannt und gemeldet, nicht stillschweigend ignoriert. Eine Default-Deny-Zusage gilt nur für
einen nachweislich isolierten Verwaltungsbereich. NetworkPolicies wirken ausschließlich auf Pods,
die von einer Regel ausgewählt werden; nur diese sind isoliert, nicht ausgewählte Pods sind es
nicht. Die Durchsetzung hängt zudem vom eingesetzten Netzwerk-Plugin (CNI) ab.
Konfigurationsverifikation und nachgewiesene
Durchsetzung im Datenpfad sind getrennte Aussagen; ohne Nachweis der CNI-Durchsetzung wird keine
Isolationszusage begründet.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Ein geeigneter Verwaltungsbereich. Wenn: die Semantik nachgewiesen wird.
  Dann: ist die verwaltete Regel eingerichtet und gelesen.
- **Boundary:** Gegeben: Eine fremde additive NetworkPolicy erlaubt weiteren Verkehr. Wenn: die
  eigene Regel verifiziert wird. Dann: wird keine vollständige Isolation bestätigt.
- **Negative:** Gegeben: Ein Cluster ohne nachgewiesene NetworkPolicy-Durchsetzung des CNI. Wenn: der
  Bereich für eine Isolationszusage freigegeben werden soll. Dann: wird die Freigabe verweigert.

**Out-of-Scope:** aktive Erreichbarkeitstests als Teil der Konfigurationsverifikation; Verwaltung
des CNI.

### LH-FA-09 — Bestandsaufnahme und Drift

**Beschreibung:** Der lesbare Regelbestand im zugesagten Umfang wird vollständig und ohne
Schreibzugriff erfasst; Abweichungen und verwaiste Regeln werden erkannt, fremde Regeln gemeldet
(LH-FA-08 und LH-FA-09 des Open-Net-Lastenhefts).

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Mehrere verwaltete NetworkPolicies. Wenn: der Bestand aufgezogen wird.
  Dann: werden alle Regeln im Umfang geliefert.
- **Boundary:** Gegeben: Ein unvollständiger Inventarlauf. Wenn: er ausgewertet wird. Dann: werden
  fehlende Regeln nicht als entfernt gewertet.
- **Negative:** Gegeben: Eine abgeschnittene Antwort. Wenn: sie erkannt wird. Dann: wird sie nicht als
  vollständig ausgegeben.

**Out-of-Scope:** Inventarisierung nicht lesbarer Zielbereiche; Erfassung von Ressourcen außerhalb
des Regelumfangs.

### LH-FA-10 — Sichere Auftragsausführung

**Beschreibung:** Jeder Schreibschritt respektiert die Freigabe und Sperren der ApplySession. Die
Kubernetes-API schreibt je Objekt atomar; Schreibreihenfolge, Teilwirkung und unbekannter Ausgang
über mehrere Objekte hinweg werden kontrolliert behandelt; Erfolg gilt erst mit gelesenem
Zielzustand.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Ein freigegebener Auftrag. Wenn: ein Schreibschritt ansteht. Dann: wird
  die Sitzung vor dem Schreiben geprüft.
- **Boundary:** Gegeben: STOP nach Teilerfolg. Wenn: die Sitzung unterbrochen wird. Dann: werden keine
  weiteren Schreibzugriffe ausgeführt.
- **Negative:** Gegeben: Ein unbekannter Ausgang (Timeout nach dem Schreiben). Wenn: er eintritt.
  Dann: führt er nicht zu blindem Wiederholen.

**Out-of-Scope:** eigene Auftragswarteschlange; clusterübergreifende Atomarität; eigene
Server-Side-Apply-Strategien jenseits des Zielvertrags.

### LH-FA-11 — Fehler und Schutzgrenzen

**Beschreibung:** Fehler werden vertragsgemäß klassifiziert; geschützte und fremde Regeln bleiben
unberührt. Kubernetes-API-Fehler werden auf die Fehlercodes des Vertrags abgebildet, ohne Secrets
oder interne Angaben weiterzugeben; Teilwirkungen werden nicht als vollständiger Erfolg gemeldet;
Konflikte (etwa Versionskonflikt bei gleichzeitiger Änderung) werden als Konflikt, nicht als
unbekannter Ausgang gemeldet.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Ein Kubernetes-API-Fehler. Wenn: eine Antwort ausgewertet wird. Dann: wird
  ein bereinigter Vertragsfehler geliefert.
- **Boundary:** Gegeben: Eine fehlschlagende Änderung nach Teilschritten. Wenn: sie gemeldet wird.
  Dann: wird keine Wirkung des nicht übernommenen Zustands als Erfolg gemeldet.
- **Negative:** Gegeben: Ein Timeout nach dem Schreiben. Wenn: es eintritt. Dann: wird es als
  unbekannter Ausgang behandelt.

**Out-of-Scope:** eigene Freigabe- oder Lebenszykluslogik.

### LH-FA-12 — Eigentumsnachweis

**Beschreibung:** Der Adapter kennzeichnet verwaltete NetworkPolicy-Objekte über Labels und
Annotationen mit festem Schlüssel (Werte aus dem Auftrag; die konkrete Schlüsselwahl ist in der
Specification zu pinnen), damit Eigentumsnachweis und freigegebener Änderungsumfang getrennt
geprüft werden können (LH-FA-08 des Open-Net-Lastenhefts).

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Eine verwaltete Regel. Wenn: sie angelegt wird. Dann: trägt sie die
  Eigentums-Merkmale.
- **Boundary:** Gegeben: Ein Objekt ohne Merkmale mit gleichem Namen. Wenn: der Vorab-Abgleich läuft.
  Dann: wird es als fremd behandelt.
- **Negative:** Gegeben: Widersprüchliche oder fremde Merkmale. Wenn: sie gelesen werden. Dann: führt
  das Schreiben nicht zur Übernahme.

**Out-of-Scope:** beliebige, vom Kunden frei konfigurierbare Labels und Annotationen im Ziel.

## 4. Nichtfunktionale Anforderungen und Randbedingungen

### LH-QA-01 — Sicherheit

**Anforderung:** TLS mit Hostprüfung; eigene technische Identität mit minimalen RBAC-Rechten; keine
Cluster-Admin-Zugangsdaten.

**Nachweis:** Negativtests für Zertifikat, fremde Gegenstelle und geschützte Objekte.

### LH-QA-02 — Mandantentrennung

**Anforderung:** Keine gemeinsam genutzten Sitzungen oder personenbezogenen Logs.

**Nachweis:** Zwei Bindungen und Logprüfung.

### LH-QA-03 — Ressourcenlimits

**Anforderung:** Begrenzte Antwortgrößen, Laufzeiten und Regelbestände; Limits der API und des
Objektbestands werden respektiert und gemeldet.

**Nachweis:** Grenztests; konkrete Abnahmewerte vor Freigabe festlegen.

### LH-QA-04 — Vertragskompatibilität

**Anforderung:** Öffentliche API und Ziel-Port-Contract-Testkit von Open NET verwenden.

**Nachweis:** Alle anwendbaren Vertrags- und Isolationsfälle bestehen.

### LH-QA-05 — Reale Integrationstests

**Anforderung:** Reproduzierbarer Kubernetes-Testcluster (Kandidat: eine lokale Testumgebung wie
kind oder minikube) mit CNI, das NetworkPolicies durchsetzt; Anlage, Abgleich, Entzug, Drift und
Wiederholung gegen den echten Cluster prüfen.

**Nachweis:** E2E-Lauf gegen gepinnte Testumgebung mit dokumentierter CNI-Version.

### LH-QA-06 — Dokumentation

**Anforderung:** Bindung, Rechte, unterstützte Kubernetes- und CNI-Versionen, Grenzen,
Semantiknachweis und Wiederanlauf dokumentieren.

**Nachweis:** Integration anhand Anleitung nachvollziehen.

### LH-QA-07 — Redaction und Bedrohungsregister

**Anforderung:** Kein Secret, Token oder interne Fehlermeldung des Ziels in Logs, Audit oder
Berichten; Eintrag im Bedrohungsregister der Netzwerk-Zielsysteme mit den Risiken von
Service-Account-Zugangsdaten, Namespace-Grenzen, Fremdbestand und Drift.

**Nachweis:** Log- und Auditprüfung; Register-Sicht.

### LH-RB-01 — Library-First

**Anforderung:** Keine eigene Runtime, Datenbank oder Kernänderung.

**Nachweis:** Abhängigkeitsprüfung.

### LH-RB-02 — Lizenz

**Anforderung:** MIT für eigenständigen Adapter vorgesehen.

**Nachweis:** Lizenzprüfung aller Abhängigkeiten und Testumgebungen.

### LH-RB-03 — Schnittstelle

**Anforderung:** Kubernetes-API (REST, NetworkPolicy-Ressourcen in Namespaces) als Kandidat;
Zugangsdaten ausschließlich über den Secret-Port, nie aus Quelltext oder Repository.

**Nachweis:** API-Vertrag und unterstützte Kubernetes-Version vor Freigabe bestätigen.

### LH-RB-04 — Rechte im Ziel

**Anforderung:** Die technische Identität erhält nur RBAC-Rechte auf NetworkPolicy-Ressourcen der
gebundenen Namespaces; die Positivliste für Namespaces, Pod-Selektoren und Regeln ist Bestandteil
der Zielbindung; überlappende unkoordinierte Schreibbereiche werden nicht freigegeben.

**Nachweis:** Prüfung der RBAC-Rechte gegen die Positivliste; Negativtest mit überhöhten Rechten und
überlappenden Bindungen.

## 5. Globale Out-of-Scope-Punkte

Routing, NAT, Load Balancing, TLS-Terminierung, Gateway-Konfiguration (Open-Net-Grenzen), Ingress-
und Service-Objekte, Workload- und Namespace-Verwaltung, RBAC- und Service-Account-Verwaltung,
Verwaltung des CNI, Custom Resources, aktive Erreichbarkeitstests, Benutzeroberflächen, physisches
Löschen außerhalb des Regelumfangs, Quelladapter.

## 6. Glossar

- **Kubernetes:** Container-Orchestrierung mit Namespaces und API-Server.
- **NetworkPolicy:** Namespace-bezogenes Objekt für erlaubende Netzwerkzugriffsregeln.
- **Namespace:** Verwaltungseinheit im Cluster; hier Anwendungsort verwalteter Regeln.
- **Pod-Selektor:** Auswahl der Workloads, auf die eine Regel wirkt.
- **CNI:** Container-Netzwerk-Plugin; zuständig für die Durchsetzung von NetworkPolicies.
- **UID:** stabile Kennung eines Kubernetes-Objekts.
- **Service Account:** technische Identität mit RBAC-Rechten.
- **Positivliste:** Ausschließlich durch die Abbildung verwaltete Regeln und Namespaces.

## 7. Historie

<!--
Ab Status `Accepted` ist jede Änderung an diesem Dokument eine Vertragsänderung;
sie entsteht nur aus einem Change Request. Fußabdruck pro angenommenem CR:
Version-Bump oben plus eine Zeile hier, mit dem CR unter „Verweis".
-->


