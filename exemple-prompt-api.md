# Exemple d'Utilisation du Prompt de Génération de Plugin API

Ce document fournit un exemple concret d'utilisation du [Prompt de Génération de Plugin API](./prompt-generation-plugin-api.md) pour créer un plugin Gyroscops Compiler.

## Exemple : Plugin Shopify

### Prompt Complet

```
Je veux créer un plugin Gyroscops Compiler pour l'API Shopify.

Tu dois respecter TOUTES les spécifications définies dans les fichiers du dossier `documentation/` :
- documentation/guidelines-plugins.md (Architecture des plugins API Client)
- documentation/patterns-architecturaux.md (Patterns d'architecture)
- documentation/index.md (Standards de qualité)

### Informations sur l'API

**API à Intégrer :**
- Nom du service : Shopify
- URL de la spécification OpenAPI : https://shopify.dev/docs/api/admin-rest
- Version de l'API : 2024-01
- Documentation API : https://shopify.dev/docs/api/admin-rest

**Authentification :**
- Type : Bearer Token (Access Token)
- Header : X-Shopify-Access-Token: shpat_...
- Documentation : https://shopify.dev/docs/api/admin-rest#authentication

**Endpoints Prioritaires :**

Extractors (lecture) :
- GET /admin/api/2024-01/customers.json - Liste des clients
- GET /admin/api/2024-01/customers/{id}.json - Détail d'un client
- GET /admin/api/2024-01/orders.json - Liste des commandes
- GET /admin/api/2024-01/orders/{id}.json - Détail d'une commande
- GET /admin/api/2024-01/products.json - Liste des produits
- GET /admin/api/2024-01/products/{id}.json - Détail d'un produit
- GET /admin/api/2024-01/inventory_items.json - Liste des items d'inventaire
- GET /admin/api/2024-01/inventory_levels.json - Niveaux d'inventaire

Loaders (écriture) :
- POST /admin/api/2024-01/customers.json - Créer un client
- PUT /admin/api/2024-01/customers/{id}.json - Mettre à jour un client
- POST /admin/api/2024-01/orders.json - Créer une commande
- PUT /admin/api/2024-01/orders/{id}.json - Mettre à jour une commande
- POST /admin/api/2024-01/products.json - Créer un produit
- PUT /admin/api/2024-01/products/{id}.json - Mettre à jour un produit
- POST /admin/api/2024-01/inventory_levels/set.json - Définir niveau d'inventaire

**Configuration du Plugin :**
- Nom du plugin : shopify
- Namespace : Kiboko\Plugin\Shopify
- Paquet Composer : php-etl/shopify-plugin
- Description courte : Plugin Gyroscops pour l'intégration de l'API Shopify (boutiques, produits, commandes)

**Client API :**
- Utiliser Jane OpenAPI : Oui
- Configuration Jane : Générer automatiquement

### Contraintes Spécifiques

1. **Pagination** : Shopify utilise une pagination link-based (cursor)
   - Header : `Link` avec relation `next` et `previous`
   - Paramètres : `limit` (max 250), `page_info` pour cursor
   - Gérer automatiquement la pagination dans les extractors

2. **Rate Limiting** : 
   - Shopify a un rate limit bucket-based (40 requêtes par seconde max)
   - Header : `X-Shopify-Shop-Api-Call-Limit` (ex: "32/40")
   - Implémenter un retry avec backoff exponentiel pour les 429
   - Respecter le leak rate de 2 requêtes/seconde

3. **Shop Domain** :
   - URL de base : https://{shop}.myshopify.com
   - Configuration du shop domain dans la configuration
   - Validation du format du domaine

4. **Webhooks** (optionnel pour v1) :
   - Support des webhooks Shopify
   - Vérification de signature HMAC
   - Gestion des événements (orders/create, products/update, etc.)

5. **API Versioning** :
   - Support des versions API (format: YYYY-MM)
   - Configuration de la version dans le client
   - Gérer les deprecated endpoints

### Structure Attendue

Génère le plugin complet avec :

1. **composer.json** avec toutes les dépendances
2. **Service.php** avec attribut #[Configurator\Pipeline]
3. **Configuration/** pour tous les steps (Extractor, Loader)
4. **Builder/** pour générer le code AST
5. **Factory/** pour compiler les configurations
6. **Factory/Repository/** pour gérer les repositories
7. **Capacity/** avec le Strategy Pattern pour chaque endpoint
8. **Client/** généré avec Jane OpenAPI
9. **jane/shopify.json** configuration de génération
10. **bin/jane-openapi-generate** script de génération
11. **tests/functional/** avec mocks HTTP
12. **tests/unit/** pour les configurations
13. **README.md** avec documentation complète

### Exemples de Configuration YAML Attendus

Fournis des exemples de configuration YAML pour :
- Extraction de produits
- Extraction de commandes avec pagination
- Création de client
- Mise à jour de produit
- Gestion des erreurs (retry, rejection, rate limiting)

### Checklist de Validation

Assure-toi que le plugin généré respecte :
- ✅ Guidelines plugins (documentation/guidelines-plugins.md)
- ✅ Patterns architecturaux (documentation/patterns-architecturaux.md)
- ✅ Standards de code (PSR-12, PHPStan niveau 8)
- ✅ Tests avec coverage >= 80%
- ✅ Gestion des erreurs HTTP selon les règles
- ✅ Documentation complète
- ✅ Exemples fonctionnels

Génère maintenant le plugin complet en respectant TOUTES ces spécifications.

Ensuite, exécutes `composer install` dans le dossier du plugin que tu viens de générer et corriges toutes les erreurs éventuelles.

Enfin, exécutes les tests PHPUnit et corriges les erreurs éventuelles jusqu'à atteindre une couverture des tests supérieureà 80%.
```

## Exemple : Plugin GitHub

### Prompt Complet

```
Je veux créer un plugin Gyroscops Compiler pour l'API GitHub.

Tu dois respecter TOUTES les spécifications définies dans les fichiers du dossier `documentation/` :
- documentation/guidelines-plugins.md (Architecture des plugins API Client)
- documentation/patterns-architecturaux.md (Patterns d'architecture)
- documentation/index.md (Standards de qualité)

### Informations sur l'API

**API à Intégrer :**
- Nom du service : GitHub
- URL de la spécification OpenAPI : https://raw.githubusercontent.com/github/rest-api-description/main/descriptions/api.github.com/api.github.com.yaml
- Version de l'API : 2022-11-28
- Documentation API : https://docs.github.com/en/rest

**Authentification :**
- Type : Bearer Token (GitHub Token ou GitHub App)
- Header : Authorization: Bearer ghp_...
- Documentation : https://docs.github.com/en/rest/overview/authenticating-to-the-rest-api

**Endpoints Prioritaires :**

Extractors (lecture) :
- GET /repos/{owner}/{repo}/issues - Liste des issues
- GET /repos/{owner}/{repo}/pulls - Liste des pull requests
- GET /repos/{owner}/{repo}/commits - Liste des commits
- GET /repos/{owner}/{repo}/contents/{path} - Contenu d'un fichier
- GET /orgs/{org}/repos - Liste des repositories d'une organisation
- GET /users/{username}/repos - Liste des repositories d'un utilisateur
- GET /repos/{owner}/{repo}/releases - Liste des releases

Loaders (écriture) :
- POST /repos/{owner}/{repo}/issues - Créer une issue
- PATCH /repos/{owner}/{repo}/issues/{issue_number} - Mettre à jour une issue
- POST /repos/{owner}/{repo}/issues/{issue_number}/comments - Commenter une issue
- POST /repos/{owner}/{repo}/pulls - Créer une pull request
- POST /repos/{owner}/{repo}/releases - Créer une release
- PUT /repos/{owner}/{repo}/contents/{path} - Créer/modifier un fichier

**Configuration du Plugin :**
- Nom du plugin : github
- Namespace : Kiboko\Plugin\GitHub
- Paquet Composer : php-etl/github-plugin
- Description courte : Plugin Gyroscops pour l'intégration de l'API GitHub (issues, PRs, repos)

**Client API :**
- Utiliser Jane OpenAPI : Oui
- Configuration Jane : Générer automatiquement

### Contraintes Spécifiques

1. **Pagination** : GitHub utilise une pagination link-based
   - Header : `Link` avec relations next, prev, first, last
   - Paramètres : `page`, `per_page` (max 100)
   - Gérer automatiquement la pagination dans les extractors

2. **Rate Limiting** :
   - GitHub a des limites par heure (5000 pour authentifié, 60 pour non-authentifié)
   - Headers : `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`
   - Implémenter un mécanisme de respect du rate limit

3. **GraphQL Support** (optionnel pour v1) :
   - Support de l'API GraphQL GitHub pour les requêtes complexes

4. **Webhooks** (optionnel pour v1) :
   - Support des webhooks GitHub
   - Vérification de signature

5. **GitHub Apps** :
   - Support de l'authentification GitHub Apps (JWT + Installation Token)
   - Configuration par installation

### Structure Attendue

Génère le plugin complet avec :

1. **composer.json** avec toutes les dépendances
2. **Service.php** avec attribut #[Configurator\Pipeline]
3. **Configuration/** pour tous les steps (Extractor, Loader)
4. **Builder/** pour générer le code AST
5. **Factory/** pour compiler les configurations
6. **Factory/Repository/** pour gérer les repositories
7. **Capacity/** avec le Strategy Pattern pour chaque endpoint
8. **Client/** généré avec Jane OpenAPI
9. **jane/github.json** configuration de génération
10. **bin/jane-openapi-generate** script de génération
11. **tests/functional/** avec mocks HTTP
12. **tests/unit/** pour les configurations
13. **README.md** avec documentation complète

### Exemples de Configuration YAML Attendus

Fournis des exemples de configuration YAML pour :
- Extraction d'issues d'un repository
- Extraction de pull requests avec pagination
- Création d'une issue
- Création d'un commentaire sur issue
- Gestion des erreurs et rate limiting

### Checklist de Validation

Assure-toi que le plugin généré respecte :
- ✅ Guidelines plugins (documentation/guidelines-plugins.md)
- ✅ Patterns architecturaux (documentation/patterns-architecturaux.md)
- ✅ Standards de code (PSR-12, PHPStan niveau 8)
- ✅ Tests avec coverage >= 80%
- ✅ Gestion des erreurs HTTP selon les règles
- ✅ Documentation complète
- ✅ Exemples fonctionnels

Génère maintenant le plugin complet en respectant TOUTES ces spécifications.

Ensuite, exécutes `composer install` dans le dossier du plugin que tu viens de générer et corriges toutes les erreurs éventuelles.

Enfin, exécutes les tests PHPUnit et corriges les erreurs éventuelles jusqu'`a atteindre une couverture des tests supérieureà 80%.
```

## Structure de Réponse Attendue

Lorsque tu utilises ces prompts, l'assistant devrait fournir :

### 1. Analyse Préliminaire
- Confirmation de la compréhension des spécifications
- Analyse de la spécification OpenAPI
- Identification des patterns à utiliser

### 2. Génération de la Structure
```
plugins/shopify/
├── composer.json
├── README.md
├── bin/
│   └── jane-openapi-generate
├── jane/
│   └── shopify.json
├── src/
│   ├── Service.php
│   ├── Configuration.php
│   ├── Configuration/
│   │   ├── Extractor.php
│   │   └── Loader.php
│   ├── Builder/
│   │   ├── Extractor.php
│   │   └── Loader.php
│   ├── Factory/
│   │   ├── Extractor.php
│   │   ├── Loader.php
│   │   └── Repository/
│   │       ├── Extractor.php
│   │       ├── Loader.php
│   │       └── RepositoryTrait.php
│   ├── Capacity/
│   │   ├── Extract/
│   │   │   ├── CustomersExtract.php
│   │   │   ├── OrdersExtract.php
│   │   │   ├── ProductsExtract.php
│   │   │   └── ...
│   │   └── Load/
│   │       ├── CustomersLoad.php
│   │       ├── OrdersLoad.php
│   │       ├── ProductsLoad.php
│   │       └── ...
│   └── Client/
│       ├── Client.php
│       ├── Endpoint/
│       ├── Model/
│       ├── Normalizer/
│       └── ...
└── tests/
    ├── functional/
    │   ├── ServiceTest.php
    │   ├── Factory/
    │   │   ├── ExtractorTest.php
    │   │   └── LoaderTest.php
    │   └── Builder/
    │       ├── ExtractorTest.php
    │       └── LoaderTest.php
    └── unit/
        └── Configuration/
            ├── ExtractorTest.php
            └── LoaderTest.php
```

### 3. Fichiers Générés

Pour chaque fichier, l'assistant devrait fournir :
- Le code complet
- Les commentaires explicatifs
- Les annotations et attributs corrects
- Le respect des patterns définis

### 4. Exemples de Configuration

Des exemples YAML fonctionnels comme :

```yaml
# Extraction de produits Shopify
shopify:
  extractor:
    type: products
    authentication:
      shop: my-store
      token: env('SHOPIFY_ACCESS_TOKEN')
    options:
      limit: 250
      fields:
        - id
        - title
        - variants
        - inventory_quantity
      status: active
    columns:
      - id
      - title
      - vendor
      - product_type
      - created_at
```

### 5. Tests Complets

Des tests fonctionnels avec mocks HTTP :

```php
public function testExtractProducts(): void
{
    $httpClient = (new HttpClientBuilder())
        ->addResponse(
            'GET',
            'https://my-store.myshopify.com/admin/api/2024-01/products.json',
            200,
            [
                'Content-Type' => 'application/json',
                'X-Shopify-Shop-Api-Call-Limit' => '1/40'
            ],
            json_encode([
                'products' => [
                    ['id' => 1234567890, 'title' => 'T-Shirt', 'vendor' => 'Acme'],
                    ['id' => 9876543210, 'title' => 'Jeans', 'vendor' => 'Fashion Co'],
                ],
            ])
        )
        ->getHttpClient();
        
    // Test avec le client mocké
    // ...
}
```

### 6. Documentation

Un README.md complet avec :
- Description du plugin
- Installation
- Configuration
- Exemples d'utilisation
- Endpoints supportés
- Gestion des erreurs
- Contribution

## Notes d'Utilisation

1. **Personnalisation** : Adapte les prompts selon tes besoins spécifiques
2. **Itération** : Demande des clarifications si nécessaire
3. **Validation** : Vérifie toujours la checklist de validation
4. **Tests** : Lance les tests pour s'assurer que tout fonctionne
5. **Documentation** : Complète la documentation si nécessaire

## Ressources

- [Guidelines Plugins](./guidelines-plugins.md) - Règles complètes
- [Prompt Génération Plugin API](./prompt-generation-plugin-api.md) - Template de prompt
- [Patterns Architecturaux](./patterns-architecturaux.md) - Patterns à suivre
- [Index](./index.md) - Vue d'ensemble de la documentation


