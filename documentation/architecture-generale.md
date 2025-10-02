# Architecture Générale du Gyroscops Compiler

## Vue d'ensemble du Système

Le Gyroscops Compiler est un système de génération de code PHP à partir de configurations YAML/JSON pour créer des workflows ETL. Il suit une architecture modulaire et extensible basée sur des plugins.

## Composants Principaux

### 1. Compiler Core (`/compiler/`)

Le cœur du système qui orchestre la génération de code :

- **Configuration** : Gestion des fichiers de configuration YAML/JSON
- **Pipeline** : Orchestration des étapes ETL (Extract, Transform, Load)
- **Code Generation** : Génération du code PHP final
- **Runtime** : Exécution des workflows générés

#### Structure du Compiler

```
src/
├── Action/              # Actions personnalisées
├── Adapter/             # Adaptateurs pour différents environnements
├── Builder/             # Builders pour la génération de code
├── Cloud/               # Intégration cloud
├── Configuration/       # Gestion de la configuration
├── Console/             # Interface en ligne de commande
├── ExpressionLanguage/  # Langage d'expression
├── Feature/             # Fonctionnalités transverses
├── Filesystem/          # Gestion des fichiers
├── Plugin/              # Système de plugins
├── Pipeline/            # Orchestration des pipelines
└── Runtime/             # Environnement d'exécution
```

### 2. Système de Plugins

#### Architecture des Plugins

Les plugins suivent une architecture standardisée avec deux patterns principaux :

1. **Flow Component Pattern** - Pour les formats de données
2. **API Client Pattern** - Pour les intégrations API

#### Interface Plugin Standard

```php
#[Configurator\Pipeline(
    name: 'plugin-name',
    dependencies: ['required-packages'],
    steps: [
        new Configurator\Pipeline\StepExtractor(),
        new Configurator\Pipeline\StepLoader(),
    ],
)]
final readonly class Service implements Configurator\PipelinePluginInterface
{
    public function compile(array $config): Configurator\RepositoryInterface
    {
        // Logique de compilation du plugin
    }
}
```

### 3. Cloud API Client (`/cloud-api-client/`)

Client généré automatiquement pour l'API Gyroscops :

- **Endpoints** : 210 endpoints API
- **Models** : 520 modèles de données
- **Normalizers** : 521 normalisateurs
- **Exceptions** : 267 exceptions spécialisées

### 4. Tools et Extensions

#### Tools (`/tools/`)
- **fast-map** : Outil de mapping de données
- **fast-map-config** : Configuration pour fast-map

#### Extensions
- **phpspec-extension** : Extension pour PhpSpec
- **phpunit-extension** : Extension pour PHPUnit

## Flux de Traitement

### 1. Configuration Input
```yaml
# Exemple de configuration
pipeline:
  extractor:
    type: csv
    file_path: "data.csv"
  loader:
    type: akeneo
    client:
      base_url: "https://api.akeneo.com"
      username: "admin"
      password: "password"
```

### 2. Compilation
1. **Validation** : Vérification de la configuration
2. **Plugin Resolution** : Résolution des plugins nécessaires
3. **Code Generation** : Génération du code PHP
4. **Dependency Injection** : Configuration des dépendances

### 3. Output
```php
// Code PHP généré
class GeneratedPipeline
{
    public function __construct(
        private ExtractorInterface $extractor,
        private LoaderInterface $loader
    ) {}
    
    public function execute(): void
    {
        // Logique ETL générée
    }
}
```

## Patterns Architecturaux

### 1. Factory Pattern
Utilisé pour la création des composants ETL :

```php
interface FactoryInterface
{
    public function compile(array $config): RepositoryInterface;
}
```

### 2. Builder Pattern
Pour la génération de code PHP :

```php
interface BuilderInterface
{
    public function getNode(): Node;
}
```

### 3. Repository Pattern
Pour l'encapsulation des composants :

```php
interface RepositoryInterface
{
    public function getBuilder(): BuilderInterface;
}
```

### 4. Plugin Pattern
Pour l'extensibilité du système :

```php
interface PipelinePluginInterface
{
    public function compile(array $config): RepositoryInterface;
}
```

## Gestion des Dépendances

### Composer Integration
- **Autoloading** : PSR-4 standard
- **Plugin Discovery** : Via `extra.gyroscops.plugins`
- **Dependency Resolution** : Gestion automatique des dépendances

### Plugin Dependencies
```json
{
    "extra": {
        "gyroscops": {
            "plugins": ["Kiboko\\Plugin\\CSV\\Service"],
            "adapters": ["Kiboko\\Component\\Satellite\\Adapter\\Docker\\Factory"],
            "runtimes": ["Kiboko\\Component\\Satellite\\Runtime\\Pipeline\\Factory"]
        }
    }
}
```

## Configuration et Validation

### Symfony Config Integration
- **Schema Definition** : Définition des schémas de configuration
- **Validation** : Validation automatique des configurations
- **Error Handling** : Gestion des erreurs de configuration

### Expression Language
- **Dynamic Values** : Valeurs dynamiques dans la configuration
- **Function Providers** : Extensions du langage d'expression
- **Context Variables** : Variables de contexte disponibles

## Runtime et Exécution

### Environnements Supportés
1. **Pipeline** : Exécution locale
2. **API** : Exécution via API
3. **HttpHook** : Exécution via webhook
4. **Workflow** : Exécution de workflow complexe

### Adaptateurs
1. **Docker** : Conteneurisation
2. **Filesystem** : Système de fichiers
3. **Tar** : Archives tar

## Sécurité et Performance

### Sécurité
- **Input Validation** : Validation stricte des entrées
- **Dependency Injection** : Isolation des composants
- **Error Handling** : Gestion sécurisée des erreurs

### Performance
- **Code Generation** : Génération optimisée
- **Caching** : Mise en cache des configurations
- **Lazy Loading** : Chargement paresseux des composants

## Monitoring et Logging

### Logging
- **PSR-3** : Standard de logging
- **Contextual Logging** : Logging contextuel
- **Error Tracking** : Suivi des erreurs

### Monitoring
- **Health Checks** : Vérifications de santé
- **Metrics** : Métriques de performance
- **Tracing** : Traçage des exécutions

## Évolutivité

### Horizontal Scaling
- **Plugin Architecture** : Ajout facile de nouveaux plugins
- **Modular Design** : Conception modulaire
- **API Integration** : Intégration cloud

### Vertical Scaling
- **Performance Optimization** : Optimisations de performance
- **Memory Management** : Gestion de la mémoire
- **Resource Management** : Gestion des ressources

## Maintenance et Support

### Code Quality
- **PHPStan** : Analyse statique niveau 8
- **PHPUnit** : Tests unitaires et fonctionnels
- **Infection** : Tests de mutation
- **Rector** : Refactoring automatique

### Documentation
- **API Documentation** : Documentation API complète
- **Plugin Guides** : Guides de développement de plugins
- **Examples** : Exemples d'utilisation
- **ADR** : Architecture Decision Records
