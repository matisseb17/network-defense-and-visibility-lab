# Network Defense & Visibility Lab (`network-defense-and-visibility-lab`)

> **Blueprint de détection, filtrage et observabilité** — Articulation d'outils complémentaires sur plusieurs couches du modèle OSI pour réduire la surface d'exposition, limiter le bruit réseau et accélérer la détection d'incidents.

Note de confidentialité : Ce dépôt présente une architecture générique et anonymisée à but illustratif et pédagogique. Aucune donnée réelle, IP de production, configuration sensible ou information confidentielle n'y figure.
---

## 1. Contexte & Problématique

Dans un environnement connecté exposé à des menaces automatisées et ciblées (scan de ports, brute-force, tentatives d'exploitation web, mouvements latéraux), s'appuyer sur un seul dispositif de sécurité ne suffit pas. L'enjeu d'architecture est de **combiner détection comportementale, filtrage périmétrique/applicatif et centralisation d'événements** sans noyer les équipes sous les faux positifs.

### Constats & Enjeux
* **Volume élevé d'attaques automatisées :** exposition continue des services accessibles à des tentatives de connexion répétées et scans.
* **Couverture multi-couches :** nécessité de surveiller à la fois les comportements réseau/système et les requêtes applicatives/web.
* **Qualité de la détection :** transformer des volumes bruts de journaux en alertes exploitables pour qualifier rapidement un incident réel.

---

## 2. Architecture de Défense en Profondeur

L'approche repose sur la complémentarité des briques plutôt que sur un outil unique :

1. **Centralisation & Corrélation (SIEM type Graylog) :**
   * Agrégation des journaux provenant des équipements réseau, pare-feux, serveurs et services exposés.
   * Normalisation via pipelines, tableaux de bord de pilotage et règles d'alerte sur comportements anormaux (ex. accès inhabituels, tentatives d'élévation de privilèges).
2. **Détection Comportementale & Blocage Automatisé (approche type CrowdSec) :**
   * Analyse des motifs d'attaque dans les journaux (brute-force SSH/web, comportements anormaux) afin d'identifier les sources malveillantes et d'appliquer des mesures de blocage/restriction sur les périmètres exposés.
3. **Filtrage Applicatif / WAF (approche type ModSecurity) :**
   * Inspection des requêtes HTTP/HTTPS en amont des applications web pour détecter et bloquer les schémas d'exploitation courants (injections, contournements, requêtes anormales).
4. **Observation & Veille Adversaire (approche Honeypot isolé type T-Pot) :**
   * Déploiement d'un environnement d'observation isolé et cloisonné pour analyser les techniques d'attaque, les ports/services ciblés et les sources récurrentes, afin d'enrichir les règles de détection et de filtrage.

---

## 3. Compromis d'Architecte & Retours d'Expérience

| Axe | Bénéfice observé | Limite / Vigilance en exploitation |
| :--- | :--- | :--- |
| **Corrélation SIEM** | Vision transversale des événements et détection rapide des anomalies critiques. | Exige un réglage fin des règles et seuils pour éviter la fatigue opérationnelle liée aux faux positifs. |
| **Blocage automatisé** | Réduction rapide du bruit réseau face aux scans et attaques automatisées. | Nécessite une configuration rigoureuse des listes d'exclusion et scénarios pour éviter tout blocage légitime. |
| **Honeypot / Veille** | Compréhension concrète des vecteurs d'attaque et des comportements adverses. | Doit rester strictement isolé du réseau de production et exploité comme source d'enrichissement, pas comme une protection directe. |

---

## 4. Structure Prévue du Dépôt

```text
network-defense-and-visibility-lab/
├── README.md
└── docs/
    ├── defense-in-depth-flow.md   # Diagramme Mermaid des couches (périmètre, WAF, détection, SIEM, labo)
    └── incident-triage-workflow.md  # Étapes de qualification, confinement, éradication et retour d'expérience


