# Guide d'Utilisation du Prompt de Génération de Plugin API

## Vue d'Ensemble

Ce guide explique comment utiliser le système de prompts pour générer automatiquement des plugins Gyroscops Compiler pour des APIs REST disposant d'une spécification OpenAPI.

## Flux de Travail

```
┌──────────────────────────────────────────────────────────────┐
│ 1. Préparer les Informations sur l'API                       │
│    - Spécification OpenAPI                                   │
│    - Type d'authentification                                 │
│    - Endpoints prioritaires                                  │
└────────────────────┬─────────────────────────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────────────────────────┐
│ 2. Lire les Guidelines                                       │
│    - documentation/guidelines-plugins.md                     │
│    - documentation/patterns-architecturaux.md                │
└────────────────────┬─────────────────────────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────────────────────────┐
│ 3. Utiliser le Template de Prompt                            │
│    - documentation/prompt-generation-plugin-api.md           │
│    - Remplir toutes les sections                             │
└────────────────────┬─────────────────────────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────────────────────────┐
│ 4. S'inspirer des Exemples                                   │
│    - documentation/exemple-prompt-api.md                     │
│    - Adapter selon vos besoins                               │
└────────────────────┬─────────────────────────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────────────────────────┐
│ 5. Soumettre le Prompt à l'IA                                │
│    - Fournir tous les fichiers documentation/ comme contexte │
│    - Demander la génération complète                         │
└────────────────────┬─────────────────────────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────────────────────────┐
│ 6. Valider le Plugin Généré                                  │
│    - Vérifier la checklist de validation                     │
│    - Lancer les tests                                        │
│    - Vérifier PHPStan et PHP-CS-Fixer                        │
└──────────────────────────────────────────────────────────────┘
```

## Étape 1 : Préparation

### Informations Requises

Avant d'utiliser le prompt, collecte les informations suivantes :

#### 1.1 API à Intégrer
- **Nom du service** : Ex: "Stripe", "GitHub", "Shopify"
- **URL de la spécification OpenAPI** : 
  - Format OpenAPI 3.x préféré
  - Peut être un fichier local ou une URL
- **Version de l'API** : Ex: "v1", "2024-01"
- **Documentation officielle** : Lien vers la doc

#### 1.2 Authentification
Identifie le type d'authentification :
- **Bearer Token** (OAuth2, JWT)
- **API Key** (Header ou Query Parameter)
- **Basic Auth**
- **Custom** (détailler le mécanisme)

Note le nom des headers, le format attendu, etc.

#### 1.3 Endpoints Prioritaires

Liste les endpoints par catégorie :

**Extractors (GET/lecture)** :
- Endpoints pour lire les données
- Indiquer si pagination nécessaire
- Noter les paramètres de filtrage

**Loaders (POST/PUT/PATCH/écriture)** :
- Endpoints pour créer/modifier
- Noter les validations requises
- Identifier les champs obligatoires

#### 1.4 Contraintes Spécifiques
- **Pagination** : Type (offset, cursor, link-based)
- **Rate Limiting** : Limites par minute/heure
- **Idempotence** : Si l'API supporte les idempotency keys
- **Webhooks** : Si des webhooks sont disponibles
- **Modes** : Test/Production, environnements multiples

## Étape 2 : Comprendre les Guidelines

### Documents à Lire

#### 2.1 Guidelines Plugins (`documentation/guidelines-plugins.md`)
Ce document contient :
- L'architecture complète des plugins API Client
- La structure des dossiers et fichiers
- Les patterns de code à respecter
- Les exemples de code complets
- Les règles de gestion d'erreurs HTTP

**Sections importantes** :
- "Plugins API Client (Pattern Akeneo/Shopify)"
- "Service.php avec #[Configurator\Pipeline]"
- "Builder/ pour la génération de code PHP AST"
- "Capacity/ avec Strategy Pattern"
- "Gestion des Erreurs HTTP"

#### 2.2 Patterns Architecturaux (`documentation/patterns-architecturaux.md`)
Ce document détaille :
- Le modèle en couches
- La séparation des responsabilités
- Les patterns de génération de code

#### 2.3 Index (`documentation/index.md`)
Vue d'ensemble de toute la documentation.

## Étape 3 : Utiliser le Template

### Template de Base

Le fichier `documentation/prompt-generation-plugin-api.md` contient un template complet avec :

1. **Contexte** : Description du rôle de l'IA
2. **Objectif** : Ce qui doit être généré
3. **Spécifications à Respecter** : Référence aux guidelines
4. **Informations Requises** : Formulaire à remplir
5. **Livrables Attendus** : Liste exhaustive des fichiers
6. **Instructions de Génération** : Étapes de génération
7. **Contraintes Techniques** : Standards de code
8. **Checklist de Validation** : Points à vérifier

### Comment Utiliser le Template

1. **Copie le template** depuis `prompt-generation-plugin-api.md`
2. **Remplis toutes les sections** avec tes informations
3. **Sois exhaustif** : Plus tu donnes d'informations, meilleur sera le résultat
4. **Précise les contraintes** spécifiques à ton API

## Étape 4 : S'Inspirer des Exemples

### Exemples Disponibles

Le fichier `documentation/exemple-prompt-api.md` contient des exemples complets :

#### Exemple Stripe
- Plugin pour l'API de paiement Stripe
- Authentification par API Key
- Gestion de la pagination cursor-based
- Rate limiting et retry
- Idempotence

**Ce qu'on apprend** :
- Comment structurer les informations
- Comment décrire les contraintes spécifiques
- Quel niveau de détail fournir

#### Exemple GitHub
- Plugin pour l'API GitHub
- Authentification par Token ou GitHub App
- Pagination link-based
- Rate limiting avec headers
- Gestion des webhooks

**Ce qu'on apprend** :
- Gestion de multiples types d'authentification
- Pagination complexe
- Respect du rate limiting

### Adapter les Exemples

1. **Choisis l'exemple** le plus proche de ton API
2. **Adapte les sections** à tes besoins
3. **Garde la structure** générale
4. **Ajoute tes contraintes** spécifiques

## Étape 5 : Soumettre le Prompt

### Préparation du Contexte

Avant de soumettre ton prompt à l'IA, assure-toi de :

1. **Fournir tous les fichiers documentation/** comme contexte :
   ```
   - documentation/guidelines-plugins.md
   - documentation/patterns-architecturaux.md
   - documentation/index.md
   ```

2. **Préciser clairement** que l'IA doit respecter TOUTES ces spécifications

3. **Fournir la spécification OpenAPI** (URL ou contenu)

### Format du Prompt

```markdown
Je veux créer un plugin Gyroscops Compiler pour l'API {NOM}.

Tu dois respecter TOUTES les spécifications définies dans les fichiers 
du dossier `documentation/` que je t'ai fournis en contexte :
- documentation/guidelines-plugins.md
- documentation/patterns-architecturaux.md
- documentation/index.md

[Coller ici le contenu du template rempli]

Génère le plugin complet en respectant TOUTES ces spécifications.
```

## Étape 6 : Validation

### Checklist de Validation

Après avoir reçu le plugin généré, vérifie :

#### 6.1 Structure
- [ ] Tous les dossiers sont présents
- [ ] composer.json est complet
- [ ] README.md est documenté

#### 6.2 Code
- [ ] Service.php avec attribut #[Configurator\Pipeline]
- [ ] Configuration/ avec Symfony Config
- [ ] Builder/ génère du code PHP AST valide
- [ ] Factory/ compile correctement
- [ ] Capacity/ utilise le Strategy Pattern
- [ ] Client/ est correctement intégré

#### 6.3 Tests
- [ ] Tests fonctionnels présents
- [ ] Tests unitaires présents
- [ ] Mocks HTTP utilisés
- [ ] Coverage >= 80%

#### 6.4 Standards
- [ ] PHPStan niveau 8 passe
- [ ] PHP-CS-Fixer passe
- [ ] Pas de dépendances manquantes

#### 6.5 Documentation
- [ ] README.md complet
- [ ] Exemples YAML fonctionnels
- [ ] Commentaires dans le code

### Tests à Exécuter

```bash
# Se placer dans le dossier du plugin
cd plugins/{nom-plugin}

# Installer les dépendances
composer install

# Vérifier PHPStan
composer phpstan

# Vérifier PHP-CS-Fixer
composer cs-check

# Lancer les tests
composer test

# Vérifier le coverage
composer test-coverage
```

### Corrections Potentielles

Si des problèmes sont détectés :

1. **Identifie précisément** le problème
2. **Consulte les guidelines** pour la solution correcte
3. **Demande à l'IA de corriger** en précisant le problème et la section des guidelines à respecter

## Conseils et Bonnes Pratiques

### 1. Sois Exhaustif
Plus tu fournis d'informations dans le prompt, meilleur sera le résultat.

### 2. Utilise la Spécification OpenAPI
La spécification OpenAPI est une mine d'or d'informations. Fournis-la complète.

### 3. Documente les Contraintes Spécifiques
Chaque API a ses particularités. Documente-les clairement :
- Pagination custom
- Rate limiting spécifique
- Formats de données particuliers
- Webhooks et événements

### 4. Priorise les Endpoints
Liste d'abord les endpoints les plus importants. Le plugin peut évoluer ensuite.

### 5. Itère si Nécessaire
N'hésite pas à demander des clarifications ou corrections à l'IA.

### 6. Teste Rapidement
Teste le plugin généré le plus tôt possible pour identifier les problèmes.

### 7. Contribue aux Guidelines
Si tu identifies des patterns manquants ou des améliorations, contribue aux guidelines.

## Ressources

### Documents de Référence
- [Prompt de Génération](./prompt-generation-plugin-api.md) - Template complet
- [Exemples de Prompts](./exemple-prompt-api.md) - Exemples Stripe et GitHub
- [Guidelines Plugins](./guidelines-plugins.md) - Règles complètes
- [Patterns Architecturaux](./patterns-architecturaux.md) - Architecture
- [Index](./index.md) - Vue d'ensemble

### Commandes Utiles

```bash
# Créer un nouveau plugin
mkdir -p plugins/{nom-plugin}/src

# Initialiser composer
cd plugins/{nom-plugin}
composer init

# Ajouter les dépendances standard
composer require php-etl/satellite:0.2.*
composer require php-etl/pipeline-contracts:0.5.*
composer require --dev phpunit/phpunit:^10.0
composer require --dev php-etl/phpunit-extension:^0.7

# Générer le client avec Jane OpenAPI (si applicable)
bin/jane-openapi-generate
```

## Support

Pour toute question :
1. Consulte d'abord les [Guidelines](./guidelines-plugins.md)
2. Cherche dans les [Exemples](./exemple-prompt-api.md)
3. Vérifie l'[Index](./index.md) de la documentation

---

**Avec ce système de prompts, tu peux générer des plugins Gyroscops de haute qualité en respectant automatiquement tous les standards et patterns du projet.**


