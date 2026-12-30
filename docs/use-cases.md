# SkillSwap OOP — Diagramme de cas d'utilisation

Livrable n° 3 du brief. Il décrit ce que l'application permet de faire, du point
de vue de ses utilisateurs, **sans parler du code**. Il complète le diagramme de
classes de [conception.md](conception.md) : les cas d'utilisation listent les
fonctionnalités à conserver, le diagramme de classes montre la nouvelle
organisation du code qui les assure.

Le comportement décrit ici est vérifié dans le code source actuel (accès,
rôles, pages concernées).

## 1. Les symboles utilisés

| Symbole | Signification |
|---|---|
| 🧍 Acteur | Rôle extérieur au système (Visiteur, Membre, Administratrice) |
| `( ovale )` | Cas d'utilisation : un objectif utilisateur, formulé avec un verbe |
| Grand rectangle | Frontière du système : tout ce qui est dedans est réalisé par l'application |
| Flèche pleine | L'acteur participe au cas d'utilisation |
| Flèche épaisse | Généralisation d'acteurs : le Membre et l'Administratrice peuvent tout ce que fait le Visiteur |
| `«include»` (pointillé) | Le cas de base exécute **toujours** le cas inclus |
| `«extend»` (pointillé) | Le cas d'extension est une variation **facultative** du cas de base |

## 2. Le diagramme

```mermaid
flowchart LR
    visiteur["🧍 Visiteur"]
    membre["🧍 Membre"]
    admin["🧍 Administratrice"]

    membre ==>|"généralisation"| visiteur
    admin ==>|"généralisation"| visiteur

    subgraph SYSTEME["SkillSwap"]
        uc1(["Consulter le catalogue"])
        uc2(["Rechercher par titre"])
        uc3(["Filtrer par niveau ou compétence"])
        uc4(["Consulter une fiche atelier"])
        uc5(["Consulter les statistiques"])
        uc6(["S'inscrire"])
        uc7(["Se connecter"])
        uc8(["Créer un atelier"])
        uc9(["Modifier un de mes ateliers"])
        uc10(["Supprimer un de mes ateliers"])
        uc11(["Associer des compétences à un atelier"])
        uc12(["Voir mon tableau de bord"])
        uc13(["Modifier mon profil"])
        uc14(["Supprimer mon compte"])
        uc15(["Se déconnecter"])
        uc16(["Gérer les compétences"])
    end

    %% Visiteur : accès publics
    visiteur --> uc1
    visiteur --> uc4
    visiteur --> uc5
    visiteur --> uc6
    visiteur --> uc7

    %% Extensions facultatives de la consultation
    uc2 -.->|"«extend»"| uc1
    uc3 -.->|"«extend»"| uc1

    %% Membre : accès réservés au rôle membre
    membre --> uc8
    membre --> uc9
    membre --> uc10
    membre --> uc12
    membre --> uc13
    membre --> uc14
    membre --> uc15

    uc8 -.->|"«include»"| uc11
    uc9 -.->|"«include»"| uc11

    %% Administratrice
    admin --> uc16
    admin --> uc15
```

À noter sur ce diagramme (points qui montrent la maîtrise de l'application) :

- **L'Administratrice ne crée pas d'ateliers.** `src/ateliers/create.php`
  renvoie 403 si le rôle n'est pas exactement `membre`. La règle métier
  « un membre anime ses ateliers » est respectée jusqu'au diagramme.
- **Les statistiques sont publiques.** `src/statistiques.php` n'exige pas de
  session ; la vérification de rôle n'y sert qu'à afficher le bon menu.
- **Le Membre hérite du Visiteur** : une fois connecté, il continue à consulter
  le catalogue et les fiches — inutile de redessiner ces flèches.
- **L'Administratrice ne voit ni `dashboard.php` ni `profil.php`** : ces pages
  renvoient 403 pour tout rôle autre que `membre`.

## 3. Acteurs et accès vérifiés dans le code

| Acteur | Définition | Pages accessibles | Protection constatée |
|---|---|---|---|
| Visiteur | Aucune session | `index.php`, `atelier.php`, `statistiques.php`, `login.php`, `register.php` | Aucune (pages publiques) |
| Membre | Session avec `role = membre` | Toutes les pages visiteur + `dashboard.php`, `profil.php`, `ateliers/create.php`, `ateliers/edit.php`, `ateliers/delete.php` | Redirection vers `/login.php` sans session, puis 403 si `role !== 'membre'` |
| Administratrice | Session avec `role = admin` | Toutes les pages visiteur + `admin/competences.php`, `admin/competence-create.php`, `admin/competence-edit.php` | Redirection sans session, puis 403 si `role !== 'admin'` |

## 4. Cas d'utilisation et règles métier

| Cas d'utilisation | Description | Règle du cahier des charges | Pages actuelles → classes cibles |
|---|---|---|---|
| Consulter le catalogue | Liste des ateliers à venir, triée par date | Fonctionnalité « Consultation et affichage des ateliers » | `index.php` → `AtelierRepository::rechercher()` |
| Rechercher par titre (extend) | Champ de recherche libre dans le catalogue | « Recherche par titre » | `index.php?q=` → paramètre de `rechercher()` |
| Filtrer par niveau ou compétence (extend) | Deux filtres combinables | « Filtrage par compétence ou par niveau » | `index.php?niveau=` / `?competence=` → paramètres de `rechercher()` |
| Consulter une fiche atelier | Détail d'un atelier et de son animateur | « Consultation et affichage » | `atelier.php` → `AtelierRepository::trouverParId()` |
| Consulter les statistiques | Compétences par nombre d'ateliers, domaines, prix moyen | « Affichage des statistiques » | `statistiques.php` → `StatistiqueRepository` |
| S'inscrire | Créer un compte membre | RG6 : mot de passe ≥ 8 caractères, `password_hash()` | `register.php` → `Authentification::inscrire()` |
| Se connecter | Ouvrir une session | Vérification par `password_verify()`, `session_regenerate_id()` | `login.php` → `Authentification::connecter()` |
| Se déconnecter | Fermer la session | `session_destroy()` | `logout.php` → `Authentification::deconnecter()` |
| Créer un atelier | Publier un atelier futur | RG5 : date future, places ≥ 1, prix ≥ 0 ; RG1/RG2 : au moins une compétence | `ateliers/create.php` → `AtelierRepository::creer()` |
| Modifier un de mes ateliers | Changer un atelier que j'anime | RG5 allégée : une ancienne date peut être conservée ; propriété vérifiée | `ateliers/edit.php` → `AtelierRepository::modifier()` |
| Supprimer un de mes ateliers | Retirer mon atelier | RG3 : les liens atelier/compétence partent en cascade, les compétences restent | `ateliers/delete.php` → `AtelierRepository::supprimer()` |
| Associer des compétences (include) | Choisir ≥ 1 compétence à la création/modification | RG1/RG2 : relation Many-to-Many via `atelier_competence` | cases à cocher → transaction dans `AtelierRepository` |
| Voir mon tableau de bord | Retrouver mes ateliers | « Gestion du profil utilisateur » | `dashboard.php` → `AtelierRepository::ateliersDe()` |
| Modifier mon profil | Changer nom, e-mail, mot de passe | RG4 : le mot de passe actuel est demandé ; RG6 pour le nouveau | `profil.php` → `UtilisateurRepository::modifier()` + `Authentification` |
| Supprimer mon compte | Fermer son compte | RG4 : impossible tant que j'anime des ateliers | `profil.php` → `UtilisateurRepository::supprimer()` |
| Gérer les compétences | Créer, renommer, supprimer une compétence | Nom unique refusé en double ; suppression bloquée si utilisée (RG3) | `admin/*` → `CompetenceRepository` |

## 5. Deux scénarios détaillés pour la soutenance

### Se connecter

| | |
|---|---|
| **Acteur** | Visiteur (ou Membre, ou Administratrice) |
| **Précondition** | Avoir un compte |
| **Scénario nominal** | 1. Saisir e-mail et mot de passe. 2. Le système vérifie le hash avec `password_verify()`. 3. Le système renouvelle l'identifiant de session, mémorise `utilisateur_id` et `role`. 4. Redirection vers le catalogue. |
| **Extension** | Identifiants incorrects → message « Adresse e-mail ou mot de passe incorrect », aucune session ouverte. |

### Créer un atelier

| | |
|---|---|
| **Acteur** | Membre |
| **Précondition** | Être connecté avec le rôle `membre` (sinon redirection ou 403) |
| **Scénario nominal** | 1. Ouvrir le formulaire. 2. Renseigner titre, description, date future, lieu, places, prix, niveau et cocher au moins une compétence. 3. Le système valide (RG5), ouvre une transaction, insère l'atelier, récupère son identifiant, insère les liens `atelier_competence`, valide la transaction. 4. Redirection vers le catalogue avec confirmation. |
| **Extensions** | Données invalides → le formulaire se réaffiche avec l'erreur. Compétence introuvable ou id invalide → requête refusée. |

## 6. Exporter le diagramme

Le bloc Mermaid ci-dessus est rendu directement par GitHub. Pour un PNG/PDF à
remettre, copier le bloc dans [mermaid.live](https://mermaid.live) et exporter,
ou redessiner les mêmes cases dans draw.io (forme *acteur* et *ellipse* UML).
