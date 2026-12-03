# SAP Developer Toolkit

Le catalogue Codex `sap-developer-toolkit` réunit quatre plug-ins installables indépendamment.

| Plug-in | Contenu | MCP inclus |
|---|---|---|
| `sap-common` | Skills SAP AI Core et Clean Core | SAP Docs, API Hub, Road Map Explorer et SAP Notes/KBA |
| `sap-abap` | MCP spécialisé ABAP/RAP | ABAP MCP |
| `sap-ui5-fiori` | 29 skills du dépôt officiel UI5 et 2 skills SAP Fiori | UI5 et Fiori officiels |
| `sap-cap` | Les dix skills du dépôt officiel CAP | CAP officiel et hana-cli |

Les quatre plug-ins sont distribués en version `0.0.1`. Les skills qui utilisent des scripts ou des exemples de code séparés renvoient à leur dépôt source.

## Installer dans Codex

Depuis la racine du checkout, ajoutez le catalogue puis choisissez vos plug-ins.

```bash
codex plugin marketplace add .
codex plugin add sap-common@sap-developer-toolkit
codex plugin add sap-abap@sap-developer-toolkit
codex plugin add sap-ui5-fiori@sap-developer-toolkit
codex plugin add sap-cap@sap-developer-toolkit
```

Après publication sur GitHub, ajoutez le catalogue avec `codex plugin marketplace add jchirk/skills --ref master`, puis utilisez les mêmes commandes d’installation. Pour rafraîchir le catalogue Git, utilisez `codex plugin marketplace upgrade sap-developer-toolkit`. Si vous aviez ajouté l’ancien catalogue `jchirk-skills`, installez les plug-ins avec leur nouvel identifiant.

| Environnement | Plug-ins recommandés |
|---|---|
| ABAP ECC, S/4HANA, ABAP Cloud ou RAP | `sap-common` + `sap-abap` |
| SAPUI5 Freestyle, Fiori Elements ou Adaptation Project | `sap-common` + `sap-ui5-fiori` |
| CAP backend | `sap-common` + `sap-cap` |
| CAP avec frontend Fiori | `sap-common` + `sap-cap` + `sap-ui5-fiori` |
| ABAP avec frontend Fiori | `sap-common` + `sap-abap` + `sap-ui5-fiori` |

Chaque plug-in peut être utilisé seul. Les contrôles ABAP côté serveur passent par les outils autorisés du poste, comme ADT. Le toolkit ne fournit aucun connecteur automatique vers l’extension ADT.

Le dossier `docs/` est la documentation du dépôt pour les utilisateurs et les mainteneurs. Les fichiers installés par Codex sont sous `plugins/`, y compris les références locales des skills.

- [Catalogue des skills et MCP](docs/catalog.md)
- [Configuration et sécurité](docs/configuration.md)
- [Registre des sources et mises à jour](SOURCES.md)

## Skills de Matt Pocock

[Voir le dépôt GitHub](https://github.com/mattpocock/skills)
