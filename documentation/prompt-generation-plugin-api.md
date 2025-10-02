# Prompt de Génération de Plugin Gyroscops Compiler pour API OpenAPI

## Contexte

Tu es un assistant expert en développement PHP spécialisé dans l'écosystème PHP-ETL et Gyroscops Compiler.

## Objectif

Créer un plugin Gyroscops Compiler complet permettant d'interagir avec une API REST disposant d'une spécification OpenAPI.

## Spécifications à Respecter

**IMPORTANT** : Tu dois respecter TOUTES les règles et spécifications définies dans les fichiers du dossier `audit/` :

1. **Guidelines des Plugins** (`audit/guidelines-plugins.md`) :
   - Architecture des plugins API Client (pas Flow Component)
   - Structure des dossiers et fichiers
   - Patterns de développement pour Service, Builder, Factory, Repository
   - Configuration avec Symfony Config Component
   - Gestion des Capacities (Strategy Pattern)
   - Tests avec phpunit-extension

2. **Patterns Architecturaux** (`audit/patterns-architecturaux.md`) :
   - Modèle en couches
   - Séparation des responsabilités
   - Patterns de génération de code

3. **Index et Documentation** (`audit/index.md`) :
   - Standards de qualité
   - Conventions de nommage
   - Bonnes pratiques

## Informations Requises

Avant de commencer, j'ai besoin des informations suivantes :

### 1. API à Intégrer
- **Nom du service** : [ex: "Keycloak", "Stripe", "GitHub"]
- **URL de la spécification OpenAPI** : [ex: https://api.example.com/openapi.json]
- **Version de l'API** : [ex: "v1", "2024-01"]
- **Documentation API** : [URL de la documentation officielle]

### 2. Authentification
- **Type d'authentification** : 
  - [ ] Bearer Token (OAuth2)
  - [ ] API Key (Header)
  - [ ] API Key (Query Parameter)
  - [ ] Basic Auth
  - [ ] Custom
- **Détails spécifiques** : [ex: nom du header, format du token]

### 3. Endpoints Prioritaires
Liste des endpoints de l'API que tu souhaites prioriser pour l'extraction et le chargement :

**Extractors (lecture)** :
- [ ] `GET /endpoint1` - Description
- [ ] `GET /endpoint2` - Description
- [ ] ...

**Loaders (écriture)** :
- [ ] `POST /endpoint1` - Description
- [ ] `PUT /endpoint2` - Description
- [ ] `PATCH /endpoint3` - Description
- [ ] ...

### 4. Configuration du Plugin
- **Nom du plugin** : [ex: "keycloak", "stripe"]
- **Namespace** : [ex: "Kiboko\\Plugin\\Keycloak"]
- **Paquet Composer** : [ex: "php-etl/keycloak-plugin"]
- **Description courte** : [1 phrase décrivant le plugin]

### 5. Client API
- **Utiliser Jane OpenAPI** : [Oui/Non]
  - Si Oui : Fournir le fichier de configuration Jane (`jane/openapi.json`)
- **Ou client existant** : [Nom du paquet Composer si existant]

## Livrables Attendus

Le plugin doit contenir les éléments suivants :

### 1. Structure de Base
```
plugins/{nom}/
├── composer.json
├── README.md
├── src/
│   ├── Service.php
│   ├── Configuration.php
│   ├── Configuration/
│   ├── Builder/
│   ├── Factory/
│   ├── Capacity/
│   └── Client/
├── tests/
│   ├── functional/
│   └── unit/
└── jane/ (si applicable)
```

### 2. Fichiers de Configuration

#### `composer.json`
- Dépendances correctes (php-etl/satellite, php-etl/pipeline-contracts, etc.)
- Section `extra.gyroscops` avec les pipelines
- Autoload PSR-4
- Scripts de développement (phpstan, php-cs-fixer, infection)

#### `Service.php`
- Attribut `#[Configurator\Pipeline]` avec :
  - `name`: nom du plugin
  - `dependencies`: liste des dépendances Composer
  - `steps`: StepExtractor, StepLoader, StepTransformer (si applicable)
- Implémentation de `PipelinePluginInterface`
- Méthode `compile()` déléguant aux factories

### 3. Configuration (Symfony Config Component)

#### `Configuration.php`
- Définition du schéma de configuration
- Support de l'Expression Language
- Validation des configurations

#### `Configuration/{Extractor,Loader,Transformer}.php`
- Configuration spécifique pour chaque step
- Options de l'API (authentification, endpoints, filtres, pagination)

### 4. Builders (Génération de Code PHP AST)

#### `Builder/Extractor.php`
- Génération du code pour l'instanciation du client API
- Gestion de l'authentification
- Gestion de la pagination
- Retourne des objets `PhpParser\Node`

#### `Builder/Loader.php`
- Génération du code pour les opérations d'écriture
- Gestion des erreurs HTTP
- Gestion des validations

#### `Builder/Capacity/`
- Pattern Strategy pour les différentes opérations API
- Extraction par endpoint
- Chargement par endpoint
- Transformations spécifiques

### 5. Factories

#### `Factory/Extractor.php`
- Compile la configuration en `Repository\Extractor`
- Utilise `compileValueWhenExpression()` pour les valeurs dynamiques
- Délègue aux Builders pour générer le code

#### `Factory/Loader.php`
- Compile la configuration en `Repository\Loader`
- Gère les capacités de chargement

### 6. Repositories

#### `Factory/Repository/{Extractor,Loader}.php`
- Implémente `Configurator\StepRepositoryInterface`
- Utilise `RepositoryTrait` pour la gestion des fichiers/packages
- Méthodes : `getBuilder()`, `getFiles()`, `getPackages()`

### 7. Client API

#### `Client/` (si génération avec Jane OpenAPI)
- Génération du client API avec Jane OpenAPI
- Configuration de la génération (`jane/openapi.json`)
- Authentication Handler
- Script de génération (`bin/jane-openapi-generate`)

#### Ou intégration d'un client existant
- Wrapper/Adapter pour le client
- Normalisation des erreurs HTTP

### 8. Gestion des Erreurs HTTP

Conformément aux règles des ADR (dans guidelines-plugins.md) :

- **2xx Success** : Continuer le traitement
- **3xx Redirect** : Gérer automatiquement ou lever exception
- **4xx Client Error** :
  - 401/403 : Exception d'authentification (arrêt)
  - 404 : Selon contexte (skip ou exception)
  - 409 : Conflit (retry ou exception)
  - 422 : Validation (rejection ou exception)
  - 429 : Rate limit (retry avec backoff)
- **5xx Server Error** : Retry avec backoff exponentiel

### 9. Tests

#### Tests Fonctionnels
```php
// tests/functional/ServiceTest.php
- Test de normalisation de la configuration
- Test de validation
- Test de compilation

// tests/functional/Factory/{Extractor,Loader}Test.php
- Test de compilation des factories
- Test des configurations valides/invalides

// tests/functional/Builder/
- Test de génération du code AST
- Vérification que le code généré est valide
```

#### Tests Unitaires
```php
// tests/unit/Configuration/
- Test de la définition des schémas
- Test des validations
```

#### Mock HTTP
- Utiliser `php-etl/phpunit-extension` pour les mocks HTTP
- `HttpClientBuilder` pour simuler les réponses API
- `RequestMatcherBuilder` pour matcher les requêtes

### 10. Documentation

#### `README.md`
```markdown
# {Nom du Plugin}

Description du plugin

## Installation

## Configuration

### Extractor
Exemples YAML de configuration

### Loader
Exemples YAML de configuration

## Exemples Complets

## Endpoints Supportés

## Authentification

## Gestion des Erreurs

## Développement
```

## Instructions de Génération

1. **Analyse de l'OpenAPI** :
   - Parse la spécification OpenAPI fournie
   - Identifie les endpoints GET (extractors) et POST/PUT/PATCH (loaders)
   - Identifie les schémas de données
   - Identifie le mécanisme d'authentification

2. **Génération du Client API** :
   - Utilise Jane OpenAPI pour générer le client
   - Configure les normalizers et denormalizers
   - Génère les modèles de données

3. **Création des Capacities** :
   - Une capacity par endpoint ou groupe d'endpoints logiques
   - Strategy Pattern pour la flexibilité

4. **Génération des Builders** :
   - Code PHP AST utilisant `PhpParser\Node`
   - Instanciation correcte du client API
   - Injection de l'authentification

5. **Configuration Symfony** :
   - Schéma complet avec validation
   - Support Expression Language
   - Options pour pagination, filtres, etc.

6. **Tests Complets** :
   - Tests fonctionnels avec mock HTTP
   - Tests unitaires pour la configuration
   - Coverage minimum 80%

## Contraintes Techniques

### Dépendances Obligatoires
```json
{
    "require": {
        "php": "^8.2",
        "php-etl/satellite": "0.2.*",
        "php-etl/pipeline-contracts": "0.5.*",
        "php-etl/configurator-contracts": "0.3.*",
        "symfony/config": "^6.0|^7.0",
        "symfony/expression-language": "^6.0|^7.0",
        "nikic/php-parser": "^4.10",
        "php-http/httplug": "^2.0",
        "php-http/client-common": "^2.0"
    },
    "require-dev": {
        "phpunit/phpunit": "^10.0",
        "php-etl/phpunit-extension": "^0.7",
        "infection/infection": "^0.27",
        "phpstan/phpstan": "^1.10",
        "friendsofphp/php-cs-fixer": "^3.0"
    }
}
```

### Standards de Code
- PHP 8.2+
- Strict types (`declare(strict_types=1);`)
- Readonly properties quand possible
- Named arguments
- PSR-12 (vérifié par php-cs-fixer)
- PHPStan niveau 8

### Gestion des Dépendances
- Section `extra.gyroscops.plugins` dans `composer.json`
- Déclaration des dépendances externes dans l'attribut `#[Configurator\Pipeline]`

## Checklist de Validation

Avant de considérer le plugin comme terminé, vérifie que :

- [ ] Tous les fichiers respectent les guidelines (`audit/guidelines-plugins.md`)
- [ ] La structure des dossiers est conforme
- [ ] `Service.php` avec attribut `#[Configurator\Pipeline]` correct
- [ ] Configuration Symfony avec validation complète
- [ ] Builders génèrent du code PHP AST valide
- [ ] Factories compilent correctement
- [ ] Repositories implémentent les bonnes interfaces
- [ ] Client API correctement intégré
- [ ] Gestion des erreurs HTTP conforme aux règles
- [ ] Tests fonctionnels passent
- [ ] Tests unitaires passent
- [ ] Coverage >= 80%
- [ ] PHPStan niveau 8 sans erreur
- [ ] PHP-CS-Fixer sans erreur
- [ ] Documentation `README.md` complète
- [ ] `composer.json` avec toutes les sections requises

## Exemple de Prompt d'Utilisation

```
Je veux créer un plugin Gyroscops Compiler pour l'API {NOM_API}.

Tu dois respecter TOUTES les spécifications définies dans les fichiers du dossier `audit/` :
- audit/guidelines-plugins.md (Architecture des plugins API Client)
- audit/patterns-architecturaux.md (Patterns d'architecture)
- audit/index.md (Standards de qualité)

Informations :
- URL OpenAPI : {URL}
- Authentification : Bearer Token (OAuth2)
- Nom du plugin : {nom}
- Namespace : Kiboko\Plugin\{Nom}

Endpoints prioritaires :
Extractors :
- GET /api/v1/users - Liste des utilisateurs
- GET /api/v1/orders - Liste des commandes

Loaders :
- POST /api/v1/users - Créer un utilisateur
- PUT /api/v1/users/{id} - Mettre à jour un utilisateur

Génère le plugin complet en respectant TOUTES les spécifications du dossier `audit/`.
```

**Pour des exemples complets et détaillés, consulter [Exemples de Prompts API](./exemple-prompt-api.md)**

## Notes Importantes

1. **Ne jamais dévier des patterns** définis dans `audit/guidelines-plugins.md`
2. **Toujours utiliser le pattern API Client** (pas Flow Component) pour les APIs REST
3. **Expression Language** : Supporter les expressions dans toutes les configurations qui peuvent être dynamiques
4. **Pagination** : Prévoir la gestion de la pagination pour les extractors
5. **Rate Limiting** : Implémenter un système de retry avec backoff exponentiel
6. **Erreurs HTTP** : Suivre strictement les règles de gestion des erreurs
7. **Tests** : Utiliser les mocks HTTP de `php-etl/phpunit-extension`
8. **Documentation** : Fournir des exemples YAML complets et commentés

## Support

Pour toute question sur les patterns ou l'architecture, consulter :
- `audit/guidelines-plugins.md` - Guide complet des plugins
- `audit/patterns-architecturaux.md` - Patterns d'architecture
- `audit/index.md` - Vue d'ensemble et standards

---

**Ce prompt doit être utilisé pour garantir la cohérence et la qualité de tous les plugins API générés pour Gyroscops Compiler.**
