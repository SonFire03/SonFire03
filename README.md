# SonFire03

**Cybersécurité défensive · Linux · Automatisation**

Je développe des outils pour auditer des systèmes Linux, exploiter les journaux d’un lab SOC et documenter les investigations. Je travaille principalement avec Python, FastAPI et SQLite, avec une préférence pour les outils qui tournent en local.

[Voir les dépôts publics](https://github.com/SonFire03?tab=repositories)

## Projets phares

- **[IronAudit](https://github.com/SonFire03/IronAudit)** — Audit du durcissement Linux en lecture seule, avec des constats classés par gravité, un score de risque et des rapports pour suivre les corrections.
- **[Mini SOC Dashboard](https://github.com/SonFire03/mini_soc_dashboard)** — Tableau de bord FastAPI et SQLite pour ingérer des logs, repérer des comportements suspects, suivre les alertes et générer des rapports SOC.
- **[IncidentDesk](https://github.com/SonFire03/DFIR_Case_Manager)** — Gestion des dossiers d’incident avec chronologie, notes d’analyse, artefacts, indicateurs de compromission et exports de rapports.
- **[IOCvault](https://github.com/SonFire03/Threat_Intel_Aggregator)** — Gestion locale des indicateurs de compromission. Importe, normalise, déduplique et priorise les IP, domaines, URL et empreintes avant export.
- **[PocketSOC](https://github.com/SonFire03/pocketsoc-termux)** — Boîte à outils en ligne de commande pour le triage, la collecte d’éléments d’investigation et les rapports sur Android avec Termux.

## Autres projets

- **[ADB Manager Pro](https://github.com/SonFire03/adb_manager)** — Console PySide6 pour le diagnostic Android via ADB, avec comparaison de l’état des applications avant et après intervention et export de dossiers de diagnostic.
- **[GestureDesk](https://github.com/SonFire03/GestureDesk)** — Contrôle du bureau Linux par gestes de la main, avec Python, MediaPipe et une caméra USB.

## Stack et outils

![Linux, Ubuntu, Kali Linux, Bash, Python, Docker, FastAPI, Flask, SQLite, Git, GitHub Actions et Raspberry Pi](https://skillicons.dev/icons?i=linux,ubuntu,kali,bash,py,docker,fastapi,flask,sqlite,git,githubactions,raspberrypi&perline=6)

- **Analyse réseau** · Wireshark, TShark, tcpdump et Nmap
- **Labs SOC** · Wazuh et Cowrie
- **Android** · ADB, Termux, Kotlin et Jetpack Compose
- **IA locale** · Ollama

## Comment je travaille

- Je privilégie les contrôles en lecture seule quand l’objectif est d’auditer ou de diagnostiquer un système.
- Je structure les résultats pour qu’ils soient exploitables après l’exécution, avec des constats, des chronologies ou des exports selon le projet.
- J’utilise les tests automatisés et GitHub Actions pour vérifier les changements sur mes principaux outils.
