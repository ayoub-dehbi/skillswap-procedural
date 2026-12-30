# SkillSwap OOP — Conception orientée objet

Document de conception (Partie 1 du brief). Il sert de référence pendant la
refactorisation et de support pour la présentation du code lors de la soutenance.

## 1. Analyse de l'existant

L'application procédurale contient 14 pages PHP dans `src/`. Chaque page :

- ouvre la session et vérifie les droits à la main (13 copies du même `if`) ;
- écrit ses requêtes SQL en ligne (25 requêtes réparties dans les pages) ;
- duplique les règles de validation RG5 (atelier) et RG6 (mot de passe) ;
- mélange traitement, accès aux données et affichage HTML.

| Responsabilité identifiée | Code actuel | Classe cible |
|---|---|---|
| Connexion PDO | `src/config/db.php` (variable globale `$pdo`) | `BaseDeDonnees` (Singleton) |
| Identité et rôles | `login.php`, `register.php`, `logout.php`, sessions | `Utilisateur` + `Authentification` |
| Atelier et ses règles RG5 | `index.php`, `atelier.php`, `ateliers/*` | `Atelier` + `AtelierRepository` |
| Compétence et administration | `admin/*`, cases à cocher des formulaires | `Competence` + `CompetenceRepository` |
| Comptes et profils | `register.php`, `profil.php` | `UtilisateurRepository` + `Authentification` |
| Recherches et statistiques | `index.php`, `statistiques.php` | `AtelierRepository` + `StatistiqueRepository` |

## 2. Diagramme de classes UML

```mermaid
classDiagram
    direction LR

    class BaseDeDonnees {
        -static ?BaseDeDonnees $instance
        -PDO $pdo
        -__construct()
        -__clone()
        +getInstance()$ BaseDeDonnees
        +getPdo() PDO
    }

    class AuthentificationInterface {
        <<interface>>
        +inscrire(nom, email, motDePasse, confirmation) Utilisateur
        +connecter(email, motDePasse) bool
        +deconnecter() void
        +estConnecte() bool
        +utilisateurCourant() ?Utilisateur
        +exigerConnexion() void
        +exigerRole(role) void
    }

    class Authentification {
        -UtilisateurRepository $utilisateurs
        +inscrire(nom, email, motDePasse, confirmation) Utilisateur
        +connecter(email, motDePasse) bool
        +deconnecter() void
        +estConnecte() bool
        +estAdmin() bool
        +utilisateurCourant() ?Utilisateur
        +exigerConnexion() void
        +exigerRole(role) void
    }

    class Utilisateur {
        -?int $id
        -string $nom
        -string $email
        -string $motDePasse
        -string $role
        -DateTimeImmutable $dateInscription
        +__construct(string $nom, string $email, string $motDePasseClair)
        +verifierMotDePasse(string $clair) bool
        +definirMotDePasse(string $clair) void
        +estAdmin() bool
        +__toString() string
        +fromRow(array)$ self
    }

    class Atelier {
        -?int $id
        -string $titre
        -string $description
        -DateTimeImmutable $dateAtelier
        -string $lieu
        -int $nombrePlaces
        -float $prix
        -string $niveau
        -?Utilisateur $animateur
        -Competence[] $competences
        +estFutur() bool
        +contientCompetence(Competence c) bool
        +ajouterCompetence(Competence c) void
        +retirerCompetence(Competence c) void
        +libelleNiveau() string
        +__toString() string
        +fromRow(array)$ self
    }

    class Competence {
        -?int $id
        -string $nom
        -string $domaine
        +__construct(string $nom, string $domaine)
        +__toString() string
        +fromRow(array)$ self
    }

    class UtilisateurRepository {
        +trouverParEmail(string email) ?Utilisateur
        +trouverParId(int id) ?Utilisateur
        +ajouter(Utilisateur u) int
        +modifier(Utilisateur u) void
    }

    class AtelierRepository {
        +rechercher(string q, string niveau, int competence) array
        +trouverParId(int id) ?Atelier
        +ateliersDe(int animateurId) array
        +creer(Atelier a, int[] competenceIds) int
        +modifier(Atelier a, int[] competenceIds) void
        +supprimer(int id, int animateurId) bool
    }

    class CompetenceRepository {
        +toutes() array
        +trouverParId(int id) ?Competence
        +competencesDe(int atelierId) array
        +ajouter(Competence c) int
        +modifier(Competence c) void
        +supprimer(int id) bool
    }

    class StatistiqueRepository {
        +competencesParNombreAteliers() array
        +ateliersParDomaine() array
        +prixMoyenParDomaine() array
    }

    Authentification ..|> AuthentificationInterface : implémente
    Authentification --> UtilisateurRepository : utilise
    UtilisateurRepository --> BaseDeDonnees : PDO
    AtelierRepository --> BaseDeDonnees : PDO
    CompetenceRepository --> BaseDeDonnees : PDO
    StatistiqueRepository --> BaseDeDonnees : PDO
    AtelierRepository --> Atelier : hydrate
    CompetenceRepository --> Competence : hydrate
    AtelierRepository ..> CompetenceRepository : compétences liées

    Utilisateur "1" --> "0..*" Atelier : anime
    Atelier "*" --> "*" Competence : mobilise
```

## 3. Les classes métier (Partie 2)

### `Utilisateur`

Représente la table `utilisateurs`. Propriétés privées et typées ; l'identifiant
et la date d'inscription ne changent jamais après l'hydratation (`readonly`).

| Membre | Rôle |
|---|---|
| `__construct(string $nom, string $email, string $motDePasseClair)` | Hash le mot de passe avec `password_hash()` (RG6) |
| `verifierMotDePasse(string $clair): bool` | `password_verify()` (RG6) |
| `estAdmin(): bool` / `estMembre(): bool` | Rôles du cahier des charges |
| `__toString(): string` | Retourne le nom (affichage dans les vues) |
| `fromRow(array $ligne): static` | Transforme une ligne PDO en objet |

### `Atelier`

Représente la table `ateliers`. Porte les règles RG5 et la relation N-M.

| Membre | Rôle |
|---|---|
| `estFutur(): bool` | La date doit être future à la création (RG5) |
| `ajouterCompetence()` / `retirerCompetence()` | Relation Many-to-Many |
| `contientCompetence(Competence $c): bool` | Vérifie une association |
| `libelleNiveau(): string` | `match` : `debutant` → `Débutant`… |
| `__toString(): string` | Retourne le titre |

### `Competence`

Représente la table `competences`. La plus simple des trois : `__construct`,
getters, `__toString` (retourne le nom), `fromRow`.

## 4. Les relations (Partie 3)

| Relation | Base de données | En objets |
|---|---|---|
| Utilisateur **1—0..N** Atelier | `ateliers.animateur_id` → `utilisateurs.id` | `Atelier::getAnimateur(): ?Utilisateur` ; `AtelierRepository::ateliersDe(int $animateurId)` |
| Atelier **N—N** Competence | table de liaison `atelier_competence` | `Atelier::$competences` (tableau d'objets) ; `AtelierRepository::creer()` / `modifier()` insèrent les liens dans une transaction ; `CompetenceRepository::competencesDe(int $atelierId)` |

Cohérence avec la base : un atelier a exactement un animateur (colonne
obligatoire), au moins une compétence (RG1/RG2, vérifié en PHP), la suppression
d'un atelier ne touche pas les compétences (les liens partent en cascade, RG3).

## 5. Accès aux données (Partie 4)

`BaseDeDonnees` est un **Singleton** (explicitement cité lors de la soutenance) :
constructeur privé, `__clone` privé, `getInstance()` crée le PDO à la première
appel et le réutilise ensuite. Le DSN se construit à partir des variables
`DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` fournies par Docker
Compose.

> **PostgreSQL ou MySQL ?** Le brief mentionne MySQL, mais le dépôt a été
> migré vers PostgreSQL 16 (commit `cab785b`) avec PDO `pgsql`. PDO reste
> identique : seuls le DSN et quelques éléments SQL changent (`STRING_AGG`,
> `ILIKE`, `RETURNING id` au lieu de `lastInsertId()`). On conserve
> PostgreSQL et on le précise à la soutenance. Toutes les requêtes restent
> **préparées**.

Les repositories reçoivent le PDO par **injection de dépendance** (promotion de
propriété dans le constructeur) et regroupent tout le SQL :

- `UtilisateurRepository` : inscription, profil, recherche par e-mail ;
- `AtelierRepository` : catalogue + recherche/filtres, CRUD complet, gestion
  transactionnelle des liens atelier/compétence ;
- `CompetenceRepository` : CRUD admin + compétences d'un atelier ;
- `StatistiqueRepository` : requêtes des statistiques (questions SQL 4, 5, 6).

## 6. Authentification (Partie 5)

`AuthentificationInterface` fixe le contrat : `inscrire`, `connecter`,
`deconnecter`, `estConnecte`, `utilisateurCourant`, `exigerConnexion`,
`exigerRole`. `Authentification` implémente ce contrat avec :

- `UtilisateurRepository` pour trouver un compte par e-mail ;
- `password_hash()` / `password_verify()` conservés tels quels (RG6) ;
- `session_regenerate_id(true)` à la connexion, `session_destroy()` à la sortie ;
- `exigerRole('membre'|'admin')` qui remplace les 13 vérifications copiées.

## 7. Fonctionnalités modernes de PHP 8 (Partie 6)

| Fonctionnalité | Utilisation concrète prévue |
|---|---|
| `declare(strict_types=1)` | En tête de **chaque** fichier de classe |
| Typage des propriétés / paramètres / retours | Toutes les entités et repositories |
| Types d'union | `setId(int|string $id)` : PDO PostgreSQL renvoie les `BIGINT` en `string`, on accepte et on cast |
| Promotion des propriétés | `public function __construct(private readonly PDO $pdo) {}` |
| Propriétés `readonly` | `Utilisateur::$id`, `$dateInscription`, le PDO du Singleton |
| Expression `match` | `Atelier::libelleNiveau()`, aiguillage des rôles |
| Bonus envisageable | Énumération `Niveau` (PHP 8.1) adossée à la colonne `varchar` |

## 8. Organisation du projet (Partie 7)

```
src/
├── config/BaseDeDonnees.php        Singleton PDO
├── Entity/                         Utilisateur, Atelier, Competence
├── Repository/                     Utilisateur, Atelier, Competence, Statistique
├── Service/                        Authentification (+ interface), validateurs RG5/RG6
├── Controller/                     pages existantes allégées (mêmes URL .php)
└── includes/                       header/footer réutilisés sans changement
public/…                            reste servi par Apache (points d'entrée minces)
composer.json                       autoload PSR-4 : App\ → src/
```

Décisions :

- Les **URL restent identiques** (`/login.php`, `/ateliers/edit.php`…) : chaque
  ancien fichier devient un contrôleur mince qui appelle les classes. Le README,
  les liens et les vérifications restent valables.
- **Composer + autoload PSR-4** remplace les `require_once`.
- Un seul validationneur RG5 partagé par `create.php` et `edit.php` supprime la
  duplication (~100 lignes).
- PSR-12 et PHPStan en fin de parcours.

## 9. Plan de refactorisation en 7 jours

| Jour | Contenu | Partie du brief |
|---|---|---|
| J1 (30/12) | Ce document, diagramme UML, `composer init`, autoload | 1, 7 |
| J2 (31/12) | `BaseDeDonnees` (Singleton), entités `Utilisateur`, `Competence` | 2, 4 |
| J3 (01-02/01) | Entité `Atelier` + `AtelierRepository` (catalogue puis CRUD) | 2, 3, 4 |
| J4 (03/01) | `AuthentificationInterface` + `Authentification` ; login/register/logout/profil | 5 |
| J5 (04-05/01) | Admin compétences, statistiques, validateur RG5 partagé | 4, 7 |
| J6 (06/01) | PHP 8 (match, readonly, unions…), PSR-12, documentation du README | 6, 7 |
| J7 (07/01) | Régressions complètes, répétition de soutenance, marge | — |

Livraison : **08/01/2027 avant 17h00**.

## 10. Régressions à rejouer après chaque étape

Reprendre la section « Vérifications à réaliser en local » du README :

1. Catalogue sans session : 12 ateliers ; filtre « Mécanique vélo » → 3.
2. Samira : tableau de bord → 4 ateliers ; accès à `/ateliers/edit.php?id=2`
   (atelier d'Ali) refusé.
3. Créer un atelier à 2 compétences → consulter → modifier → supprimer ; les
   compétences restent disponibles.
4. Sara : créer, renommer, supprimer une compétence ; « HTML » en double refusé.
5. Statistiques : « Yoga » → 0 ; domaine « Numérique » → ateliers 4, 9 et 11
   comptés une fois, prix moyen 6,67 DH.
