# Configurer un projet Symfony avec Docker (FrankenPHP + PostgreSQL)

Guide de référence pour monter un projet Symfony de zéro, basé sur la config du projet **Botanique** (déc. 2026).
Stack : **Symfony 8.2 / PHP 8.5 / FrankenPHP / PostgreSQL 18 + pgvector**, avec **PHPStan** et **PHP CS Fixer**.

---

## Sommaire

1. [Vue d'ensemble](#1-vue-densemble)
2. [Arborescence](#2-arborescence)
3. [Dockerfile](#3-dockerfile)
4. [docker-compose.yml](#4-docker-composeyml)
5. [Caddyfile](#5-caddyfile)
6. [.dockerignore](#6-dockerignore)
7. [Variables d'environnement](#7-variables-denvironnement)
8. [Installer Symfony dans le conteneur](#8-installer-symfony-dans-le-conteneur)
9. [PHPStan](#9-phpstan)
10. [PHP CS Fixer](#10-php-cs-fixer)
11. [PHPStan vs PHP CS Fixer](#11-phpstan-vs-php-cs-fixer)
12. [Raccourcis Composer](#12-raccourcis-composer)
13. [Commandes utiles](#13-commandes-utiles)
14. [Dépannage](#14-dépannage)
15. [Checklist nouveau projet](#15-checklist-nouveau-projet)

---

## 1. Vue d'ensemble

| Service | Image | Rôle |
|---|---|---|
| `app` | build local (`dunglas/frankenphp`) | Serveur web (Caddy) + PHP intégré, Composer |
| `db` | `pgvector/pgvector:pg18` | PostgreSQL 18 avec l'extension pgvector |

**Pourquoi FrankenPHP ?** Un seul conteneur fait serveur web + PHP (pas de Nginx + PHP-FPM séparés). Il gère nativement le streaming (SSE), HTTP/2-3, et intègre **Mercure** (temps réel), utile plus tard.

**Pourquoi PostgreSQL plutôt que MySQL ?**
- **pgvector** : stockage et recherche vectorielle (embeddings, RAG) directement en SQL, avec index HNSW. MySQL Community a un type `VECTOR` mais sans fonction de distance ni index (réservés à HeatWave, payant).
- `jsonb` indexable et requêtable, pratique pour des réglages en JSON.
- Doctrine supporte les deux aussi bien.

**pgvector, c'est quoi ?** Un PostgreSQL **normal** + une extension. Tant qu'on n'a pas fait `CREATE EXTENSION vector;`, c'est du PostgreSQL classique. L'image `pgvector/pgvector` évite juste d'installer l'extension soi-même.

---

## 2. Arborescence

```
mon-projet/
├── .dockerignore
├── .env                 # variables pour docker compose (secrets, NON versionné)
├── .env.example         # modèle sans secret (versionné)
├── Caddyfile
├── Dockerfile
├── docker-compose.yml
├── app/                 # le projet Symfony (monté dans /app)
├── db/                  # données PostgreSQL (NON versionné)
├── db_dump/             # dumps SQL, monté dans /var/tmp
└── log/                 # logs Caddy
```

Le projet Symfony vit dans `app/`. Le reste, c'est l'infra.

---

## 3. Dockerfile

```dockerfile
FROM dunglas/frankenphp:1.13.0-php8.5-alpine

# utilisés par Composer (récupérer / décompresser les paquets)
RUN apk add --no-cache git unzip

COPY --from=composer:2 /usr/bin/composer /usr/local/bin/composer

RUN install-php-extensions pdo_pgsql gd zip xsl intl

WORKDIR /app

EXPOSE 80
```

Explications :
- **Image figée** (`1.13.0-php8.5-alpine`) : builds reproductibles. Alpine = image légère.
- **Composer** copié depuis l'image officielle `composer:2` (multi-stage), pas besoin de l'installer.
- **`install-php-extensions`** : script fourni par l'image, installe les extensions avec leurs dépendances système.
  - `pdo_pgsql` : connexion PostgreSQL (remplacer par `pdo_mysql` si MySQL).
  - `intl` : traductions, formats de dates/nombres (requis par beaucoup de composants Symfony).
  - `gd` : images, `zip` : archives, `xsl` : transformations XML.
  - **Inutile d'ajouter** `dom`, `opcache`, `tokenizer`, `mbstring`, `json`, `ctype` : déjà inclus dans l'image PHP officielle (opcache est intégré d'office depuis PHP 8.5).
- **Aucun `COPY` du code** : en dev, le code est monté par volume (`./app:/app`), donc les modifs sont visibles instantanément.

Amélioration possible en dev : activer le `php.ini` de développement (erreurs affichées, etc.) :

```dockerfile
RUN cp "$PHP_INI_DIR/php.ini-development" "$PHP_INI_DIR/php.ini"
```

> Après toute modification du Dockerfile : `docker compose up -d --build`.

---

## 4. docker-compose.yml

```yaml
services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: ${PROJECT_NAME}-php
    depends_on:
      db:
        condition: service_healthy
    ports:
      - "8067:80"
    restart: "no"
    volumes:
      - ./app:/app
      - ./Caddyfile:/etc/frankenphp/Caddyfile
      - ./log:/var/log
    networks:
      - LAMP

  db:
    image: pgvector/pgvector:pg18
    container_name: ${PROJECT_NAME}-postgres
    ports:
      - "127.0.0.1:5433:5432"
    volumes:
      - ./db:/var/lib/postgresql
      - ./db_dump:/var/tmp
    restart: "no"
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -h 127.0.0.1 -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 5s
      timeout: 3s
      retries: 10
      start_period: 30s
    networks:
      - LAMP

networks:
  LAMP:
```

### Points importants

**Nom de service ≠ nom de conteneur**
- `app` / `db` = **noms de service**. Utilisés par `docker compose exec app ...` et comme **nom d'hôte** sur le réseau Docker (Symfony se connecte à `db`, pas à `localhost`).
- `container_name` (`monprojet-php`) = nom du conteneur, utilisé par `docker exec` (sans « compose »).

**Ports `HÔTE:CONTENEUR`**
- `8067:80` : l'appli est sur http://localhost:8067.
- `127.0.0.1:5433:5432` : la base n'écoute **que sur ta machine** (pas sur le réseau local). `5433` côté Mac pour ne pas entrer en conflit avec un éventuel PostgreSQL local.
- Pour un client SQL (TablePlus, DBeaver…) depuis le Mac : hôte `127.0.0.1`, port `5433`.
- Depuis le conteneur `app` : hôte `db`, port `5432`.
- Conseil : mettre aussi `127.0.0.1:8067:80` si l'appli n'a pas à être visible sur le réseau.

**Healthcheck + `depends_on: condition: service_healthy`**
- Sans ça, `app` peut démarrer avant que la base soit prête.
- `pg_isready` teste si PostgreSQL accepte les connexions.
- `-h 127.0.0.1` : force un test **par le réseau**. Pendant l'initialisation, PostgreSQL n'écoute que sur un socket local : le test échoue donc tant que l'init n'est pas terminée (pas de faux « healthy »).
- `$${POSTGRES_USER}` : le double `$` empêche Compose de remplacer la variable. C'est le shell **du conteneur** qui la lit.
- `start_period: 30s` : délai de grâce au premier démarrage (init plus longue), les échecs n'y sont pas comptés.
- Vérifier : `docker compose ps` → la base passe de `(health: starting)` à `(healthy)`.

**Volume PostgreSQL 18**
- Monter `/var/lib/postgresql` et **pas** `/var/lib/postgresql/data` : depuis la v18, l'image range les données dans un sous-dossier par version. L'ancien chemin fait échouer le démarrage.
- Le dossier `./db` doit être **vide** (ou absent) au premier démarrage. Des fichiers MySQL dedans = PostgreSQL refuse de démarrer.

**Équivalent MySQL (pour mémoire)**
```yaml
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "127.0.0.1"]
```
(`mysqladmin ping` renvoie un succès dès que le serveur répond, même sans mot de passe.)

---

## 5. Caddyfile

```caddyfile
{
    frankenphp
    auto_https off
}

:80 {
    root * /app/public

    log {
        output file /var/log/caddy.log {
            roll_size 10MiB
            roll_keep 5
        }
    }

    encode zstd gzip
    php_server
}
```

- `frankenphp` : active le module PHP de Caddy.
- `auto_https off` : pas de certificat en local, on reste en HTTP.
- `root * /app/public` : le dossier public de Symfony.
- `php_server` : sert les fichiers statiques et envoie le reste à `public/index.php`.
- Monté dans `/etc/frankenphp/Caddyfile` (chemin des versions récentes de FrankenPHP).
- ⚠️ **SSE / streaming** : `encode zstd gzip` peut retenir un flux `text/event-stream` au lieu de l'envoyer au fil de l'eau. Si un stream arrive « d'un bloc », exclure ce type de la compression.

---

## 6. .dockerignore

```
db
db_dump
log
app
```

Le contexte de build est `.` : sans ce fichier, Docker envoie **tout** le dossier (dont les données de la base) au démon à chaque build → lent, et peut échouer sur les droits des fichiers de la base. Le Dockerfile ne copie aucun fichier du projet, on peut donc tout exclure.

---

## 7. Variables d'environnement

Il y a **deux niveaux** à ne pas confondre :

| Fichier | Lu par | Contenu | Versionné ? |
|---|---|---|---|
| `.env` (racine) | `docker compose` | `PROJECT_NAME`, `POSTGRES_*` | ❌ non |
| `.env.example` (racine) | humains | même clés, sans valeur | ✅ oui |
| `app/.env` | Symfony | valeurs par défaut, **sans secret** | ✅ oui |
| `app/.env.local` | Symfony | secrets et config locale | ❌ non |

`.env` racine :
```
PROJECT_NAME=monprojet
POSTGRES_DB=monprojet
POSTGRES_USER=monprojet
POSTGRES_PASSWORD=changeme
```

`app/.env.local` :
```
DATABASE_URL="postgresql://monprojet:changeme@db:5432/monprojet?serverVersion=18&charset=utf8"
```
- Hôte **`db`** (nom du service), port **`5432`** (port interne, pas 5433).
- `serverVersion=18` évite à Doctrine de deviner la version.

---

## 8. Installer Symfony dans le conteneur

> Toujours lancer les commandes **depuis le dossier du projet** (là où est `docker-compose.yml`).

```bash
cd ~/Documents/mon-projet

# 1. Démarrer
docker compose up -d --build
docker compose ps                     # attendre db (healthy)

# 2. Squelette Symfony dans /app (qui doit être vide)
docker compose exec app composer create-project symfony/skeleton:"8.2.*" .

# 3. Empêcher Symfony d'ajouter sa propre config Docker (on a déjà la nôtre)
docker compose exec app composer config --json extra.symfony.docker false

# 4. Pack webapp (Twig, Doctrine, formulaires, sécurité, PHPUnit, Messenger…)
docker compose exec app composer require webapp
```

- `symfony new --webapp` n'est pas dispo dans le conteneur (pas de CLI Symfony) : les étapes 2 + 4 font la même chose.
- Sans l'étape 3, le pack ajoute un `compose.yaml` dans `app/` avec une 2ᵉ base de données en doublon.
- « Do not run Composer as root » : avertissement sans conséquence ici (sur Mac, les fichiers t'appartiennent quand même).

Puis créer `app/.env.local` (voir §7) et vérifier :

```bash
docker compose exec app php bin/console about                          # Symfony 8.2.x, PHP 8.5
docker compose exec app php bin/console dbal:run-sql "SELECT version()" # PostgreSQL 18
```
Et ouvrir http://localhost:8067 → page d'accueil Symfony.

Activer pgvector (le moment venu, dans une **migration Doctrine**) :
```sql
CREATE EXTENSION IF NOT EXISTS vector;
```

### Recettes Symfony Flex « contrib »

À l'installation de certains paquets, Composer demande :
```
The recipe for this package comes from the "contrib" repository...
Do you want to execute this recipe? [y] [n] [a] [p]
```
- Une **recette** = fichiers de config créés automatiquement (ex. `phpstan.dist.neon`).
- « contrib » = recettes communautaires, moins contrôlées que les officielles.
- Répondre **`y`** au cas par cas après un coup d'œil. Éviter **`p`** (accepte toutes les futures recettes contrib sans demander).

---

## 9. PHPStan

### C'est quoi ?

Un **analyseur statique** : il lit le code **sans l'exécuter** et trouve des bugs :
- appel d'une méthode qui n'existe pas, mauvais type passé à une fonction ;
- variable possiblement `null` utilisée sans vérification ;
- type de retour non respecté, code mort, propriété jamais définie…

Il ne touche **jamais** au code : il produit un rapport d'erreurs.

### Les niveaux (0 → 10)

Chaque niveau ajoute des règles plus strictes :

| Niveau | Vérifie en plus |
|---|---|
| 0 | erreurs de base : classes/fonctions inconnues, mauvais nombre d'arguments |
| 1–2 | variables possiblement indéfinies, méthodes inconnues sur tous les types, PHPDoc |
| 3–4 | types de retour, types des propriétés, code mort |
| 5 | types des arguments passés aux fonctions |
| 6 | **typage obligatoire** (types manquants sur paramètres/retours/propriétés) |
| 7 | types union partiellement faux |
| 8 | appels de méthode sur un type pouvant être `null` |
| 9 | `mixed` strict |
| 10 (`max`) | `mixed` implicite également strict |

Sur un **projet neuf**, viser haut dès le début (6 minimum, 8+ si possible) : c'est facile tant qu'il y a peu de code. Sur un vieux projet, commencer bas et monter progressivement.

### Installation

```bash
docker compose exec app composer require --dev phpstan/phpstan
# recette contrib → y  (crée phpstan.dist.neon)

docker compose exec app composer require --dev phpstan/extension-installer phpstan/phpstan-symfony phpstan/phpstan-doctrine
# "trust phpstan/extension-installer ?" → y
```

- **phpstan-symfony** : comprend le conteneur de services, `$this->getParameter()`, les commandes console…
- **phpstan-doctrine** : comprend les repositories, le DQL, les types des entités.
- **extension-installer** : plugin Composer qui branche automatiquement les extensions dans PHPStan (pas besoin de les déclarer dans le `.neon`).

### Configuration : `app/phpstan.dist.neon`

```neon
parameters:
    level: 6
    paths:
        - bin/
        - config/
        - public/
        - src/
        - tests/
    # Aide phpstan-symfony à connaître les services (générer le cache dev avant)
    symfony:
        containerXmlPath: var/cache/dev/App_KernelDevDebugContainer.xml
```

- `phpstan.dist.neon` = config partagée (versionnée).
- `phpstan.neon` = surcharge locale perso (ignorée par git), prioritaire si présente.
- Si un dossier listé dans `paths` n'existe pas → erreur `Path /app/tests does not exist`.

### Utilisation

```bash
docker compose exec app vendor/bin/phpstan analyse --memory-limit=1G
```

- `--memory-limit=1G` : la limite PHP par défaut (128M) est souvent trop juste.
- Chaque erreur affiche fichier, ligne, message. On corrige **le code**, pas PHPStan.

### Ignorer des erreurs (avec parcimonie)

Ponctuellement, dans le code :
```php
/** @phpstan-ignore argument.type */
$foo->bar($baz);
```
(toujours préciser l'identifiant de l'erreur, affiché dans le rapport.)

**Baseline** (pour un projet existant plein d'erreurs) : on « gèle » les erreurs actuelles et PHPStan ne signale plus que les nouvelles.
```bash
docker compose exec app vendor/bin/phpstan analyse --memory-limit=1G --generate-baseline
```
Puis dans `phpstan.dist.neon` :
```neon
includes:
    - phpstan-baseline.neon
```
Sur un projet neuf : pas de baseline, on corrige au fil de l'eau.

---

## 10. PHP CS Fixer

### C'est quoi ?

Un outil de **style de code** (coding standard) : indentation, espaces, ordre des `use`, accolades, guillemets, lignes vides… Il **réécrit** les fichiers pour qu'ils respectent les règles choisies.

Il ne cherche **pas** de bugs. Son but : un code uniforme, quel que soit l'auteur, et des diffs Git qui ne montrent que les vrais changements.

### Installation

```bash
docker compose exec app composer require --dev friendsofphp/php-cs-fixer
# recette → y  (crée .php-cs-fixer.dist.php)
```

### Configuration : `app/.php-cs-fixer.dist.php`

```php
<?php

$finder = (new PhpCsFixer\Finder())
    ->in(__DIR__)
    ->exclude('var')
    ->notPath([
        'config/bundles.php',
        'config/reference.php',
    ])
;

return (new PhpCsFixer\Config())
    ->setRules([
        '@Symfony' => true,
    ])
    ->setFinder($finder)
;
```

- **Finder** = quels fichiers traiter. `vendor/` est exclu d'office, on exclut aussi `var/` (cache) et les fichiers générés par Symfony.
- **`@Symfony`** = jeu de règles officiel de Symfony (inclut PSR-12 / PER). Autres jeux : `@PER-CS`, `@PhpCsFixer` (plus strict).
- Règles « risky » (`@Symfony:risky`) : peuvent changer le comportement du code (ex. `declare(strict_types=1)` ajouté partout). Les activer exige `->setRiskyAllowed(true)` et une relecture du diff.
- Une règle précise se surcharge : `'yoda_style' => false,` après `@Symfony`.
- `.php-cs-fixer.dist.php` = versionné. `.php-cs-fixer.php` = surcharge locale. `.php-cs-fixer.cache` = cache, à ignorer dans git.

### Utilisation

**Vérifier sans modifier** (ce qu'on lance en CI) :
```bash
docker compose exec app vendor/bin/php-cs-fixer fix --dry-run --diff
```

**Corriger les fichiers** :
```bash
docker compose exec app vendor/bin/php-cs-fixer fix
```

Bon réflexe : committer son travail **avant** de lancer `fix`, pour voir clairement ce que l'outil a changé.

### PHP 8.5

Si la version de PHP CS Fixer ne déclare pas encore supporter PHP 8.5, elle refuse de tourner. Mettre à jour le paquet, ou en attendant :
```bash
docker compose exec -e PHP_CS_FIXER_IGNORE_ENV=1 app vendor/bin/php-cs-fixer fix
```

---

## 11. PHPStan vs PHP CS Fixer

| | PHPStan | PHP CS Fixer |
|---|---|---|
| Question posée | « Ce code est-il **correct** ? » | « Ce code est-il **bien écrit** (forme) ? » |
| Trouve | bugs, erreurs de types, code mort | espaces, indentation, ordre des imports… |
| Modifie le code ? | ❌ jamais | ✅ oui (`fix`) |
| Config | `phpstan.dist.neon` | `.php-cs-fixer.dist.php` |
| En CI | `phpstan analyse` | `php-cs-fixer fix --dry-run --diff` |

Ils sont **complémentaires** : on utilise les deux. Ordre conseillé avant un commit : `cs-fix` → `phpstan` → `phpunit`.

---

## 12. Raccourcis Composer

Dans `app/composer.json`, ajouter à la section `"scripts"` (à côté des `auto-scripts` existants) :

```json
"scripts": {
    "phpstan": "phpstan analyse --memory-limit=1G",
    "cs": "php-cs-fixer fix --dry-run --diff",
    "cs-fix": "php-cs-fixer fix",
    "test": "phpunit",
    "qa": ["@cs", "@phpstan", "@test"]
}
```

Puis :
```bash
docker compose exec app composer phpstan
docker compose exec app composer cs-fix
docker compose exec app composer qa      # tout d'un coup (= ce que fera la CI)
```

---

## 13. Commandes utiles

```bash
# Conteneurs
docker compose up -d                 # démarrer
docker compose up -d --build         # démarrer en reconstruisant l'image (après modif du Dockerfile)
docker compose down                  # arrêter (les données de ./db sont conservées)
docker compose ps                    # état + santé
docker compose logs -f app           # logs en direct
docker compose exec app sh           # shell dans le conteneur (plus besoin de préfixer chaque commande)

# Symfony
docker compose exec app php bin/console cache:clear
docker compose exec app php bin/console make:entity
docker compose exec app php bin/console make:migration
docker compose exec app php bin/console doctrine:migrations:migrate

# Base de données
docker compose exec db psql -U monprojet -d monprojet              # console SQL
docker compose exec db pg_dump -U monprojet monprojet > db_dump/dump.sql
```

---

## 14. Dépannage

| Erreur | Cause | Solution |
|---|---|---|
| `no configuration file provided: not found` | commande lancée hors du dossier du projet | `cd` dans le dossier qui contient `docker-compose.yml` |
| `service "xxx" is not running` / introuvable | nom du **conteneur** donné à `docker compose exec` | utiliser le nom du **service** (`app`), ou `docker exec -it monprojet-php ...` |
| `Path /app/tests does not exist` (PHPStan) | dossier listé dans `paths` absent (ex. pack webapp pas installé) | installer ce qui manque (`composer require webapp`) ou retirer le chemin |
| `Allowed memory size ... exhausted` (PHPStan) | limite PHP 128M | `--memory-limit=1G` |
| PostgreSQL ne démarre pas, erreur sur le dossier de données | `./db` contient d'anciennes données (MySQL, autre version) ou mauvais chemin de volume | vider `./db`, monter `/var/lib/postgresql` (v18+) |
| `app` démarre mais connexion DB refusée | `DATABASE_URL` avec `localhost` ou port `5433` | hôte `db`, port `5432` |
| Un `compose.yaml` est apparu dans `app/` | recette Docker de Symfony | `composer config --json extra.symfony.docker false` avant `require webapp`, supprimer le fichier |
| PHP CS Fixer refuse PHP 8.5 | version non encore compatible | mettre à jour, ou `PHP_CS_FIXER_IGNORE_ENV=1` |
| Stream SSE reçu d'un seul bloc | compression Caddy | exclure `text/event-stream` de `encode` |

---

## 15. Checklist nouveau projet

- [ ] Copier `Dockerfile`, `docker-compose.yml`, `Caddyfile`, `.dockerignore`
- [ ] Choisir un port libre pour l'appli et la base
- [ ] Créer `.env` (racine) + `.env.example` sans secret
- [ ] `docker compose up -d --build` → `db` en `(healthy)`
- [ ] `composer create-project symfony/skeleton:"8.2.*" .`
- [ ] `composer config --json extra.symfony.docker false`
- [ ] `composer require webapp`
- [ ] `app/.env.local` avec `DATABASE_URL` (hôte `db`, port `5432`)
- [ ] Vérifier `bin/console about` + `dbal:run-sql "SELECT version()"` + http://localhost:PORT
- [ ] PHPStan + extensions Symfony/Doctrine, régler le niveau
- [ ] PHP CS Fixer + `.php-cs-fixer.dist.php`
- [ ] Scripts Composer (`qa`)
- [ ] `git init`, `.gitignore` racine : `.env`, `db/`, `db_dump/`, `log/`
- [ ] CI : `composer qa`
