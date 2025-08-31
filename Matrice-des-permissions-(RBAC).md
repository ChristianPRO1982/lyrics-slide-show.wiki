# Contrôle d’accès par rôle — RBAC

> Noms alternatifs possibles : **Matrice des permissions (RBAC)** · **Politique d’accès et rôles** · **Rôles, droits et visibilité des données**

## 1) Objectif
Définir clairement qui peut faire quoi (RBAC) sur le site et les règles transversales de sécurité et de visibilité des données.

## 2) Glossaire
- **Rôle** : profil d’utilisateur (ex. *Guest*, *Member*, *Moderator*, *Admin*).
- **Permission / Capacité** : action autorisée sur une **ressource** (ex. *Read, Create, Update, Delete, Moderate, Configure*).
- **Ressource** : l’objet de l’action (pages, contenus, utilisateurs, paramètres, exports…).
- **Portée (scope)** : *own* vs *any* (ex. “éditer **son** contenu” vs “éditer **tout** contenu”).
- **Classification de données** : *publique* / *interne* / *sensible* (PII, admin-only, etc.).

## 3) Rôles
- **Visiteur (Guest)** : non connecté. Lecture des pages publiques et de la plupart des contenus visibles. Aucune écriture.
- **Membre (Member)** : connecté. Fonctionnalités additionnelles, et lecture étendue (voir matrice).
- **Modérateur (Moderator)** : modération, édition globale des contenus. Pas d’administration système (rôles, secrets…).
- **Administrateur (Admin)** : accès complet, y compris rôles, paramètres, sécurité.

> 🔐 **Remarque sécurité** : “accès à toutes les données” pour les *Members* peut être risqué. Appliquer le **moindre privilège** et limiter l’accès aux seules données nécessaires.

## 4) Règles transversales
- **Moindre privilège** et séparation des rôles critiques.  
- **Journalisation** des actions sensibles (modération, exports, paramètres).  
- **Rate-limit** sur actions destructives ; confirmations (“Are you sure?”) pour les suppressions.  
- **Masquage PII** pour les rôles non autorisés ; **exports** contrôlés et tracés.  
- **Revue périodique** des permissions et des comptes à privilèges.

## 5) Matrice des permissions

Légende : ✅ autorisé · ❌ interdit

| Fonctionnalité / Ressource            | Guest | Member | Moderator | Admin |
|---------------------------------------|:-----:|:------:|:---------:|:-----:|
| Voir les pages publiques              |  ✅   |   ✅   |    ✅     |  ✅   |
| Lire **toutes** les données           |  ❌   |   ✅   |    ✅     |  ✅   |
| Créer du contenu                      |  ❌   |   ✅   |    ✅     |  ✅   |
| Éditer son propre contenu             |  ❌   |   ✅   |    ✅     |  ✅   |
| Éditer n’importe quel contenu         |  ❌   |   ❌   |    ✅     |  ✅   |
| Supprimer son propre contenu          |  ❌   |   ✅   |    ✅     |  ✅   |
| Supprimer n’importe quel contenu      |  ❌   |   ❌   |    ✅     |  ✅   |
| Gérer les signalements / modérer      |  ❌   |   ❌   |    ✅     |  ✅   |
| Accéder au tableau de **modération**  |  ❌   |   ❌   |    ✅     |  ✅   |
| Accéder au tableau **admin**          |  ❌   |   ❌   |    ❌     |  ✅   |
| Gérer les utilisateurs                |  ❌   |   ❌   |    ❌     |  ✅   |
| Changer rôles / permissions           |  ❌   |   ❌   |    ❌     |  ✅   |
| Gérer paramètres / secrets            |  ❌   |   ❌   |    ❌     |  ✅   |
| Export de données (bulk/PII)          |  ❌   |   ❌   |    ✅     |  ✅   |

> Astuce : si besoin de nuances, ajoute une colonne **Notes** (ou des sous-lignes “own / any”).

## 6) Cas d’usage (exemples)
- Un **Member** peut supprimer **son** article mais pas celui d’un autre.  
- Un **Moderator** peut masquer un contenu signalé et restaurer un contenu.  
- Un **Admin** peut rétrograder/promouvoir un utilisateur et modifier les paramètres de sécurité.

## 7) Gouvernance & changements
- **Owner** : `<équipe ou personne>` (valide les évolutions de rôles/permissions).  
- **Process** : modification via PR ; revue par sécurité/produit ; changelog dans cette page.  
- **Versionning** : `RBAC vX.Y` ; déprécier proprement les permissions (période de grâce, rollback).  
- **Revues périodiques** : trimestrielle (#accès, #exports, comptes inactifs à privilèges).

## 8) Liens utiles
- Spécifications produit : `<lien>`  
- Tests/QA des permissions : `<lien>`  
- Tableau de bord d’audit (logs) : `<lien>`

---

*Dernière mise à jour : 31 août 2025*