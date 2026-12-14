# infra-lab

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**Status: im Aufbau** — echte Historie ab Start, jeder Baustein als Issue → Branch → PR → Review → Merge → Tag.

Homelab als Code: Virtualisierung, Kubernetes, Konfigurationsmanagement und Monitoring — reproduzierbar statt von Hand.

## Bausteine

| # | Baustein | Definition of Done | Status |
|---|---|---|---|
| 01 | VMs auf Proxmox per OpenTofu (Terraform-kompatibel) | `tofu apply` erzeugt 3 VMs, `tofu destroy` räumt auf | offen |
| 02 | Basis-Härtung per Ansible (Benutzer, SSH-Keys, Firewall, Updates) | Idempotent: zweiter Lauf = 0 changed | offen |
| 03 | k3s-Cluster (1 Server, 2 Agents) per Ansible | `kubectl get nodes` = 3 Ready | offen |
| 04 | Ingress + TLS (cert-manager, interne CA) | Demo-App über HTTPS erreichbar | offen |
| 05 | Monitoring: Prometheus + Grafana + Alertmanager | Dashboard + Testalarm | offen |
| 06 | Logging (Loki) | Logs aller Nodes in Grafana | offen |
| 07 | Backup & Restore (etcd/Volumes) | Restore-Test dokumentiert | offen |
| 08 | CI: ansible-lint, tflint, yamllint auf GitHub Actions | Badge grün | offen |

Jeder Baustein liegt in `tasks/NN-name/` mit README: Problem, Lösung, Test, Grenzen.
Keine echten Adressen oder Zugangsdaten im Repo — nur Beispielwerte und `*.example`-Dateien.

## Limitations
Noch kein Baustein abgeschlossen. Läuft auf privater Hardware; Werte im Repo sind Platzhalter.

---
🇬🇧 *Homelab as code: Proxmox + OpenTofu, Ansible hardening, k3s, ingress/TLS, Prometheus/Grafana/Loki, backup & restore, CI. Work in progress.*
