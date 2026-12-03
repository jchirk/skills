# Configuration et sécurité

Le catalogue déclare les quatre plug-ins sous `.agents/plugins/marketplace.json`. Chaque manifeste Codex référence ses propres skills et, le cas échéant, son fichier MCP. Les skills fonctionnent aussi avec les sources documentaires directes et les outils du projet. Les conventions, releases et commandes de validation du projet priment.

## MCP npm

Codex enregistre les MCP déclarés quand vous installez leur plug-in. SAP Docs, API Hub, Road Map Explorer et SAP Notes sont dans `sap-common`, ABAP MCP dans `sap-abap`, UI5 et Fiori dans `sap-ui5-fiori`, CAP et hana-cli dans `sap-cap`. Prévoyez Node.js 22.12+ et `npx` sur le PATH. CAP MCP utilise la distribution CPU d’ONNX Runtime avec `ONNXRUNTIME_NODE_INSTALL=skip`, l’option amont qui évite de télécharger les bibliothèques GPU supplémentaires. Le premier lancement récupère les paquets épinglés dans le cache npm si nécessaire. Autorisez le registre npm et, pour les fonctions documentaires, les destinations amont requises. Le test de démarrage vérifie la découverte des outils. La disponibilité des index et services distants peut dépendre du réseau.

## Accès aux serveurs

- **SAP Docs** et **ABAP MCP** sont des services publics hébergés. SAP Docs utilise [le point d’accès HTTPS indiqué dans la configuration amont](https://github.com/marianfoo/mcp-sap-docs). ABAP MCP couvre la documentation ABAP/RAP, SAP Community, la compatibilité des fonctionnalités et le lint. Un appel de lint au serveur hébergé transmet le code soumis au service. Réservez ces appels au code dont le partage est autorisé.
- **Fiori MCP** peut accéder aux systèmes enregistrés via Fiori tools et générer des fichiers. Utilisez un profil de développement approuvé et examinez les paramètres de télémétrie documentés par le projet. Si le client interdit la création du dossier de logs, le serveur accepte `LOG_LEVEL=off` dans son environnement.
- **hana-cli** nécessite une configuration HANA séparée. Le serveur expose des écritures et un routeur de commandes. Imposez la lecture seule par les privilèges du compte HANA, vérifiez une opération de lecture sur un système de test et évitez les appels aux outils HANA si ces garanties manquent.

## Authentification API Hub, Road Map et SAP Notes

Ces trois serveurs npm utilisent Playwright Chromium et un compte SAP autorisé. Configurez les variables dans l’environnement qui lance Codex, à partir de votre gestionnaire de secrets. Les configurations du plug-in transmettent les variables par leur nom.

- Connexion SAP par mot de passe avec `SAP_USERNAME` et `SAP_PASSWORD`, ou certificat SAP Passport avec `PFX_PATH` et `PFX_PASSPHRASE`. Utilisez `AUTH_METHOD=password` ou `AUTH_METHOD=certificate` pour sélectionner explicitement le mode.
- Pour une connexion interactive avec MFA, utilisez `HEADFUL=true` dans une session graphique. Notes et Road Map peuvent utiliser un fichier de session approuvé via `SAP_SSO_STORAGE_STATE`. API Hub gère son propre cache.
- Gardez les certificats, états de session et identifiants hors du dépôt. Les droits du compte déterminent l’accès aux notes, aux KBA et aux autres ressources SAP. [Configuration amont](https://github.com/marianfoo/sap-mcp-servers#shared-sap-authentication)

## Données et opérations SAP

Gardez les secrets dans le mécanisme de gestion approuvé, par exemple les liaisons de services du projet. Ne versionnez ni clés, ni fichiers d’identifiants, ni traces contenant des données métier. Désactivez les MCP externes dans les projets où leurs flux sont interdits. Demandez une confirmation explicite pour les opérations sensibles, dont activation, transport, déploiement, suppression et écriture de données. Le toolkit ne définit ni hook de déploiement ni automatisation de connexion SAP.
