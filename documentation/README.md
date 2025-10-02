# Audit du Projet Gyroscops Compiler

## Vue d'ensemble

Le **Gyroscops Compiler** est un outil de transformation qui convertit des fichiers de configuration YAML/JSON en code source PHP généré pour des workflows ETL (Extract, Transform, Load). Le projet suit une architecture modulaire basée sur des plugins qui permettent d'étendre les capacités de connectivité et de transformation des données.

## Structure du Projet

### Composants Principaux

1. **Compiler** (`/compiler/`) - Le cœur du système
2. **Plugins** (`/plugins/`) - Extensions modulaires pour la connectivité
3. **Cloud API Client** (`/cloud-api-client/`) - Client pour l'API Gyroscops
4. **Documentation** (`/documentation/`) - Documentation utilisateur
5. **Tools** (`/tools/`) - Outils de développement et utilitaires

### Architecture des Plugins

Le projet implémente deux patterns architecturaux distincts pour les plugins :

#### 1. Pattern Flow Component (Plugins de Format)
- **Utilisation** : Traitement de formats de fichiers (CSV, JSON, Excel, etc.)
- **Exemples** : `csv`, `json`, `spreadsheet`, `sql`
- **Avantages** : Développement rapide, maintenance réduite, performance optimisée
- **Dépendances** : Bibliothèques flow spécialisées (ex: `php-etl/csv-flow`)

#### 2. Pattern API Client (Plugins d'API)
- **Utilisation** : Intégration d'APIs tierces (Akeneo, Shopify, Sylius, etc.)
- **Exemples** : `akeneo`, `shopify`, `sylius`, `prestashop`
- **Avantages** : Accès complet aux fonctionnalités API, contrôle total
- **Dépendances** : Clients API spécialisés (ex: `akeneo/api-php-client`)

## Analyse des Plugins

### Plugins Flow Component

| Plugin | Description | Dépendance Flow | Complexité |
|--------|-------------|-----------------|------------|
| `csv` | Traitement CSV | `php-etl/csv-flow` | Faible |
| `json` | Traitement JSON | - | Faible |
| `spreadsheet` | Excel/ODS | `php-etl/spreadsheet-flow` | Moyenne |
| `sql` | Base de données | `php-etl/sql-flow` | Moyenne |

### Plugins API Client

| Plugin | Description | Client API | Complexité |
|--------|-------------|------------|------------|
| `akeneo` | PIM Akeneo | `akeneo/api-php-client` | Élevée |
| `shopify` | E-commerce Shopify | Client custom | Élevée |
| `sylius` | E-commerce Sylius | Client custom | Élevée |
| `prestashop` | E-commerce PrestaShop | Client custom | Élevée |

## Plan de Développement de Nouveaux Plugins

### 1. Critères de Sélection du Pattern

#### Utiliser le Pattern Flow Component quand :
- Un format de fichier standard est traité
- Une bibliothèque flow mature existe
- Les performances sont critiques
- La maintenance doit être minimale

#### Utiliser le Pattern API Client quand :
- Une API tierce doit être intégrée
- L'authentification est complexe
- Des fonctionnalités API spécifiques sont nécessaires
- Aucune bibliothèque flow appropriée n'existe

### 2. Structure Standard d'un Plugin

```
src/
├── Service.php                 # Service principal du plugin
├── Configuration.php           # Configuration racine
├── Configuration/
│   ├── Client.php             # Configuration client (API seulement)
│   ├── Extractor.php          # Configuration extracteur
│   └── Loader.php             # Configuration chargeur
├── Factory/
│   ├── Client.php             # Factory client (API seulement)
│   ├── Extractor.php          # Factory extracteur
│   └── Loader.php             # Factory chargeur
├── Builder/
│   ├── Client.php             # Builder client (API seulement)
│   ├── Extractor.php          # Builder extracteur
│   └── Loader.php             # Builder chargeur
└── Repository/
    ├── Client.php             # Repository client (API seulement)
    ├── Extractor.php          # Repository extracteur
    └── Loader.php             # Repository chargeur
```

### 3. Étapes de Développement

1. **Analyse des besoins** - Déterminer le pattern approprié
2. **Configuration** - Définir les schémas de configuration
3. **Factories** - Implémenter les factories de génération de code
4. **Builders** - Créer les builders pour la génération de code
5. **Tests** - Développer les tests fonctionnels et unitaires
6. **Documentation** - Rédiger la documentation utilisateur

## Recommandations

### Pour les Nouveaux Développeurs

1. **Commencer par les plugins Flow** - Plus simples à comprendre et implémenter
2. **Étudier les exemples existants** - Analyser `csv` et `akeneo` comme références
3. **Suivre les conventions** - Respecter la structure et les patterns établis
4. **Tester rigoureusement** - Utiliser les tests fonctionnels comme guide

### Pour l'Équipe de Maintenance

1. **Documenter les décisions** - Maintenir les ADR à jour
2. **Standardiser les patterns** - Éviter les variations inutiles
3. **Optimiser les performances** - Profiler les plugins critiques
4. **Maintenir la compatibilité** - Gérer les évolutions des dépendances

## Fichiers de Documentation

- [Architecture Générale](./architecture-generale.md)
- [Analyse des Plugins](./analyse-plugins.md)
- [Guide de Développement](./guide-developpement.md)
- [Patterns Architecturaux](./patterns-architecturaux.md)
- [Plan de Migration](./plan-migration.md)
