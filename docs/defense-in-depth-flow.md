# Flux de Défense en Profondeur & Visibilité

Ce schéma illustre une approche multi-couches combinant filtrage périmétrique/applicatif, détection comportementale, observation isolée et centralisation SIEM.

```mermaid
flowchart LR
    subgraph EXT["Sources & Périmètre"]
        TRAFFIC["Trafic Externe & Réseau"]
        WAF["Filtrage Web / WAF (ex. ModSecurity)"]
    end

    subgraph DET["Détection & Observation"]
        IDS_BHV["Détection Comportementale (ex. CrowdSec)"]
        HONEY["Labo / Honeypot Isolé (ex. T-Pot)"]
    end

    subgraph SIEM_ZONE["Centralisation & Réponse"]
        SIEM["SIEM (ex. Graylog) — Corrélation & Alertes"]
        RESP["Qualification, Blocage / Confinement & REX"]
    end

    TRAFFIC --> WAF
    TRAFFIC --> IDS_BHV
    TRAFFIC -.->|"Réseau isolé / dédié"| HONEY

    WAF -->|"Logs HTTP / blocages"| SIEM
    IDS_BHV -->|"Événements & décisions"| SIEM
    HONEY -.->|"Indicateurs & patterns (sans accès prod)"| RESP

    SIEM -->|"Alertes qualifiées"| RESP
    RESP -->|"Ajustement règles, filtres & listes de blocage"| WAF
    RESP -->|"Ajustement règles, filtres & listes de blocage"| IDS_BHV
    RESP -->|"Nouvelles règles de corrélation"| SIEM
