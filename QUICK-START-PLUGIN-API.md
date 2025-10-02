# Quick Start - Génération de Plugin API

## En 5 Minutes

### 1. Prépare Tes Informations (2 min)
- [ ] URL de la spécification OpenAPI
- [ ] Type d'authentification (Bearer Token, API Key, etc.)
- [ ] Liste des endpoints GET (extractors)
- [ ] Liste des endpoints POST/PUT/PATCH (loaders)

### 2. Copie le Template (30 sec)
Ouvre [`prompt-generation-plugin-api.md`](./prompt-generation-plugin-api.md) et copie le contenu.

### 3. Remplis le Template (2 min)
Remplis les sections :
- Nom du service
- URL OpenAPI
- Type d'authentification
- Endpoints prioritaires

### 4. Soumets à l'IA (30 sec)
```
Je veux créer un plugin Gyroscops Compiler pour l'API {NOM}.

Tu dois respecter TOUTES les spécifications des fichiers du dossier `audit/` :
- audit/guidelines-plugins.md
- audit/patterns-architecturaux.md

[Ton template rempli ici]

Génère le plugin complet.
```

### 5. Valide le Résultat (5 min)
```bash
cd plugins/{nom-plugin}
composer install
composer test
composer phpstan
```

## Exemple Ultra-Rapide

```
Je veux créer un plugin Gyroscops pour l'API JSONPlaceholder.

Respecte toutes les specs du dossier `audit/`.

Informations :
- URL OpenAPI : https://jsonplaceholder.typicode.com/
- Auth : Aucune
- Plugin : jsonplaceholder
- Namespace : Kiboko\Plugin\JsonPlaceholder

Extractors :
- GET /posts - Liste des posts
- GET /users - Liste des users

Loaders :
- POST /posts - Créer un post
- PUT /posts/{id} - Modifier un post

Génère le plugin complet.
```

## Besoin de Plus de Détails ?

- **Guide complet** : [`UTILISATION-PROMPT-API.md`](./UTILISATION-PROMPT-API.md)
- **Exemples détaillés** : [`exemple-prompt-api.md`](./exemple-prompt-api.md)
- **Template complet** : [`prompt-generation-plugin-api.md`](./prompt-generation-plugin-api.md)

## Checklist Minimale

Après génération, vérifie :
- [ ] `composer.json` présent
- [ ] `Service.php` avec `#[Configurator\Pipeline]`
- [ ] `Configuration/` avec schémas Symfony
- [ ] `Builder/` génère du code AST
- [ ] `Factory/` compile les configs
- [ ] `tests/` avec tests fonctionnels
- [ ] `README.md` documenté
- [ ] `composer test` passe ✅
- [ ] `composer phpstan` passe ✅

## Prêt à Démarrer ! 🚀

Suis ces étapes et tu auras un plugin fonctionnel en quelques minutes.


