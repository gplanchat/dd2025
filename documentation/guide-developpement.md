# Guide de Développement de Plugins

## Introduction

Ce guide détaille le processus de développement de nouveaux plugins pour le Gyroscops Compiler. Il couvre les deux patterns architecturaux principaux et fournit des exemples concrets.

## Choix du Pattern Architectural

### Critères de Décision

#### Utiliser le Pattern Flow Component quand :
- ✅ Traitement de formats de fichiers standards (CSV, JSON, XML, Excel, etc.)
- ✅ Une bibliothèque flow mature et stable existe
- ✅ Les performances sont critiques
- ✅ La maintenance doit être minimale
- ✅ Pas de logique métier complexe requise

#### Utiliser le Pattern API Client quand :
- ✅ Intégration avec une API tierce (SaaS, e-commerce, etc.)
- ✅ Authentification complexe requise (OAuth, JWT, etc.)
- ✅ Fonctionnalités API spécifiques nécessaires
- ✅ Aucune bibliothèque flow appropriée n'existe
- ✅ Contrôle total sur l'implémentation requis

## Structure Standard d'un Plugin

### Structure de Base

```
plugin-name/
├── composer.json              # Configuration Composer
├── README.md                  # Documentation du plugin
├── phpunit.xml               # Configuration PHPUnit
├── infection.json.dist       # Configuration Infection
├── rector.php                # Configuration Rector
├── examples/                 # Exemples d'utilisation
│   └── config.yaml
├── src/                      # Code source
│   ├── Service.php           # Service principal
│   ├── Configuration.php     # Configuration racine
│   ├── Configuration/        # Schémas de configuration
│   ├── Factory/              # Factories de génération
│   ├── Builder/              # Builders de code
│   └── Repository/           # Repositories
└── tests/                    # Tests
    └── functional/           # Tests fonctionnels
```

## Développement d'un Plugin Flow Component

### 1. Configuration Composer

```json
{
    "name": "php-etl/plugin-name",
    "description": "Description du plugin",
    "type": "gyroscops-plugin",
    "license": "MIT",
    "require": {
        "php": "^8.2",
        "ext-json": "*",
        "nikic/php-parser": "^4.10",
        "symfony/config": "^6.0",
        "php-etl/configurator-contracts": "0.8.*",
        "symfony/expression-language": "^6.0",
        "php-etl/packaging-contracts": "0.3.*",
        "php-etl/satellite-toolbox": "*"
    },
    "require-dev": {
        "php-etl/flow-library": "*",
        "phpunit/phpunit": "^10.0",
        "php-etl/phpunit-extension": "*",
        "friendsofphp/php-cs-fixer": "^3.0",
        "phpstan/phpstan": "^1.10",
        "infection/infection": "^0.26.18",
        "rector/rector": "^0.15"
    },
    "extra": {
        "gyroscops": {
            "plugins": ["Kiboko\\Plugin\\PluginName\\Service"]
        }
    }
}
```

### 2. Service Principal

```php
<?php

declare(strict_types=1);

namespace Kiboko\Plugin\PluginName;

use Kiboko\Contract\Configurator;
use Symfony\Component\Config\Definition\Exception as Symfony;
use Symfony\Component\Config\Definition\Processor;
use Symfony\Component\ExpressionLanguage\ExpressionLanguage;

#[Configurator\Pipeline(
    name: 'plugin-name',
    dependencies: [
        'php-etl/flow-library:*',
    ],
    steps: [
        new Configurator\Pipeline\StepExtractor(),
        new Configurator\Pipeline\StepLoader(),
    ],
)]
final readonly class Service implements Configurator\PipelinePluginInterface
{
    private Processor $processor;
    private Configurator\PluginConfigurationInterface $configuration;

    public function __construct(private ExpressionLanguage $interpreter = new ExpressionLanguage())
    {
        $this->processor = new Processor();
        $this->configuration = new Configuration();
    }

    public function interpreter(): ExpressionLanguage
    {
        return $this->interpreter;
    }

    public function configuration(): Configurator\PluginConfigurationInterface
    {
        return $this->configuration;
    }

    public function normalize(array $config): array
    {
        try {
            return $this->processor->processConfiguration($this->configuration, $config);
        } catch (Symfony\InvalidTypeException|Symfony\InvalidConfigurationException $exception) {
            throw new Configurator\InvalidConfigurationException($exception->getMessage(), 0, $exception);
        }
    }

    public function validate(array $config): bool
    {
        try {
            $this->processor->processConfiguration($this->configuration, $config);
            return true;
        } catch (Symfony\InvalidTypeException|Symfony\InvalidConfigurationException) {
            return false;
        }
    }

    public function compile(array $config): Configurator\RepositoryInterface
    {
        $interpreter = clone $this->interpreter;

        if (\array_key_exists('expression_language', $config)
            && \is_array($config['expression_language'])
            && \count($config['expression_language'])
        ) {
            foreach ($config['expression_language'] as $provider) {
                $interpreter->registerProvider(new $provider());
            }
        }

        if (\array_key_exists('extractor', $config)) {
            $extractorFactory = new Factory\Extractor($interpreter);
            return $extractorFactory->compile($config['extractor']);
        }
        
        if (\array_key_exists('loader', $config)) {
            $loaderFactory = new Factory\Loader($interpreter);
            return $loaderFactory->compile($config['loader']);
        }
        
        throw new Configurator\InvalidConfigurationException(
            'Could not determine if the factory should build an extractor or a loader.'
        );
    }
}
```

### 3. Configuration

```php
<?php

declare(strict_types=1);

namespace Kiboko\Plugin\PluginName;

use Kiboko\Contract\Configurator\PluginConfigurationInterface;
use Symfony\Component\Config\Definition\Builder\TreeBuilder;

final class Configuration implements PluginConfigurationInterface
{
    public function getConfigTreeBuilder(): TreeBuilder
    {
        $builder = new TreeBuilder('plugin_name');
        
        $builder->getRootNode()
            ->children()
                ->arrayNode('expression_language')
                    ->scalarPrototype()->end()
                ->end()
                ->arrayNode('extractor')
                    ->children()
                        ->scalarNode('file_path')
                            ->isRequired()
                            ->cannotBeEmpty()
                        ->end()
                        ->scalarNode('delimiter')
                            ->defaultValue(',')
                        ->end()
                        ->booleanNode('headers')
                            ->defaultTrue()
                        ->end()
                    ->end()
                ->end()
                ->arrayNode('loader')
                    ->children()
                        ->scalarNode('file_path')
                            ->isRequired()
                            ->cannotBeEmpty()
                        ->end()
                        ->scalarNode('delimiter')
                            ->defaultValue(',')
                        ->end()
                        ->booleanNode('headers')
                            ->defaultTrue()
                        ->end()
                    ->end()
                ->end()
            ->end();

        return $builder;
    }
}
```

### 4. Factory Extractor

```php
<?php

declare(strict_types=1);

namespace Kiboko\Plugin\PluginName\Factory;

use Kiboko\Contract\Configurator;
use Kiboko\Plugin\PluginName\Builder\Extractor;
use Kiboko\Plugin\PluginName\Repository\Extractor as ExtractorRepository;
use Symfony\Component\ExpressionLanguage\ExpressionLanguage;

final class Extractor implements Configurator\FactoryInterface
{
    public function __construct(
        private ExpressionLanguage $interpreter
    ) {}

    public function compile(array $config): Configurator\RepositoryInterface
    {
        $builder = new Extractor(
            filePath: $this->interpreter->evaluate($config['file_path']),
            delimiter: $config['delimiter'] ?? ',',
            headers: $config['headers'] ?? true
        );

        return new ExtractorRepository($builder);
    }
}
```

### 5. Builder Extractor

```php
<?php

declare(strict_types=1);

namespace Kiboko\Plugin\PluginName\Builder;

use Kiboko\Contract\Configurator\BuilderInterface;
use PhpParser\Node;

final class Extractor implements BuilderInterface
{
    public function __construct(
        private string $filePath,
        private string $delimiter,
        private bool $headers
    ) {}

    public function getNode(): Node
    {
        return new Node\Expr\New_(
            class: new Node\Name\FullyQualified('FlowLibrary\\Extractor'),
            args: [
                new Node\Arg(new Node\Scalar\String_($this->filePath)),
                new Node\Arg(new Node\Scalar\String_($this->delimiter)),
                new Node\Arg(new Node\Scalar\LNumber($this->headers ? 1 : 0))
            ]
        );
    }
}
```

## Développement d'un Plugin API Client

### 1. Configuration Composer

```json
{
    "name": "php-etl/plugin-name",
    "description": "Description du plugin",
    "type": "gyroscops-plugin",
    "license": "MIT",
    "require": {
        "php": "^8.2",
        "ext-json": "*",
        "nikic/php-parser": "^4.10",
        "symfony/config": "^6.0",
        "php-etl/configurator-contracts": "0.8.*",
        "symfony/expression-language": "^6.0",
        "php-etl/packaging-contracts": "0.3.*",
        "php-etl/satellite-toolbox": "*"
    },
    "require-dev": {
        "api-client/package": "^1.0",
        "phpunit/phpunit": "^10.0",
        "php-etl/phpunit-extension": "*",
        "friendsofphp/php-cs-fixer": "^3.0",
        "phpstan/phpstan": "^1.10",
        "infection/infection": "^0.26.18",
        "rector/rector": "^0.15"
    },
    "extra": {
        "gyroscops": {
            "plugins": ["Kiboko\\Plugin\\PluginName\\Service"]
        }
    }
}
```

### 2. Service Principal

```php
<?php

declare(strict_types=1);

namespace Kiboko\Plugin\PluginName;

use Kiboko\Contract\Configurator;
use Symfony\Component\Config\Definition\Exception as Symfony;
use Symfony\Component\Config\Definition\Processor;
use Symfony\Component\ExpressionLanguage\ExpressionLanguage;

#[Configurator\Pipeline(
    name: 'plugin-name',
    dependencies: [
        'api-client/package',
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
    private Processor $processor;
    private Configurator\PluginConfigurationInterface $configuration;

    public function __construct(private ExpressionLanguage $interpreter = new ExpressionLanguage())
    {
        $this->processor = new Processor();
        $this->configuration = new Configuration();
    }

    public function interpreter(): ExpressionLanguage
    {
        return $this->interpreter;
    }

    public function configuration(): Configurator\PluginConfigurationInterface
    {
        return $this->configuration;
    }

    public function normalize(array $config): array
    {
        try {
            return $this->processor->processConfiguration($this->configuration, $config);
        } catch (Symfony\InvalidTypeException|Symfony\InvalidConfigurationException $exception) {
            throw new Configurator\InvalidConfigurationException($exception->getMessage(), 0, $exception);
        }
    }

    public function validate(array $config): bool
    {
        try {
            $this->processor->processConfiguration($this->configuration, $config);
            return true;
        } catch (Symfony\InvalidTypeException|Symfony\InvalidConfigurationException) {
            return false;
        }
    }

    public function compile(array $config): Configurator\RepositoryInterface
    {
        $interpreter = clone $this->interpreter;

        if (\array_key_exists('expression_language', $config)
            && \is_array($config['expression_language'])
            && \count($config['expression_language'])
        ) {
            foreach ($config['expression_language'] as $provider) {
                $interpreter->registerProvider(new $provider());
            }
        }

        $clientFactory = new Factory\Client($interpreter);

        if (\array_key_exists('extractor', $config)) {
            $extractorFactory = new Factory\Extractor($interpreter);
            $extractor = $extractorFactory->compile($config['extractor']);
            $extractorBuilder = $extractor->getBuilder();

            $client = $clientFactory->compile($config['client']);
            $extractorBuilder->withClient($client->getBuilder()->getNode());
            $extractor->merge($client);

            return $extractor;
        }

        if (\array_key_exists('loader', $config)) {
            $loaderFactory = new Factory\Loader($interpreter);
            $loader = $loaderFactory->compile($config['loader']);
            $loaderBuilder = $loader->getBuilder();

            $client = $clientFactory->compile($config['client']);
            $loaderBuilder->withClient($client->getBuilder()->getNode());
            $loader->merge($client);

            return $loader;
        }

        if (\array_key_exists('lookup', $config)) {
            $lookupFactory = new Factory\Lookup($interpreter);
            $lookup = $lookupFactory->compile($config['lookup']);
            $lookupBuilder = $lookup->getBuilder();

            $client = $clientFactory->compile($config['client']);
            $lookupBuilder->withClient($client->getBuilder()->getNode());
            $lookup->merge($client);

            return $lookup;
        }

        throw new Configurator\InvalidConfigurationException(
            'Could not determine if the factory should build an extractor, loader or lookup.'
        );
    }
}
```

### 3. Configuration Client

```php
<?php

declare(strict_types=1);

namespace Kiboko\Plugin\PluginName\Configuration;

use Symfony\Component\Config\Definition\Builder\TreeBuilder;

final class Client
{
    public function getConfigTreeBuilder(): TreeBuilder
    {
        $builder = new TreeBuilder('client');
        
        $builder->getRootNode()
            ->children()
                ->scalarNode('base_url')
                    ->isRequired()
                    ->cannotBeEmpty()
                ->end()
                ->scalarNode('username')
                    ->isRequired()
                    ->cannotBeEmpty()
                ->end()
                ->scalarNode('password')
                    ->isRequired()
                    ->cannotBeEmpty()
                ->end()
                ->scalarNode('timeout')
                    ->defaultValue(30)
                ->end()
                ->scalarNode('retry_count')
                    ->defaultValue(3)
                ->end()
            ->end();

        return $builder;
    }
}
```

## Tests

### Structure des Tests

```
tests/
├── functional/           # Tests fonctionnels
│   ├── ExtractorTest.php
│   ├── LoaderTest.php
│   └── LookupTest.php
├── unit/                # Tests unitaires
│   ├── ConfigurationTest.php
│   ├── FactoryTest.php
│   └── BuilderTest.php
└── integration/         # Tests d'intégration
    ├── ApiTest.php
    └── FlowTest.php
```

### Exemple de Test Fonctionnel

```php
<?php

declare(strict_types=1);

namespace functional\Kiboko\Plugin\PluginName;

use Kiboko\Contract\Configurator\RepositoryInterface;
use Kiboko\Plugin\PluginName\Service;
use PHPUnit\Framework\TestCase;

final class ExtractorTest extends TestCase
{
    public function testExtractorConfiguration(): void
    {
        $service = new Service();
        
        $config = [
            'extractor' => [
                'file_path' => 'data.csv',
                'delimiter' => ',',
                'headers' => true
            ]
        ];

        $this->assertTrue($service->validate($config));
        
        $repository = $service->compile($config);
        $this->assertInstanceOf(RepositoryInterface::class, $repository);
    }
}
```

## Documentation

### README.md

```markdown
# Plugin Name

Description du plugin et de ses fonctionnalités.

## Installation

```bash
composer require php-etl/plugin-name
```

## Configuration

### Extractor

```yaml
pipeline:
  extractor:
    type: plugin-name
    file_path: "data.csv"
    delimiter: ","
    headers: true
```

### Loader

```yaml
pipeline:
  loader:
    type: plugin-name
    file_path: "output.csv"
    delimiter: ","
    headers: true
```

## Exemples

Voir le dossier `examples/` pour des exemples complets.
```

## Bonnes Pratiques

### 1. Code Quality
- ✅ Utiliser PHPStan niveau 8
- ✅ Maintenir une couverture de tests > 90%
- ✅ Suivre PSR-12
- ✅ Utiliser Rector pour le refactoring

### 2. Configuration
- ✅ Validation stricte des configurations
- ✅ Messages d'erreur clairs
- ✅ Support de l'expression language
- ✅ Documentation des options

### 3. Performance
- ✅ Optimiser les builders
- ✅ Minimiser les dépendances
- ✅ Utiliser le lazy loading
- ✅ Profiler les performances

### 4. Maintenance
- ✅ Documentation à jour
- ✅ Tests complets
- ✅ Gestion des erreurs robuste
- ✅ Compatibilité ascendante

## Checklist de Développement

### Phase 1: Préparation
- [ ] Analyser les besoins
- [ ] Choisir le pattern architectural
- [ ] Définir la structure du plugin
- [ ] Configurer Composer

### Phase 2: Développement
- [ ] Implémenter le service principal
- [ ] Créer les configurations
- [ ] Développer les factories
- [ ] Implémenter les builders
- [ ] Créer les repositories

### Phase 3: Tests
- [ ] Tests unitaires
- [ ] Tests fonctionnels
- [ ] Tests d'intégration
- [ ] Tests de performance

### Phase 4: Documentation
- [ ] README.md
- [ ] Exemples d'utilisation
- [ ] Documentation API
- [ ] Guide de migration

### Phase 5: Validation
- [ ] Review de code
- [ ] Tests de régression
- [ ] Validation des performances
- [ ] Tests d'intégration

## Outils de Développement

### Commandes Utiles

```bash
# Tests
composer test
composer test-unit
composer test-functional

# Qualité de code
composer cs-fix
composer phpstan
composer infection

# Documentation
composer docs
composer examples
```

### Configuration IDE

```json
{
    "phpstan.level": 8,
    "phpstan.ignoreErrors": [],
    "php-cs-fixer.rules": "@PSR12",
    "infection.minMsi": 90
}
```
