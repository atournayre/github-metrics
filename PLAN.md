# GitHub Metrics - Plan du projet

## Objectif

Système de collecte quotidienne de métriques GitHub pour analyse long terme de l'activité des repositories.

## Stack technique

- **Backend** : Symfony 6.4 + Doctrine ORM
- **API** : API Platform (optionnel, si besoin d'exposer les métriques)
- **Base de données** : PostgreSQL
- **Dashboard** : Twig + Chart.js ou ApexCharts
- **Conteneurisation** : Docker Compose
- **API GitHub** : REST API (v3) ou GraphQL API (v4)

## Architecture du projet

```
github-metrics/
├── config/
│   └── packages/
│       └── doctrine.yaml
├── src/
│   ├── Command/
│   │   └── CollectMetricsCommand.php      # Commande cron quotidienne
│   ├── Entity/
│   │   ├── Repository.php                  # Repos GitHub à surveiller
│   │   ├── DailySnapshot.php               # Snapshot quotidien des métriques
│   │   └── Metric.php                      # Détails métriques (si nécessaire)
│   ├── Repository/
│   │   ├── RepositoryRepository.php
│   │   └── DailySnapshotRepository.php
│   ├── Service/
│   │   ├── GitHubApiClient.php            # Client API GitHub
│   │   ├── MetricsCollector.php           # Logique de collecte
│   │   └── MetricsAggregator.php          # Agrégation (semaine, mois, année)
│   └── Controller/
│       └── DashboardController.php        # Contrôleur du dashboard
├── templates/
│   └── dashboard/
│       └── index.html.twig                # Template du dashboard
├── docker-compose.yml
├── Dockerfile
└── README.md
```

## Entités principales

### Repository

Représente un repository GitHub à surveiller.

```php
<?php

namespace App\Entity;

use Doctrine\ORM\Mapping as ORM;

#[ORM\Entity]
class Repository
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $id = null;

    #[ORM\Column(length: 255)]
    private string $owner;

    #[ORM\Column(length: 255)]
    private string $name;

    #[ORM\Column]
    private bool $isActive = true;

    #[ORM\Column]
    private \DateTimeImmutable $createdAt;

    // Getters/Setters...
}
```

### DailySnapshot

Snapshot quotidien des métriques d'un repository.

```php
<?php

namespace App\Entity;

use Doctrine\ORM\Mapping as ORM;

#[ORM\Entity]
#[ORM\Index(columns: ['repository_id', 'snapshot_date'])]
class DailySnapshot
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $id = null;

    #[ORM\ManyToOne(targetEntity: Repository::class)]
    #[ORM\JoinColumn(nullable: false)]
    private Repository $repository;

    #[ORM\Column(type: 'date')]
    private \DateTimeImmutable $snapshotDate;

    // Pull Requests
    #[ORM\Column]
    private int $prsOpened = 0;

    #[ORM\Column]
    private int $prsClosed = 0;

    #[ORM\Column]
    private int $prsMerged = 0;

    #[ORM\Column]
    private int $prsCommented = 0;

    #[ORM\Column]
    private int $prsReviewed = 0;

    // Issues
    #[ORM\Column]
    private int $issuesOpened = 0;

    #[ORM\Column]
    private int $issuesClosed = 0;

    #[ORM\Column]
    private int $issuesCommented = 0;

    // Contributors
    #[ORM\Column]
    private int $uniqueContributors = 0;

    // Temps moyens (en heures)
    #[ORM\Column(type: 'float', nullable: true)]
    private ?float $avgTimeToMerge = null;

    #[ORM\Column(type: 'float', nullable: true)]
    private ?float $avgTimeToClose = null;

    #[ORM\Column(type: 'float', nullable: true)]
    private ?float $avgTimeToFirstReview = null;

    #[ORM\Column]
    private \DateTimeImmutable $createdAt;

    // Getters/Setters...
}
```

## Workflow

### 1. Configuration des repositories

Interface pour ajouter/retirer des repos à surveiller :
- Nom du repo (owner/name)
- Activation/Désactivation

### 2. Collecte quotidienne

Commande Symfony exécutée via cron (tous les jours à 00h00) :

```bash
bin/console app:collect-metrics
```

**Processus :**
1. Récupérer tous les repositories actifs
2. Pour chaque repo :
   - Appeler l'API GitHub pour récupérer les données des dernières 24h
   - Calculer les métriques
   - Créer un `DailySnapshot`
   - Persister en base

**API GitHub - Endpoints utilisés :**
- `/repos/{owner}/{repo}/pulls` (filtres : state, created, updated)
- `/repos/{owner}/{repo}/issues` (filtres : state, created, updated)
- `/repos/{owner}/{repo}/pulls/{number}/reviews`
- `/repos/{owner}/{repo}/pulls/{number}/comments`

### 3. Dashboard

Page web affichant :
- **Vue d'ensemble** : métriques du jour en cours
- **Graphiques temporels** :
  - PRs ouvertes/fermées/mergées par jour/semaine/mois
  - Issues ouvertes/fermées par jour/semaine/mois
  - Temps moyens (merge, close, first review)
  - Contributors actifs
- **Filtres** :
  - Période (jour, semaine, mois, année, custom)
  - Repository spécifique ou tous
- **Export** : CSV/JSON des données

**Librairies JS :**
- Chart.js ou ApexCharts pour les graphiques
- Alpine.js ou Stimulus pour l'interactivité (léger)

## Services

### GitHubApiClient

Service wrapper autour de l'API GitHub.

```php
<?php

namespace App\Service;

use Symfony\Contracts\HttpClient\HttpClientInterface;

class GitHubApiClient
{
    private const API_BASE_URL = 'https://api.github.com';

    public function __construct(
        private HttpClientInterface $httpClient,
        private string $githubToken
    ) {}

    public function getPullRequests(string $owner, string $repo, array $filters = []): array
    {
        // Implémentation...
    }

    public function getIssues(string $owner, string $repo, array $filters = []): array
    {
        // Implémentation...
    }

    // Autres méthodes...
}
```

### MetricsCollector

Service qui orchestre la collecte des métriques.

```php
<?php

namespace App\Service;

use App\Entity\Repository;
use App\Entity\DailySnapshot;

class MetricsCollector
{
    public function __construct(
        private GitHubApiClient $githubClient
    ) {}

    public function collectForRepository(Repository $repository, \DateTimeImmutable $date): DailySnapshot
    {
        // 1. Récupérer les données GitHub
        // 2. Calculer les métriques
        // 3. Créer et retourner le DailySnapshot
    }

    private function calculateMetrics(array $pullRequests, array $issues): array
    {
        // Logique de calcul des métriques
    }
}
```

### MetricsAggregator

Service pour agréger les snapshots quotidiens en vues hebdomadaires/mensuelles/annuelles.

```php
<?php

namespace App\Service;

use App\Repository\DailySnapshotRepository;

class MetricsAggregator
{
    public function __construct(
        private DailySnapshotRepository $snapshotRepository
    ) {}

    public function aggregateByWeek(int $repositoryId, \DateTimeImmutable $startDate): array
    {
        // Agréger les snapshots par semaine
    }

    public function aggregateByMonth(int $repositoryId, int $year, int $month): array
    {
        // Agréger les snapshots par mois
    }

    public function aggregateByYear(int $repositoryId, int $year): array
    {
        // Agréger les snapshots par année
    }
}
```

## Configuration

### GitHub Token

Créer un Personal Access Token avec les permissions :
- `repo` (accès aux repos publics/privés)
- `read:org` (si besoin d'accès à une organisation)

Stocker le token dans `.env.local` :

```
GITHUB_TOKEN=ghp_xxxxxxxxxxxxx
```

### Cron

Ajouter dans la crontab :

```
0 0 * * * cd /path/to/github-metrics && /usr/bin/php bin/console app:collect-metrics >> /var/log/github-metrics.log 2>&1
```

## Docker Compose

```yaml
version: '3.8'

services:
  app:
    build: .
    volumes:
      - .:/var/www/html
    ports:
      - "8000:8000"
    environment:
      DATABASE_URL: postgresql://user:pass@db:5432/github_metrics
      GITHUB_TOKEN: ${GITHUB_TOKEN}
    depends_on:
      - db

  db:
    image: postgres:16
    environment:
      POSTGRES_DB: github_metrics
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
    volumes:
      - db_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

volumes:
  db_data:
```

## Prochaines étapes

1. Initialiser le projet Symfony
2. Configurer Docker Compose
3. Créer les entités et migrations
4. Implémenter GitHubApiClient
5. Créer la commande de collecte
6. Développer le dashboard
7. Configurer le cron
8. Tests et optimisations

## Questions en suspens

- **GraphQL vs REST** : GraphQL permet de réduire les appels API (limite de rate : 5000/h REST vs points/h GraphQL)
- **Token type** : Personal Access Token ou GitHub App ?
- **Rétention des données** : Combien de temps garder les snapshots quotidiens ?
- **Notifications** : Alertes si métriques anormales ?
