# Guidelines pour le Développement de Plugins - Gyroscops Compiler

## Vue d'ensemble

Ce document définit les guidelines pour le développement des deux familles de plugins du Gyroscops Compiler :
1. **Plugins Flow Component** - Utilisant des bibliothèques flow externes
2. **Plugins API Client** - Générant l'ensemble de leur code

## 1. Plugins Flow Component

### 1.1 Principes Fondamentaux

#### Architecture
- **Délégation** : Déléguer la logique de traitement aux bibliothèques flow spécialisées
- **Wrapper** : Le plugin agit comme un wrapper de configuration
- **Mapping** : Mapper les paramètres utilisateur vers les paramètres de la bibliothèque flow
- **Minimalisme** : Minimiser le code custom et les dépendances

#### Performance
- **Streaming** : Utiliser le streaming pour traiter les gros volumes de données
- **Memory Management** : Gérer efficacement la mémoire pour éviter les fuites
- **Lazy Loading** : Charger les données de manière paresseuse
- **Batch Processing** : Traiter les données par lots quand approprié

### 1.2 Structure du Plugin

```
plugin-name/
├── composer.json
├── README.md
├── src/
│   ├── Service.php                 # Service principal avec attribut Pipeline
│   ├── Configuration.php           # Configuration racine
│   ├── Configuration/
│   │   ├── Extractor.php          # Configuration extracteur
│   │   └── Loader.php             # Configuration chargeur
│   ├── Factory/
│   │   ├── Extractor.php          # Factory extracteur
│   │   ├── Loader.php             # Factory chargeur
│   │   └── Repository/
│   │       ├── Extractor.php      # Repository extracteur
│   │       └── Loader.php         # Repository chargeur
│   └── Builder/
│       ├── Extractor.php          # Builder extracteur (génère AST PHP)
│       └── Loader.php             # Builder chargeur (génère AST PHP)
├── tests/
│   ├── functional/                # Tests fonctionnels
│   ├── unit/                      # Tests unitaires
│   └── integration/               # Tests d'intégration
└── examples/                      # Exemples d'utilisation
```

### 1.3 Développement du Service Principal

#### Service avec Attribut Pipeline
```php
<?php

declare(strict_types=1);

namespace Kiboko\Plugin\CSV;

use Kiboko\Contract\Configurator;
use Symfony\Component\Config\Definition\Exception as Symfony;
use Symfony\Component\Config\Definition\Processor;
use Symfony\Component\ExpressionLanguage\ExpressionFunctionProviderInterface;
use Symfony\Component\ExpressionLanguage\ExpressionLanguage;

#[Configurator\Pipeline(
    name: 'csv',
    dependencies: [
        'php-etl/csv-flow:*',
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
        if ($this->processor->processConfiguration($this->configuration, $config)) {
            return true;
        }
        return false;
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
        
        throw new Configurator\InvalidConfigurationException('Could not determine if the factory should build an extractor or a loader.');
    }
}
```

### 1.4 Développement des Builders (Génération AST PHP)

#### Builder Extractor
```php
<?php

declare(strict_types=1);

namespace Kiboko\Plugin\CSV\Builder;

use Kiboko\Contract\Configurator\StepBuilderInterface;
use PhpParser\Node;

final class Extractor implements StepBuilderInterface
{
    private ?Node\Expr $logger = null;

    public function __construct(
        private Node\Expr $filePath, 
        private ?Node\Expr $delimiter = null, 
        private ?Node\Expr $enclosure = null, 
        private ?Node\Expr $escape = null, 
        private ?Node\Expr $columns = null, 
        private bool $safeMode = true
    ) {}

    public function withFilePath(Node\Expr $filePath): self
    {
        $this->filePath = $filePath;
        return $this;
    }

    public function withDelimiter(Node\Expr $delimiter): self
    {
        $this->delimiter = $delimiter;
        return $this;
    }

    public function withLogger(Node\Expr $logger): self
    {
        $this->logger = $logger;
        return $this;
    }

    public function withSafeMode(): self
    {
        $this->safeMode = true;
        return $this;
    }

    public function withFingersCrossedMode(): self
    {
        $this->safeMode = false;
        return $this;
    }

    public function getNode(): Node
    {
        $arguments = [
            new Node\Arg(
                value: new Node\Expr\Ternary(
                    cond: new Node\Expr\FuncCall(
                        name: new Node\Name('file_exists'),
                        args: [
                            new Node\Arg(
                                value: new Node\Expr\Assign(
                                    var: new Node\Expr\Variable('file'),
                                    expr: $this->filePath,
                                )
                            ),
                        ],
                    ),
                    if: new Node\Expr\New_(
                        class: new Node\Name\FullyQualified('SplFileObject'),
                        args: [
                            new Node\Arg(value: new Node\Expr\Variable('file')),
                            new Node\Arg(new Node\Scalar\String_('r')),
                        ],
                    ),
                    else: new Node\Expr\New_(
                        class: new Node\Name\FullyQualified('SplTempFileObject'),
                    ),
                ),
                name: new Node\Identifier('file'),
            ),
        ];

        if (null !== $this->delimiter) {
            $arguments[] = new Node\Arg(
                value: $this->delimiter,
                name: new Node\Identifier('delimiter'),
            );
        }

        if (null !== $this->logger) {
            $arguments[] = new Node\Arg(
                value: $this->logger,
                name: new Node\Identifier('logger'),
            );
        }

        return new Node\Expr\New_(
            class: new Node\Name\FullyQualified(
                $this->safeMode
                    ? \Kiboko\Component\Flow\Csv\Safe\Extractor::class
                    : \Kiboko\Component\Flow\Csv\FingersCrossed\Extractor::class
            ),
            args: $arguments,
        );
    }
}
```

### 1.5 Développement des Factories

#### Factory Extractor
```php
<?php

declare(strict_types=1);

namespace Kiboko\Plugin\CSV\Factory;

use Kiboko\Contract\Configurator;
use Kiboko\Plugin\CSV;
use Symfony\Component\Config\Definition\ConfigurationInterface;
use Symfony\Component\Config\Definition\Exception as Symfony;
use Symfony\Component\Config\Definition\Processor;
use Symfony\Component\ExpressionLanguage\ExpressionLanguage;

use function Kiboko\Component\SatelliteToolbox\Configuration\compileValue;
use function Kiboko\Component\SatelliteToolbox\Configuration\compileValueWhenExpression;

final readonly class Extractor implements Configurator\FactoryInterface
{
    private Processor $processor;
    private ConfigurationInterface $configuration;

    public function __construct(private ExpressionLanguage $interpreter)
    {
        $this->processor = new Processor();
        $this->configuration = new CSV\Configuration\Extractor();
    }

    public function configuration(): ConfigurationInterface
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

    public function compile(array $config): Repository\Extractor
    {
        $extractor = new CSV\Builder\Extractor(
            filePath: compileValueWhenExpression($this->interpreter, $config['file_path']),
            delimiter: \array_key_exists('delimiter', $config) ? compileValueWhenExpression($this->interpreter, $config['delimiter']) : null,
            enclosure: \array_key_exists('enclosure', $config) ? compileValueWhenExpression($this->interpreter, $config['enclosure']) : null,
            escape: \array_key_exists('escape', $config) ? compileValueWhenExpression($this->interpreter, $config['escape']) : null,
            columns: \array_key_exists('columns', $config) ? compileValue($this->interpreter, $config['columns']) : null
        );

        if (\array_key_exists('safe_mode', $config)) {
            if (true === $config['safe_mode']) {
                $extractor->withSafeMode();
            } else {
                $extractor->withFingersCrossedMode();
            }
        }

        return new Repository\Extractor($extractor);
    }
}
```

### 1.6 Développement des Repositories

#### Repository Extractor
```php
<?php

declare(strict_types=1);

namespace Kiboko\Plugin\CSV\Factory\Repository;

use Kiboko\Contract\Configurator;
use Kiboko\Plugin\CSV;

final class Extractor implements Configurator\StepRepositoryInterface
{
    use RepositoryTrait;

    public function __construct(private readonly CSV\Builder\Extractor $builder)
    {
        $this->files = [];
        $this->packages = [];
    }

    public function getBuilder(): CSV\Builder\Extractor
    {
        return $this->builder;
    }
}
```

#### RepositoryTrait
```php
<?php

declare(strict_types=1);

namespace Kiboko\Plugin\CSV\Factory\Repository;

use Kiboko\Contract\Configurator;
use Kiboko\Contract\Packaging\DirectoryInterface;
use Kiboko\Contract\Packaging\FileInterface;

trait RepositoryTrait
{
    /** @var array<FileInterface|DirectoryInterface> */
    private array $files;
    /** @var string[] */
    private array $packages;

    public function addFiles(FileInterface|DirectoryInterface ...$files): Configurator\RepositoryInterface
    {
        array_push($this->files, ...$files);
        return $this;
    }

    /** @return iterable<FileInterface|DirectoryInterface> */
    public function getFiles(): iterable
    {
        return $this->files;
    }

    public function addPackages(string ...$packages): Configurator\RepositoryInterface
    {
        array_push($this->packages, ...$packages);
        return $this;
    }

    /** @return iterable<string> */
    public function getPackages(): iterable
    {
        return $this->packages;
    }

    public function merge(Configurator\RepositoryInterface $friend): Configurator\RepositoryInterface
    {
        array_push($this->files, ...$friend->getFiles());
        array_push($this->packages, ...$friend->getPackages());
        return $this;
    }
}
```

### 1.7 Configuration avec Expression Language

#### Configuration Extractor
```php
<?php

declare(strict_types=1);

namespace Kiboko\Plugin\CSV\Configuration;

use Symfony\Component\Config\Definition\Builder\TreeBuilder;
use Symfony\Component\Config\Definition\ConfigurationInterface;

use function Kiboko\Component\SatelliteToolbox\Configuration\asExpression;
use function Kiboko\Component\SatelliteToolbox\Configuration\isExpression;

final class Extractor implements ConfigurationInterface
{
    public function getConfigTreeBuilder(): TreeBuilder
    {
        $builder = new TreeBuilder('extractor');

        $builder->getRootNode()
            ->children()
                ->scalarNode('file_path')
                    ->isRequired()
                    ->validate()
                        ->ifTrue(isExpression())
                        ->then(asExpression())
                    ->end()
                ->end()
                ->scalarNode('delimiter')
                    ->validate()
                        ->ifTrue(isExpression())
                        ->then(asExpression())
                    ->end()
                ->end()
                ->scalarNode('enclosure')
                    ->validate()
                        ->ifTrue(isExpression())
                        ->then(asExpression())
                    ->end()
                ->end()
                ->scalarNode('escape')
                    ->validate()
                        ->ifTrue(isExpression())
                        ->then(asExpression())
                    ->end()
                ->end()
                ->booleanNode('safe_mode')->end()
                ->variableNode('columns')
                    ->validate()
                        ->ifTrue(fn ($value) => null !== $value && !\is_array($value))
                        ->thenInvalid('Value should be an array')
                    ->end()
                    ->validate()
                        ->ifTrue(fn ($value) => null === $value)
                        ->thenInvalid('Value cannot be null')
                    ->end()
                ->end()
            ->end()
        ;

        return $builder;
    }
}
```

### 1.8 Développement du Paquet Flow Correspondant

#### Structure du Paquet Flow
```
flow-package-name/
├── composer.json
├── README.md
├── src/
│   ├── Safe/                      # Mode sécurisé
│   │   ├── Extractor.php
│   │   ├── Loader.php
│   │   └── Transformer.php
│   ├── FingersCrossed/            # Mode optimiste
│   │   ├── Extractor.php
│   │   ├── Loader.php
│   │   └── Transformer.php
│   ├── Exception/                 # Exceptions spécialisées
│   │   ├── InvalidFileException.php
│   │   ├── InvalidDataException.php
│   │   └── ProcessingException.php
│   └── Helper/                    # Classes utilitaires
│       ├── FileHelper.php
│       └── DataValidator.php
├── tests/
│   ├── functional/                # Tests fonctionnels
│   ├── unit/                      # Tests unitaires
│   └── integration/               # Tests d'intégration
└── examples/                      # Exemples d'utilisation
```

#### Composer.json du Paquet Flow
```json
{
    "name": "php-etl/csv-flow",
    "description": "CSV flow components for PHP-ETL",
    "type": "library",
    "license": "MIT",
    "authors": [
        {
            "name": "Grégory Planchat",
            "email": "gregory@kiboko.fr"
        }
    ],
    "require": {
        "php": "^8.2",
        "php-etl/pipeline-contracts": "0.5.*",
        "php-etl/bucket": "0.2.*"
    },
    "require-dev": {
        "phpunit/phpunit": "^10.0",
        "php-etl/phpunit-extension": "^0.7",
        "infection/infection": "^0.27",
        "phpstan/phpstan": "^1.10",
        "friendsofphp/php-cs-fixer": "^3.0"
    },
    "autoload": {
        "psr-4": {
            "Kiboko\\Component\\Flow\\Csv\\": "src/"
        }
    },
    "autoload-dev": {
        "psr-4": {
            "Kiboko\\Component\\Flow\\Csv\\Tests\\": "tests/"
        }
    },
    "extra": {
        "branch-alias": {
            "dev-main": "0.1.x-dev"
        }
    }
}
```

**Points Importants :**
1. **Dépendances obligatoires** : 
   - `php-etl/pipeline-contracts` pour les interfaces de pipeline
   - `php-etl/bucket` pour les objets Bucket (gestion des résultats et erreurs)
2. **Namespace `Kiboko\Component\Flow`** : Convention du projet PHP-ETL
3. **Prefix `php-etl/`** : Convention de nommage des paquets flow
4. **PHP 8.2+** : Version minimale requise par le projet

#### Extractor Flow (Mode Sécurisé)
```php
<?php

declare(strict_types=1);

namespace Kiboko\Component\Flow\Csv\Safe;

use Kiboko\Contract\Pipeline\ExtractorInterface;
use Kiboko\Component\Flow\Csv\Exception\InvalidFileException;
use Kiboko\Component\Flow\Csv\Exception\InvalidDataException;

/**
 * Les extractors doivent implémenter ExtractorInterface du paquet php-etl/pipeline-contracts.
 * Cette interface définit la méthode extract() qui retourne un \Generator.
 */
final class Extractor implements ExtractorInterface
{
    public function __construct(
        private \SplFileObject $file,
        private ?string $delimiter = null,
        private ?string $enclosure = null,
        private ?string $escape = null,
        private ?array $columns = null,
        private ?\Psr\Log\LoggerInterface $logger = null
    ) {
        $this->configureFile();
    }

    private function configureFile(): void
    {
        if (null !== $this->delimiter) {
            $this->file->setCsvControl($this->delimiter, $this->enclosure, $this->escape);
        }
    }

    public function extract(): \Generator
    {
        if (!$this->file->isReadable()) {
            throw new InvalidFileException('File is not readable: ' . $this->file->getPathname());
        }

        $this->file->rewind();

        // Lire l'en-tête (première ligne du CSV)
        $headers = $this->file->fgetcsv();
        if (false === $headers || empty($headers)) {
            throw new InvalidDataException('Could not read CSV headers');
        }
        
        // Valider que les colonnes demandées existent
        if (null !== $this->columns) {
            $this->validateHeaders($headers);
        }

        // Lire les données ligne par ligne
        // Chaque ligne sera transformée en tableau associatif
        while (!$this->file->eof()) {
            $row = $this->file->fgetcsv();
            
            if (false === $row || empty($row[0])) {
                continue; // Ligne vide, passer à la suivante
            }

            try {
                // Convertir la ligne en tableau associatif [colonne => valeur]
                $associativeRow = [];
                foreach ($headers as $index => $header) {
                    $associativeRow[$header] = $row[$index] ?? null;
                }
                
                // Filtrer les colonnes si demandé
                $processedRow = $this->processRow($associativeRow);
                yield $processedRow;
            } catch (InvalidDataException $e) {
                $this->logger?->warning('Invalid row skipped', [
                    'row' => $row,
                    'error' => $e->getMessage()
                ]);
                continue;
            }
        }
    }

    private function validateHeaders(array $headers): void
    {
        foreach ($this->columns as $column) {
            if (!in_array($column, $headers, true)) {
                throw new InvalidDataException("Required column '{$column}' not found in CSV headers");
            }
        }
    }

    private function processRow(array $associativeRow): array
    {
        if (null === $this->columns) {
            return $associativeRow;
        }

        // Filtrer pour ne garder que les colonnes demandées
        $filteredRow = [];
        foreach ($this->columns as $column) {
            if (array_key_exists($column, $associativeRow)) {
                $filteredRow[$column] = $associativeRow[$column];
            }
        }

        return $filteredRow;
    }

}
```

**Points Importants pour l'Extractor Flow :**
1. **Interface obligatoire** : Doit implémenter `Kiboko\Contract\Pipeline\ExtractorInterface`
2. **Méthode `extract(): \Generator`** : Définie par l'interface, retourne un générateur
3. **Gestion des en-têtes** : 
   - La première ligne est toujours considérée comme les en-têtes
   - Les lignes suivantes sont converties en tableaux associatifs
   - Format : `['nom_colonne' => 'valeur', ...]`
4. **Utilisation de `yield`** : Pour envoyer les données ligne par ligne sous forme de tableaux associatifs
5. **Gestion mémoire** : Ne jamais charger toutes les données en mémoire
6. **Exceptions** : Utiliser des exceptions spécialisées pour les erreurs

#### Loader Flow (Mode Sécurisé)
```php
<?php

declare(strict_types=1);

namespace Kiboko\Component\Flow\Csv\Safe;

use Kiboko\Contract\Pipeline\LoaderInterface;
use Kiboko\Component\Bucket\AcceptanceResultBucket;
use Kiboko\Component\Bucket\RejectionResultBucket;
use Kiboko\Component\Flow\Csv\Exception\InvalidFileException;

/**
 * Les loaders doivent implémenter LoaderInterface du paquet php-etl/pipeline-contracts.
 * Cette interface définit la méthode load(): \Generator.
 * Les loaders doivent retourner des objets Bucket pour chaque ligne traitée.
 */
final class Loader implements LoaderInterface
{
    public function __construct(
        private \SplFileObject $file,
        private ?string $delimiter = null,
        private ?string $enclosure = null,
        private ?string $escape = null,
        private ?array $headers = null,
        private ?\Psr\Log\LoggerInterface $logger = null
    ) {
        $this->configureFile();
    }

    private function configureFile(): void
    {
        if (null !== $this->delimiter) {
            $this->file->setCsvControl($this->delimiter, $this->enclosure, $this->escape);
        }
    }

    public function load(): \Generator
    {
        if (!$this->file->isWritable()) {
            throw new InvalidFileException('File is not writable: ' . $this->file->getPathname());
        }

        $this->file->rewind();
        $this->file->ftruncate(0);

        $firstRow = true;
        $line = yield;
        
        while (true) {
            try {
                if (!is_array($line)) {
                    $this->logger?->warning('Skipping non-array row', ['row' => $line]);
                    // Retourner un bucket de rejet
                    $line = yield new RejectionResultBucket($line);
                    continue;
                }

                // Écrire les en-têtes si c'est la première ligne et qu'ils sont définis
                if ($firstRow && null !== $this->headers) {
                    $this->file->fputcsv($this->headers);
                    $firstRow = false;
                }

                $this->file->fputcsv($line);
                
                // Retourner un bucket d'acceptation (succès)
                $line = yield new AcceptanceResultBucket($line);
                
            } catch (\Exception $e) {
                $this->logger?->error('Error writing row', [
                    'row' => $line,
                    'error' => $e->getMessage()
                ]);
                
                // Retourner un bucket de rejet en cas d'erreur
                $line = yield new RejectionResultBucket($line);
            }
        }
    }
}
```

**Points Importants pour le Loader Flow :**
1. **Interface obligatoire** : Doit implémenter `Kiboko\Contract\Pipeline\LoaderInterface`
2. **Méthode `load(): \Generator`** : Définie par l'interface, retourne un générateur
3. **Objets Bucket obligatoires** : Chaque ligne doit retourner un Bucket
   - `AcceptanceResultBucket` : Pour les lignes traitées avec succès
   - `RejectionResultBucket` : Pour les lignes rejetées ou en erreur
4. **Pattern** : `$line = yield new AcceptanceResultBucket($line)`
5. **Gestion des erreurs** : Utiliser `RejectionResultBucket` pour les erreurs
6. **Flat map implicite** : Les buckets permettent de retourner 0, 1 ou plusieurs résultats

#### Extractor Flow (Mode Optimiste)
```php
<?php

declare(strict_types=1);

namespace Kiboko\Component\Flow\Csv\FingersCrossed;

use Kiboko\Contract\Pipeline\ExtractorInterface;

/**
 * Mode "FingersCrossed" : traitement optimiste sans validation stricte.
 * Doit également implémenter ExtractorInterface.
 */
final class Extractor implements ExtractorInterface
{
    public function __construct(
        private \SplFileObject $file,
        private ?string $delimiter = null,
        private ?string $enclosure = null,
        private ?string $escape = null,
        private ?array $columns = null,
        private ?\Psr\Log\LoggerInterface $logger = null
    ) {
        $this->configureFile();
    }

    private function configureFile(): void
    {
        if (null !== $this->delimiter) {
            $this->file->setCsvControl($this->delimiter, $this->enclosure, $this->escape);
        }
    }

    public function extract(): \Generator
    {
        $this->file->rewind();

        // Lire l'en-tête si des colonnes sont spécifiées
        if (null !== $this->columns) {
            $headers = $this->file->fgetcsv();
            yield 'headers' => $headers ?: [];
        }

        // Lire les données ligne par ligne sans validation stricte
        while (!$this->file->eof()) {
            $row = $this->file->fgetcsv();
            
            if (false === $row) {
                continue;
            }

            $processedRow = $this->processRow($row);
            yield $processedRow;
        }
    }

    private function processRow(array $row): array
    {
        if (null === $this->columns) {
            return $row;
        }

        // Filtrer les colonnes selon la configuration (mode optimiste)
        $filteredRow = [];
        foreach ($this->columns as $column) {
            $index = array_search($column, $this->getHeaders(), true);
            if (false !== $index && isset($row[$index])) {
                $filteredRow[$column] = $row[$index];
            } else {
                $filteredRow[$column] = null; // Valeur par défaut
            }
        }

        return $filteredRow;
    }

    private function getHeaders(): array
    {
        static $headers = null;
        
        if (null === $headers) {
            $position = $this->file->ftell();
            $this->file->rewind();
            $headers = $this->file->fgetcsv();
            $this->file->fseek($position);
        }

        return $headers ?: [];
    }
}
```

#### Transformer Flow (optionnel)
```php
<?php

declare(strict_types=1);

namespace Kiboko\Component\Flow\Csv;

use Kiboko\Contract\Pipeline\TransformerInterface;
use Kiboko\Component\Bucket\AcceptanceResultBucket;
use Kiboko\Component\Bucket\RejectionResultBucket;
use Kiboko\Component\Bucket\EmptyResultBucket;

/**
 * Les transformers doivent implémenter TransformerInterface du paquet php-etl/pipeline-contracts.
 * Cette interface définit la méthode transform(): \Generator.
 * Les transformers doivent retourner des objets Bucket pour chaque ligne traitée.
 */
final class Transformer implements TransformerInterface
{
    public function __construct(
        private array $mapping = [],
        private ?\Psr\Log\LoggerInterface $logger = null
    ) {}

    public function transform(): \Generator
    {
        $line = yield;
        
        while (true) {
            try {
                if (!is_array($line)) {
                    $this->logger?->warning('Skipping non-array line', ['line' => $line]);
                    // Retourner un bucket de rejet
                    $line = yield new RejectionResultBucket($line);
                    continue;
                }

                // Transformer la ligne selon le mapping
                $transformedLine = [];
                foreach ($this->mapping as $sourceKey => $targetKey) {
                    $transformedLine[$targetKey] = $line[$sourceKey] ?? null;
                }

                // Exemple de flat map : on peut retourner plusieurs résultats
                if (isset($transformedLine['split']) && $transformedLine['split']) {
                    // Retourner plusieurs lignes
                    $line = yield new AcceptanceResultBucket(
                        $transformedLine,
                        ['extra_line_1', 'extra_line_2'] // Lignes supplémentaires
                    );
                } elseif (empty($transformedLine)) {
                    // Ne rien retourner (filtrer la ligne)
                    $line = yield new EmptyResultBucket();
                } else {
                    // Retourner une seule ligne transformée
                    $line = yield new AcceptanceResultBucket($transformedLine);
                }
                
            } catch (\Exception $e) {
                $this->logger?->error('Error transforming line', [
                    'line' => $line,
                    'error' => $e->getMessage()
                ]);
                
                // Retourner un bucket de rejet en cas d'erreur
                $line = yield new RejectionResultBucket($line);
            }
        }
    }
}
```

**Points Importants pour le Transformer Flow :**
1. **Interface obligatoire** : Doit implémenter `Kiboko\Contract\Pipeline\TransformerInterface`
2. **Méthode `transform(): \Generator`** : Définie par l'interface, retourne un générateur
3. **Objets Bucket obligatoires** : Chaque ligne doit retourner un Bucket
   - `AcceptanceResultBucket` : Pour les lignes transformées avec succès
   - `RejectionResultBucket` : Pour les lignes rejetées ou en erreur
   - `EmptyResultBucket` : Pour filtrer/ignorer une ligne (flat map)
4. **Flat map implicite** : 
   - `AcceptanceResultBucket($data)` : Retourne 1 résultat
   - `AcceptanceResultBucket($data1, [$data2, $data3])` : Retourne 3 résultats
   - `EmptyResultBucket()` : Retourne 0 résultat (filtre)
5. **Pattern bidirectionnel** : `$line = yield new AcceptanceResultBucket($transformedLine)`

#### Exceptions Spécialisées
```php
<?php

declare(strict_types=1);

namespace Kiboko\Component\Flow\Csv\Exception;

class InvalidFileException extends \RuntimeException
{
    public function __construct(string $message = "Invalid file", int $code = 0, ?\Throwable $previous = null)
    {
        parent::__construct($message, $code, $previous);
    }
}

class InvalidDataException extends \RuntimeException
{
    public function __construct(string $message = "Invalid data", int $code = 0, ?\Throwable $previous = null)
    {
        parent::__construct($message, $code, $previous);
    }
}

class ProcessingException extends \RuntimeException
{
    public function __construct(string $message = "Processing error", int $code = 0, ?\Throwable $previous = null)
    {
        parent::__construct($message, $code, $previous);
    }
}
```

#### Tests du Paquet Flow avec Extension PHPUnit

Les paquets Flow disposent de l'extension PHPUnit (`php-etl/phpunit-extension`) qui fournit des outils de test spécialisés pour simuler des itérations de pipeline.

##### Installation de l'Extension PHPUnit
```json
{
    "require-dev": {
        "php-etl/phpunit-extension": "^0.7"
    }
}
```

##### Test Case de Base
```php
<?php

declare(strict_types=1);

namespace Kiboko\Component\Flow\Csv\Tests\Functional;

use Kiboko\Component\PHPUnitExtension\PipelineRunner;
use Kiboko\Component\PHPUnitExtension\Assert\ExtractorAssertTrait;
use Kiboko\Component\PHPUnitExtension\Assert\LoaderAssertTrait;
use Kiboko\Component\PHPUnitExtension\Assert\TransformerAssertTrait;
use Kiboko\Contract\Pipeline\PipelineRunnerInterface;
use PHPUnit\Framework\TestCase;

abstract class FlowTestCase extends TestCase
{
    use ExtractorAssertTrait;
    use LoaderAssertTrait;
    use TransformerAssertTrait;

    public function pipelineRunner(): PipelineRunnerInterface
    {
        return new PipelineRunner();
    }
}
```

##### Test d'Extractor
```php
<?php

declare(strict_types=1);

namespace Kiboko\Component\Flow\Csv\Tests\Functional;

use Kiboko\Component\Flow\Csv\Safe\Extractor;

final class ExtractorTest extends FlowTestCase
{
    public function testExtractorExtractsData(): void
    {
        $file = new \SplTempFileObject();
        // 3 lignes : 1 en-tête + 2 données
        $file->fwrite("name,age,city\nJohn,30,Paris\nJane,25,London");
        $file->rewind();

        $extractor = new Extractor($file);

        // Test avec assertion PHPUnit Extension
        // Note : on reçoit 2 lignes (l'en-tête est utilisé pour créer les clés)
        $this->assertExtractorExtractsLike(
            [
                ['name' => 'John', 'age' => '30', 'city' => 'Paris'],
                ['name' => 'Jane', 'age' => '25', 'city' => 'London']
            ],
            $extractor
        );
    }

    public function testExtractorExtractsExactly(): void
    {
        $file = new \SplTempFileObject();
        // 2 lignes : 1 en-tête + 1 donnée
        $file->fwrite("a,b\n1,2");
        $file->rewind();

        $extractor = new Extractor($file);

        // Test strict (===)
        // Note : on reçoit 1 ligne (l'en-tête est la première ligne)
        $this->assertExtractorExtractsExactly(
            [
                ['a' => '1', 'b' => '2']
            ],
            $extractor
        );
    }

    public function testExtractorWithColumnFilter(): void
    {
        $file = new \SplTempFileObject();
        $file->fwrite("name,age,city\nJohn,30,Paris\nJane,25,London");
        $file->rewind();

        // Filtrer pour ne garder que certaines colonnes
        $extractor = new Extractor($file, columns: ['name', 'age']);

        $this->assertExtractorExtractsLike(
            [
                ['name' => 'John', 'age' => '30'],
                ['name' => 'Jane', 'age' => '25']
            ],
            $extractor
        );
    }
}
```

##### Test de Loader
```php
<?php

declare(strict_types=1);

namespace Kiboko\Component\Flow\Csv\Tests\Functional;

use Kiboko\Component\Flow\Csv\Safe\Loader;
use Kiboko\Component\Bucket\AcceptanceResultBucket;

final class LoaderTest extends FlowTestCase
{
    public function testLoaderLoadsData(): void
    {
        $file = new \SplTempFileObject();
        // Définir les en-têtes pour le loader
        $loader = new Loader($file, headers: ['name', 'age', 'city']);

        // Input : tableaux associatifs (comme reçus de l'extractor)
        $input = [
            ['name' => 'John', 'age' => '30', 'city' => 'Paris'],
            ['name' => 'Jane', 'age' => '25', 'city' => 'London']
        ];

        // Test avec assertion PHPUnit Extension
        // Le loader doit retourner des buckets
        $this->assertLoaderLoadsLike(
            [
                new AcceptanceResultBucket(['name' => 'John', 'age' => '30', 'city' => 'Paris']),
                new AcceptanceResultBucket(['name' => 'Jane', 'age' => '25', 'city' => 'London'])
            ],
            $input,
            $loader
        );
        
        // Vérifier que le fichier contient l'en-tête + les données
        $file->rewind();
        $content = stream_get_contents($file->fstat()['uri']);
        $this->assertStringContainsString('name,age,city', $content);
    }
}
```

##### Test de Transformer
```php
<?php

declare(strict_types=1);

namespace Kiboko\Component\Flow\Csv\Tests\Functional;

use Kiboko\Component\Flow\Csv\Transformer;
use Kiboko\Component\Bucket\AcceptanceResultBucket;

final class TransformerTest extends FlowTestCase
{
    public function testTransformerTransformsData(): void
    {
        $transformer = new Transformer([
            'old_name' => 'new_name',
            'old_age' => 'new_age'
        ]);

        $input = [
            ['old_name' => 'John', 'old_age' => '30'],
            ['old_name' => 'Jane', 'old_age' => '25']
        ];

        // Test avec assertion PHPUnit Extension
        // Le transformer doit retourner des buckets
        $this->assertTransformerTransformsLike(
            [
                new AcceptanceResultBucket(['new_name' => 'John', 'new_age' => '30']),
                new AcceptanceResultBucket(['new_name' => 'Jane', 'new_age' => '25'])
            ],
            $input,
            $transformer
        );
    }
}
```

##### Test de Simulation Pipeline Complète
```php
<?php

declare(strict_types=1);

namespace Kiboko\Component\Flow\Csv\Tests\Functional;

use Kiboko\Component\Flow\Csv\Safe\Extractor;
use Kiboko\Component\Flow\Csv\Safe\Loader;
use Kiboko\Contract\Pipeline\NullStepRejection;
use Kiboko\Contract\Pipeline\NullStepState;

final class PipelineIntegrationTest extends FlowTestCase
{
    public function testCompletePipeline(): void
    {
        // Source : 3 lignes (1 en-tête + 2 données)
        $inputFile = new \SplTempFileObject();
        $inputFile->fwrite("name,age\nJohn,30\nJane,25");
        $inputFile->rewind();

        // Destination
        $outputFile = new \SplTempFileObject();

        // Pipeline
        $extractor = new Extractor($inputFile);
        $loader = new Loader($outputFile, headers: ['name', 'age']);

        // Exécuter le pipeline avec PipelineRunner
        $rejection = new NullStepRejection();
        $state = new NullStepState();

        $result = $this->pipelineRunner()->run(
            $extractor->extract(),
            $loader->load(),
            $rejection,
            $state
        );

        // Vérifier les résultats
        $results = iterator_to_array($result);
        $this->assertCount(2, $results); // 2 lignes de données (l'en-tête n'est pas compté)
        
        // Chaque résultat est un tableau associatif
        $this->assertEquals(['name' => 'John', 'age' => '30'], $results[0]);
        $this->assertEquals(['name' => 'Jane', 'age' => '25'], $results[1]);
        
        // Vérifier le fichier de sortie (doit avoir en-tête + 2 lignes)
        $outputFile->rewind();
        $lines = [];
        while (!$outputFile->eof()) {
            $line = $outputFile->fgets();
            if (!empty(trim($line))) {
                $lines[] = $line;
            }
        }
        $this->assertCount(3, $lines); // 1 en-tête + 2 données
    }
}
```

**Points Clés des Tests avec Extension PHPUnit :**

1. **Format des Données CSV** :
   - **Important** : La première ligne du CSV est TOUJOURS considérée comme l'en-tête
   - Les données extraites sont des tableaux associatifs : `['colonne' => 'valeur']`
   - Si le fichier a 3 lignes (1 en-tête + 2 données), l'extractor retournera 2 lignes
   - Les loaders reçoivent des tableaux associatifs et peuvent écrire l'en-tête

2. **Traits d'Assertion** :
   - `ExtractorAssertTrait` pour les extractors
   - `LoaderAssertTrait` pour les loaders
   - `TransformerAssertTrait` pour les transformers

3. **PipelineRunner** :
   - Simule l'exécution d'un pipeline
   - Gère automatiquement les Buckets
   - Sépare les acceptations et les rejets

4. **Méthodes d'Assertion** :
   - `assertExtractorExtractsLike()` : Test avec égalité (==)
   - `assertExtractorExtractsExactly()` : Test strict (===)
   - `assertLoaderLoadsLike()` : Test le chargement avec Buckets
   - `assertTransformerTransformsLike()` : Test la transformation avec Buckets

5. **Gestion des Buckets** :
   - Les tests doivent comparer les Buckets retournés
   - `AcceptanceResultBucket` pour les succès
   - `RejectionResultBucket` pour les rejets

6. **Tests d'Intégration** :
   - Utiliser `PipelineRunner::run()` pour tester un pipeline complet
   - `NullStepRejection` et `NullStepState` pour les tests simples

#### Documentation du Paquet Flow
```markdown
# Kiboko Flow CSV

Composants de flux CSV pour PHP-ETL.

## Installation

```bash
composer require php-etl/csv-flow
```

## Utilisation

### Extractor

```php
use Kiboko\Component\Flow\Csv\Safe\Extractor;

$file = new \SplFileObject('data.csv', 'r');
$extractor = new Extractor(
    file: $file,
    delimiter: ',',
    columns: ['name', 'email']
);

foreach ($extractor->extract() as $row) {
    // Traiter chaque ligne
    print_r($row);
}
```

### Loader

```php
use Kiboko\Component\Flow\Csv\Safe\Loader;

$file = new \SplFileObject('output.csv', 'w');
$loader = new Loader(
    file: $file,
    delimiter: ',',
    headers: ['name', 'email', 'phone']
);

$data = [
    ['John Doe', 'john@example.com', '123-456-7890'],
    ['Jane Smith', 'jane@example.com', '098-765-4321']
];

$loader->load((function() use ($data) {
    foreach ($data as $row) {
        yield $row;
    }
})());
```

## Modes de Fonctionnement

- **Safe Mode** : Validation stricte des données, gestion d'erreurs robuste
- **FingersCrossed Mode** : Mode optimiste, traitement rapide sans validation stricte

## Objets Bucket - Gestion des Résultats

Les objets Bucket sont au cœur du système de pipeline. Ils permettent de :
- Gérer le succès et les échecs de traitement
- Implémenter un flat map implicite (0, 1 ou plusieurs résultats)
- Tracer les rejets et erreurs

### Types de Buckets

#### 1. AcceptanceResultBucket
```php
use Kiboko\Component\Bucket\AcceptanceResultBucket;

// Retourner 1 résultat
$line = yield new AcceptanceResultBucket($data);

// Retourner plusieurs résultats (flat map)
$line = yield new AcceptanceResultBucket($data, [$additionalData1, $additionalData2]);
```

**Utilisation** :
- Pour les lignes traitées avec succès
- Pour le flat map (multiplication de lignes)
- Implémente `AcceptanceResultBucketInterface`

#### 2. RejectionResultBucket
```php
use Kiboko\Component\Bucket\RejectionResultBucket;

// Rejeter une ligne avec raison
$line = yield new RejectionResultBucket($data);
```

**Utilisation** :
- Pour les lignes qui ne peuvent pas être traitées
- Pour les erreurs de validation
- Pour tracer les rejets
- Implémente `RejectionResultBucketInterface`

#### 3. EmptyResultBucket
```php
use Kiboko\Component\Bucket\EmptyResultBucket;

// Filtrer/ignorer une ligne
$line = yield new EmptyResultBucket();
```

**Utilisation** :
- Pour filtrer des lignes (retourner 0 résultat)
- Pour ignorer certaines données
- Pattern de flat map pour suppression

### Interfaces Bucket

```php
// Dans php-etl/bucket
interface ResultBucketInterface {}

interface AcceptanceResultBucketInterface extends ResultBucketInterface
{
    public function walkAcceptance(): \Iterator;
}

interface RejectionResultBucketInterface extends ResultBucketInterface
{
    public function walkRejection(): \Iterator;
}
```

## Contraintes Importantes

1. **Interfaces obligatoires** : Les classes flow doivent implémenter les interfaces du paquet `php-etl/pipeline-contracts`
   - `ExtractorInterface` pour les extractors
   - `LoaderInterface` pour les loaders
   - `TransformerInterface` pour les transformers

2. **Objets Bucket obligatoires** : Les Loaders et Transformers DOIVENT retourner des Buckets
   - `AcceptanceResultBucket` pour les succès
   - `RejectionResultBucket` pour les rejets/erreurs
   - `EmptyResultBucket` pour filtrer (optionnel)

3. **Signature des méthodes** :
   - `Extractor::extract(): \Generator` - Retourne un générateur qui émet les données brutes
   - `Loader::load(): \Generator` - Retourne un générateur qui reçoit les données et retourne des Buckets
   - `Transformer::transform(): \Generator` - Retourne un générateur qui transforme et retourne des Buckets

4. **Utilisation de `yield`** :
   - **Extractor** : `yield $data` pour émettre les données
   - **Loader** : `$line = yield new AcceptanceResultBucket($line)` pour confirmer l'écriture
   - **Transformer** : `$line = yield new AcceptanceResultBucket($transformedLine)` pour transformer

5. **Flat map implicite** : Les Buckets permettent de retourner 0, 1 ou N résultats
   - 0 résultat : `EmptyResultBucket()`
   - 1 résultat : `AcceptanceResultBucket($data)`
   - N résultats : `AcceptanceResultBucket($data1, [$data2, $data3, ...])`

6. **Gestion mémoire** : Ne jamais charger toutes les données en mémoire

7. **Instanciation directe** : Les classes sont instanciées par le code généré (AST PHP)

## Performance

Les composants sont optimisés pour traiter de gros volumes de données en streaming, minimisant l'utilisation mémoire.
```

## 2. Plugins API Client

### 2.1 Principes Fondamentaux

#### Architecture Repository
- **Séparation des Responsabilités** : Séparer clairement la logique métier de l'accès aux données
- **Abstraction** : Créer une couche d'abstraction entre le code métier et l'API
- **Testabilité** : Faciliter les tests en permettant le mocking des repositories
- **Flexibilité** : Permettre le changement d'implémentation sans impact sur le code métier

#### Patterns d'Interaction API
- **Repository Pattern** : Encapsuler la logique d'accès aux données
- **Factory Pattern** : Créer les instances de repositories
- **Builder Pattern** : Construire les requêtes API complexes
- **Strategy Pattern** : Gérer différents types d'authentification

### 2.2 Structure du Plugin

```
plugin-name/
├── composer.json
├── README.md
├── src/
│   ├── Service.php                 # Service principal avec attribut Pipeline
│   ├── Configuration.php           # Configuration racine
│   ├── Configuration/
│   │   ├── Client.php             # Configuration client
│   │   ├── Extractor.php          # Configuration extracteur
│   │   └── Loader.php             # Configuration chargeur
│   ├── Factory/
│   │   ├── Client.php             # Factory client
│   │   ├── Extractor.php          # Factory extracteur
│   │   ├── Loader.php             # Factory chargeur
│   │   └── Repository/
│   │       ├── Client.php         # Repository client
│   │       ├── Extractor.php      # Repository extracteur
│   │       └── Loader.php         # Repository chargeur
│   ├── Builder/
│   │   ├── Client.php             # Builder client (génère AST PHP)
│   │   ├── Extractor.php          # Builder extracteur (génère AST PHP)
│   │   └── Loader.php             # Builder chargeur (génère AST PHP)
│   ├── Capacity/                  # Capacités API (patterns Strategy)
│   │   ├── Extractor/
│   │   │   ├── All.php
│   │   │   ├── Get.php
│   │   │   └── ListPerPage.php
│   │   └── Loader/
│   │       ├── Upsert.php
│   │       └── Delete.php
│   ├── Exception/                 # Exceptions spécialisées
│   │   ├── NoApplicableCapacityException.php
│   │   └── MissingAuthenticationMethodException.php
│   └── Builder/                   # Builders pour les capacités
│       ├── Extractor/
│       └── Loader/
├── tests/
│   ├── functional/                # Tests fonctionnels
│   ├── unit/                      # Tests unitaires
│   └── integration/               # Tests d'intégration
└── examples/                      # Exemples d'utilisation
```

### 2.3 Développement du Service Principal

#### Service avec Attribut Pipeline
```php
<?php

declare(strict_types=1);

namespace Kiboko\Plugin\Akeneo;

use Kiboko\Contract\Configurator;
use Symfony\Component\Config\Definition\Exception as Symfony;
use Symfony\Component\Config\Definition\Processor;
use Symfony\Component\ExpressionLanguage\ExpressionFunctionProviderInterface;
use Symfony\Component\ExpressionLanguage\ExpressionLanguage;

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
        if ($this->processor->processConfiguration($this->configuration, $config)) {
            return true;
        }
        return false;
    }

    public function compile(array $config): Factory\Repository\Extractor|Factory\Repository\Lookup|Factory\Repository\Loader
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
        
        try {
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
        } catch (MissingAuthenticationMethodException $exception) {
            throw new Configurator\InvalidConfigurationException('Your Akeneo API configuration is missing an authentication method, you should either define "username" or "token" options.', previous: $exception);
        } catch (Symfony\InvalidTypeException|Symfony\InvalidConfigurationException $exception) {
            throw new Configurator\InvalidConfigurationException($exception->getMessage(), previous: $exception);
        }

        throw new Configurator\InvalidConfigurationException('Could not determine if the factory should build an extractor, a loader or a lookup.');
    }
}
```

### 2.4 Développement des Capacités (Strategy Pattern)

#### Interface Capacity
```php
<?php

declare(strict_types=1);

namespace Kiboko\Plugin\Akeneo\Capacity;

interface CapacityInterface
{
    public function applies(array $config): bool;
    public function getBuilder(array $config): Builder\BuilderInterface;
}
```

#### Capacité Extractor All
```php
<?php

declare(strict_types=1);

namespace Kiboko\Plugin\Akeneo\Capacity\Extractor;

use Kiboko\Plugin\Akeneo\Builder\BuilderInterface;
use Symfony\Component\ExpressionLanguage\ExpressionLanguage;

final class All implements CapacityInterface
{
    public function __construct(private ExpressionLanguage $interpreter)
    {
    }

    public function applies(array $config): bool
    {
        return array_key_exists('type', $config) && $config['type'] === 'products'
            && array_key_exists('method', $config) && $config['method'] === 'all';
    }

    public function getBuilder(array $config): BuilderInterface
    {
        return new Builder\Extractor\All($this->interpreter, $config);
    }
}
```

### 2.5 Développement des Factories

#### Factory Extractor avec Capacités
```php
<?php

declare(strict_types=1);

namespace Kiboko\Plugin\Akeneo\Factory;

use Kiboko\Contract\Configurator;
use Kiboko\Plugin\Akeneo;
use Symfony\Component\Config\Definition\ConfigurationInterface;
use Symfony\Component\Config\Definition\Exception as Symfony;
use Symfony\Component\Config\Definition\Processor;
use Symfony\Component\ExpressionLanguage\ExpressionLanguage;

final readonly class Extractor implements Configurator\FactoryInterface
{
    private Processor $processor;
    private ConfigurationInterface $configuration;
    /** @var iterable<Akeneo\Capacity\CapacityInterface> */
    private iterable $capacities;

    public function __construct(
        private ExpressionLanguage $interpreter = new ExpressionLanguage(),
    ) {
        $this->processor = new Processor();
        $this->configuration = new Akeneo\Configuration\Extractor();
        $this->capacities = [
            new Akeneo\Capacity\Extractor\All($this->interpreter),
            new Akeneo\Capacity\Extractor\Get($this->interpreter),
            new Akeneo\Capacity\Extractor\ListPerPage($this->interpreter),
        ];
    }

    public function configuration(): ConfigurationInterface
    {
        return $this->configuration;
    }

    public function normalize(array $config): array
    {
        try {
            return $this->processor->processConfiguration($this->configuration, $config);
        } catch (Symfony\InvalidTypeException|Symfony\InvalidConfigurationException $exception) {
            throw new Configurator\InvalidConfigurationException($exception->getMessage(), previous: $exception);
        }
    }

    public function validate(array $config): bool
    {
        try {
            $this->normalize($config);
            return true;
        } catch (Configurator\ConfigurationExceptionInterface) {
            return false;
        }
    }

    private function findCapacity(array $config): Akeneo\Capacity\CapacityInterface
    {
        foreach ($this->capacities as $capacity) {
            if ($capacity->applies($config)) {
                return $capacity;
            }
        }

        throw new NoApplicableCapacityException(message: 'No capacity was able to handle the configuration.');
    }

    public function compile(array $config): Repository\Extractor
    {
        try {
            $builder = new Akeneo\Builder\Extractor(
                $this->findCapacity($config)->getBuilder($config)
            );
        } catch (NoApplicableCapacityException $exception) {
            throw new Configurator\InvalidConfigurationException(message: 'Your Akeneo API configuration is using some unsupported capacity, check your "type" and "method" properties to a suitable set.', previous: $exception);
        }

        return new Repository\Extractor($builder);
    }
}
```

## 3. Guidelines Communes

### 3.1 Configuration

#### Structure de Configuration Standard
```php
class Configuration implements PluginConfigurationInterface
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
                        // Configuration spécifique à l'extracteur
                    ->end()
                ->end()
                ->arrayNode('loader')
                    ->children()
                        // Configuration spécifique au chargeur
                    ->end()
                ->end()
                ->arrayNode('client')
                    ->children()
                        // Configuration spécifique au client (API seulement)
                    ->end()
                ->end()
            ->end();

        return $builder;
    }
}
```

### 3.2 Gestion des Erreurs

#### Hiérarchie des Exceptions
```php
// Exception de base pour les plugins
abstract class PluginException extends \Exception
{
    public function __construct(
        string $message = "",
        int $code = 0,
        ?\Throwable $previous = null,
        private ?array $context = null
    ) {
        parent::__construct($message, $code, $previous);
    }
    
    public function getContext(): ?array
    {
        return $this->context;
    }
}

// Exception pour les erreurs de configuration
class ConfigurationException extends PluginException
{
    public function __construct(string $message = "Configuration error", array $context = [])
    {
        parent::__construct($message, 0, null, $context);
    }
}

// Exception pour les erreurs de validation
class ValidationException extends PluginException
{
    public function __construct(string $message = "Validation error", array $context = [])
    {
        parent::__construct($message, 0, null, $context);
    }
}
```

### 3.3 Tests

#### Structure des Tests
```
tests/
├── functional/                # Tests fonctionnels
│   ├── ExtractorTest.php
│   ├── LoaderTest.php
│   └── IntegrationTest.php
├── unit/                      # Tests unitaires
│   ├── ConfigurationTest.php
│   ├── FactoryTest.php
│   ├── BuilderTest.php
│   └── RepositoryTest.php
└── integration/               # Tests d'intégration
    ├── ApiTest.php
    └── FlowTest.php
```

#### Configuration PHPUnit
```xml
<?xml version="1.0" encoding="UTF-8"?>
<phpunit xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:noNamespaceSchemaLocation="https://schema.phpunit.de/10.0/phpunit.xsd"
         bootstrap="vendor/autoload.php"
         colors="true"
         processIsolation="false"
         stopOnFailure="false">
    <testsuites>
        <testsuite name="unit">
            <directory>tests/unit</directory>
        </testsuite>
        <testsuite name="functional">
            <directory>tests/functional</directory>
        </testsuite>
        <testsuite name="integration">
            <directory>tests/integration</directory>
        </testsuite>
    </testsuites>
    
    <coverage>
        <include>
            <directory suffix=".php">src</directory>
        </include>
        <exclude>
            <directory>src/Exception</directory>
        </exclude>
    </coverage>
</phpunit>
```

### 3.4 Documentation

#### Structure de la Documentation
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

## 4. Checklist de Développement

### 4.1 Avant le Développement
- [ ] Analyser les besoins et choisir le pattern approprié
- [ ] Définir la structure du plugin
- [ ] Configurer Composer et les dépendances
- [ ] Créer la structure de base des dossiers

### 4.2 Pendant le Développement
- [ ] Implémenter le service principal
- [ ] Créer les configurations et schémas
- [ ] Développer les factories et builders
- [ ] Implémenter les repositories
- [ ] Ajouter la gestion d'erreurs
- [ ] Implémenter le logging

### 4.3 Tests
- [ ] Tests unitaires pour chaque composant
- [ ] Tests fonctionnels pour les cas d'usage
- [ ] Tests d'intégration pour les APIs
- [ ] Tests de performance pour les gros volumes
- [ ] Tests de mémoire pour les plugins flow

### 4.4 Documentation
- [ ] README.md avec exemples
- [ ] Documentation des configurations
- [ ] Exemples d'utilisation
- [ ] Guide de dépannage

### 4.5 Validation
- [ ] Code review
- [ ] Tests de régression
- [ ] Validation des performances
- [ ] Tests d'intégration

## 5. Conclusion

Ces guidelines fournissent un cadre complet pour le développement des deux familles de plugins du Gyroscops Compiler. En suivant ces principes et patterns, les développeurs peuvent créer des plugins robustes, performants et maintenables qui s'intègrent parfaitement dans l'écosystème du compilateur.

### Points Clés à Retenir

1. **Flow Component** : 
   - Utiliser le streaming et `yield` pour les performances
   - Implémenter les interfaces de `php-etl/pipeline-contracts`
   - Créer des paquets flow séparés avec les classes `Extractor`, `Loader`, `Transformer`
   
2. **API Client** : 
   - Suivre les patterns repository et la gestion d'erreurs HTTP
   - Utiliser le pattern Strategy avec les Capacités
   - Injecter le client dans les builders via `withClient()`
   
3. **Interfaces obligatoires** :
   - `ExtractorInterface` : `extract(): \Generator` émet des données brutes
   - `LoaderInterface` : `load(): \Generator` reçoit des données et retourne des Buckets
   - `TransformerInterface` : `transform(): \Generator` transforme et retourne des Buckets
   
4. **Objets Bucket** :
   - Les Loaders et Transformers doivent TOUJOURS retourner des Buckets
   - `AcceptanceResultBucket` pour les succès (1 ou N résultats)
   - `RejectionResultBucket` pour les erreurs et rejets
   - `EmptyResultBucket` pour filtrer (0 résultat)
   - Les Buckets permettent un flat map implicite et la gestion des rejets
   
5. **Tests** : Couvrir tous les aspects avec des tests appropriés
6. **Documentation** : Maintenir une documentation à jour et complète
7. **Performance** : Optimiser pour les gros volumes de données en streaming
8. **Maintenabilité** : Écrire du code clair et bien structuré selon les patterns établis
