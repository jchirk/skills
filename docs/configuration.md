# Configuration et sécurité

Le catalogue déclare les quatre plug-ins sous `.agents/plugins/marketplace.json`. Chaque manifeste Codex référence ses propres skills et, le cas échéant, son fichier MCP. Les skills fonctionnent aussi avec les sources documentaires directes et les outils du projet. Les conventions, releases et commandes de validation du projet priment.

## MCP npm

Codex enregistre les MCP déclarés quand vous installez leur plug-in. SAP Docs est dans `sap-common`, UI5 et Fiori dans `sap-ui5-fiori`, CAP et hana-cli dans `sap-cap`. Prévoyez Node.js 22.12+ et `npx` sur le PATH. CAP MCP utilise la distribution CPU d’ONNX Runtime avec `ONNXRUNTIME_NODE_INSTALL=skip`, l’option amont qui évite de télécharger les bibliothèques GPU supplémentaires. Le premier lancement récupère les paquets épinglés dans le cache npm si nécessaire. Autorisez le registre npm et, pour les fonctions documentaires, les destinations amont requises. Le test de démarrage vérifie la découverte des outils. La disponibilité des index et services distants peut dépendre du réseau.

## Accès aux serveurs

- **SAP Docs** est un service documentaire public externe. Limitez les requêtes à des termes génériques. En environnement restreint, utilisez les portails approuvés.
- **Fiori MCP** peut accéder aux systèmes enregistrés via Fiori tools et générer des fichiers. Utilisez un profil de développement approuvé et examinez les paramètres de télémétrie documentés par le projet. Si le client interdit la création du dossier de logs, le serveur accepte `LOG_LEVEL=off` dans son environnement.
- **hana-cli** nécessite une configuration HANA séparée. Le serveur expose des écritures et un routeur de commandes. Imposez la lecture seule par les privilèges du compte HANA, vérifiez une opération de lecture sur un système de test et évitez les appels aux outils HANA si ces garanties manquent.

## Données et opérations SAP

Gardez les secrets dans le mécanisme de gestion approuvé, par exemple les liaisons de services du projet. Ne versionnez ni clés, ni fichiers d’identifiants, ni traces contenant des données métier. Désactivez les MCP externes dans les projets où leurs flux sont interdits. Demandez une confirmation explicite pour les opérations sensibles, dont activation, transport, déploiement, suppression et écriture de données. Le toolkit ne définit ni hook de déploiement ni automatisation de connexion SAP.
