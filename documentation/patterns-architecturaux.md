# Patterns Architecturaux des Plugins

## Vue d'ensemble

Le Gyroscops Compiler implémente deux patterns architecturaux principaux pour les plugins, chacun optimisé pour des cas d'usage spécifiques. Cette documentation détaille ces patterns, leurs implémentations et leurs trade-offs.

## Pattern 1: Flow Component

### Principe

Le pattern Flow Component délègue la logique de traitement des données à des bibliothèques flow spécialisées. Le plugin agit comme un wrapper de configuration qui mappe les paramètres utilisateur vers les paramètres de la bibliothèque flow.

### Architecture

```mermaid
graph TD
    A[Configuration YAML] --> B[Plugin Service]
    B --> C[Configuration Schema]
    C --> D[Factory]
    D --> E[Builder]
    E --> F[Flow Library]
    F --> G[Generated PHP Code]
```

### Composants

#### 1. Service Principal
```php
#[Configurator\Pipeline(
    name: 'csv',
    dependencies: ['php-etl/csv-flow:*'],
    steps: [
        new Configurator\Pipeline\StepExtractor(),
        new Configurator\Pipeline\StepLoader(),
    ],
)]
final readonly class Service implements Configurator\PipelinePluginInterface
{
    // Implémentation du service
}
```

#### 2. Configuration
- **Schéma simple** : Mapping direct vers les paramètres flow
- **Validation minimale** : Délégation à la bibliothèque flow
- **Expression Language** : Support des valeurs dynamiques

#### 3. Factory
```php
final class Extractor implements Configurator\FactoryInterface
{
    public function compile(array $config): Repository\Extractor
    {
        $extractor = new Builder\Extractor(
            filePath: compileValueWhenExpression($this->interpreter, $config['file_path']),
            delimiter: $config['delimiter'] ?? null,
        );
        
        return new Repository\Extractor($extractor);
    }
}
```

#### 4. Builder
```php
final class Extractor implements BuilderInterface
{
    public function getNode(): Node
    {
        return new Node\Expr\New_(
            class: new Node\Name\FullyQualified('FlowLibrary\\Extractor'),
            args: [
                new Node\Arg(new Node\Scalar\String_($this->filePath)),
                new Node\Arg(new Node\Scalar\String_($this->delimiter))
            ]
        );
    }
}
```

### Avantages

1. **Développement Rapide** : Réutilisation de bibliothèques existantes
2. **Maintenance Réduite** : Dépendance sur la maintenance upstream
3. **Performance Optimisée** : Bibliothèques spécialisées et optimisées
4. **Tests Simplifiés** : Focus sur la configuration et l'intégration
5. **Stabilité** : Bibliothèques battle-tested

### Inconvénients

1. **Limitations Fonctionnelles** : Contraintes des bibliothèques flow
2. **Dépendance Externe** : Vulnérabilité aux changements upstream
3. **Flexibilité Limitée** : Difficulté de personnalisation
4. **Gestion des Versions** : Risque de conflits de versions

### Cas d'Usage Recommandés

- ✅ Traitement de formats de fichiers standards
- ✅ Connectivité base de données simple
- ✅ Protocoles standardisés (FTP, SFTP, HTTP)
- ✅ Quand une bibliothèque flow mature existe
- ✅ Performance critique

### Exemples d'Implémentation

#### Plugin CSV
```php
// Dépendance flow
'php-etl/csv-flow:*'

// Configuration simple
'file_path' => 'data.csv',
'delimiter' => ',',
'headers' => true
```

#### Plugin SQL
```php
// Dépendance flow
'php-etl/sql-flow:*'

// Configuration base de données
'dsn' => 'mysql:host=localhost;dbname=test',
'username' => 'user',
'password' => 'pass'
```

## Pattern 2: API Client

### Principe

Le pattern API Client intègre des clients API tiers avec du code de glue personnalisé. Le plugin gère l'authentification, la transformation des données et les spécificités de l'API.

### Architecture

```mermaid
graph TD
    A[Configuration YAML] --> B[Plugin Service]
    B --> C[Configuration Schema]
    C --> D[Client Factory]
    D --> E[Client Builder]
    E --> F[API Client]
    F --> G[API Integration]
    G --> H[Generated PHP Code]
    
    C --> I[Extractor Factory]
    I --> J[Extractor Builder]
    J --> K[API Extractor]
    K --> F
```

### Composants

#### 1. Service Principal
```php
#[Configurator\Pipeline(
    name: 'akeneo',
    dependencies: [
        'akeneo/api-php-client',
        'laminas/laminas-diactoros',
        'php-http/guzzle7-adapter',
    ],
    steps: [
        new Configurator\Pipeline\StepExtractor(),
        new Configurator\Pipeline\StepTransformer('lookup'),
        new Configurator\Pipeline\StepLoader(),
    ],
)]
final readonly class Service implements Configurator\PipelinePluginInterface
{
    // Implémentation du service avec gestion client
}
```

#### 2. Configuration Client
```php
final class Client
{
    public function getConfigTreeBuilder(): TreeBuilder
    {
        $builder = new TreeBuilder('client');
        
        $builder->getRootNode()
            ->children()
                ->scalarNode('base_url')->isRequired()->end()
                ->scalarNode('username')->isRequired()->end()
                ->scalarNode('password')->isRequired()->end()
                ->scalarNode('client_id')->end()
                ->scalarNode('secret')->end()
                ->scalarNode('token')->end()
            ->end();

        return $builder;
    }
}
```

#### 3. Client Factory
```php
final class Client implements Configurator\FactoryInterface
{
    public function compile(array $config): Repository\Client
    {
        $client = new Builder\Client(
            baseUrl: $this->interpreter->evaluate($config['base_url']),
            username: $this->interpreter->evaluate($config['username']),
            password: $this->interpreter->evaluate($config['password']),
        );
        
        return new Repository\Client($client);
    }
}
```

#### 4. Client Builder
```php
final class Client implements BuilderInterface
{
    public function getNode(): Node
    {
        return new Node\Expr\New_(
            class: new Node\Name\FullyQualified('ApiClient\\Client'),
            args: [
                new Node\Arg(new Node\Scalar\String_($this->baseUrl)),
                new Node\Arg(new Node\Scalar\String_($this->username)),
                new Node\Arg(new Node\Scalar\String_($this->password))
            ]
        );
    }
}
```

### Avantages

1. **Accès Complet** : Toutes les fonctionnalités de l'API
2. **Contrôle Total** : Personnalisation complète du comportement
3. **Optimisation** : Adaptation aux besoins spécifiques
4. **Évolution** : Adaptation rapide aux changements API
5. **Fonctionnalités Spécialisées** : Support des features API spécifiques

### Inconvénients

1. **Complexité Élevée** : Plus de code à développer et maintenir
2. **Maintenance Lourde** : Responsabilité complète du code
3. **Tests Complexes** : Nécessité de mocker les réponses API
4. **Documentation** : Documentation complète requise
5. **Performance** : Dépend de la qualité de l'implémentation

### Cas d'Usage Recommandés

- ✅ Intégration d'APIs tierces (SaaS, e-commerce)
- ✅ Authentification complexe (OAuth, JWT)
- ✅ Fonctionnalités API spécifiques (webhooks, pagination)
- ✅ Quand aucune bibliothèque flow appropriée n'existe
- ✅ Contrôle total requis

### Exemples d'Implémentation

#### Plugin Akeneo
```php
// Dépendances API
'akeneo/api-php-client',
'laminas/laminas-diactoros',
'php-http/guzzle7-adapter'

// Configuration complexe
'client' => [
    'base_url' => 'https://api.akeneo.com',
    'username' => 'admin',
    'password' => 'password'
],
'extractor' => [
    'type' => 'products',
    'filters' => ['enabled' => true]
]
```

#### Plugin Shopify
```php
// Dépendances API
'shopify/shopify-api-client',
'guzzlehttp/guzzle'

// Configuration e-commerce
'client' => [
    'shop_domain' => 'mystore.myshopify.com',
    'access_token' => 'token'
],
'extractor' => [
    'type' => 'products',
    'fields' => ['id', 'title', 'price']
]
```

## Comparaison des Patterns

### Matrice de Décision

| Critère | Flow Component | API Client |
|---------|----------------|------------|
| **Développement** | Rapide (1-2 jours) | Lent (2-3 semaines) |
| **Maintenance** | Faible | Élevée |
| **Performance** | Optimisée | Variable |
| **Flexibilité** | Limitée | Totale |
| **Tests** | Simples | Complexes |
| **Documentation** | Minimale | Complète |
| **Dépendances** | Externes | Internes |
| **Évolutivité** | Limitée | Totale |

### Critères de Sélection

#### Choisir Flow Component si :
- ✅ Format de fichier standard
- ✅ Bibliothèque flow mature disponible
- ✅ Performance critique
- ✅ Maintenance minimale souhaitée
- ✅ Pas de logique métier complexe

#### Choisir API Client si :
- ✅ API tierce à intégrer
- ✅ Authentification complexe
- ✅ Fonctionnalités API spécifiques
- ✅ Aucune bibliothèque flow appropriée
- ✅ Contrôle total requis

## Implémentation Hybride

### Principe

Certains plugins peuvent combiner les deux patterns pour optimiser les performances et la flexibilité.

### Exemple : Plugin E-commerce

```php
// Extraction via API (données dynamiques)
'extractor' => [
    'type' => 'api',
    'client' => [...],
    'endpoint' => 'products'
],

// Chargement via Flow (format standard)
'loader' => [
    'type' => 'csv',
    'file_path' => 'products.csv',
    'delimiter' => ','
]
```

### Avantages de l'Hybride

1. **Optimisation** : Meilleur pattern pour chaque composant
2. **Flexibilité** : Combinaison des avantages
3. **Performance** : Optimisation par composant
4. **Maintenance** : Équilibre entre simplicité et contrôle

### Inconvénients de l'Hybride

1. **Complexité** : Plus difficile à comprendre
2. **Cohérence** : Patterns différents dans le même plugin
3. **Tests** : Nécessité de tester les deux patterns
4. **Documentation** : Plus complexe à documenter

## Bonnes Pratiques

### Pour Flow Component

1. **Minimiser les dépendances** : Utiliser uniquement la bibliothèque flow
2. **Configuration simple** : Mapping direct vers les paramètres
3. **Tests d'intégration** : Focus sur la configuration
4. **Documentation** : Exemples d'utilisation simples

### Pour API Client

1. **Gestion d'erreurs robuste** : Gérer tous les cas d'erreur API
2. **Tests complets** : Mocker toutes les réponses API
3. **Documentation exhaustive** : Documenter toutes les options
4. **Authentification** : Support de toutes les méthodes d'auth

### Générales

1. **Cohérence** : Respecter les conventions établies
2. **Tests** : Maintenir une couverture > 90%
3. **Performance** : Profiler et optimiser
4. **Sécurité** : Valider toutes les entrées
5. **Évolutivité** : Prévoir les évolutions futures

## Évolution des Patterns

### Tendances Actuelles

1. **Flow Component** : Popularité croissante pour les formats standards
2. **API Client** : Complexité croissante des APIs
3. **Hybride** : Adoption progressive pour les cas complexes

### Évolutions Futures

1. **Auto-génération** : Génération automatique de plugins API
2. **Standardisation** : Patterns plus standardisés
3. **Performance** : Optimisations avancées
4. **Sécurité** : Amélioration de la sécurité

## Conclusion

Le choix du pattern architectural dépend des besoins spécifiques du plugin. Le pattern Flow Component est recommandé pour les cas simples et standardisés, tandis que le pattern API Client est nécessaire pour les intégrations complexes. L'approche hybride peut être considérée pour les cas intermédiaires nécessitant une optimisation fine.
